# When a Subscriber Emits Mid-Replay: Debugging Reentrant Emissions in a Python ReplaySubject

A buffered replay should be a snapshot in time — until a subscriber changes the past while you're still reading it.

## The setup

ReplaySubject is a small but widely useful primitive in reactive programming: unlike a plain Subject, which only delivers values emitted after subscription, a ReplaySubject remembers a fixed window of the most recent values and replays them to every new subscriber. It's the tool you reach for when a late-joining component needs to catch up on recent state — for example, the last N messages on a socket, or the most recent sensor readings on a telemetry stream.

In lateralus-lang, the Python reactive library I contribute to, ReplaySubject keeps a bounded `collections.deque` as its buffer and relies on a base Subject to manage observers. Publishing appends to the deque and notifies every observer; subscribing registers the observer and then replays everything currently buffered.

That simple design hides a reentrancy hazard that surfaced in bug-fix PR #2999: **a subscriber can emit back into the subject while the subject is still replaying buffered values to it.** The emit mutates the same deque that is being iterated, and the replay is no longer a consistent snapshot.

## The bug: reentrant emit

Here is a minimal reproduction based on the library's actual API (`ReplaySubject`, `emit`, `subscribe`):

```python
from lateralus_lang.reactive import ReplaySubject

subject = ReplaySubject(buffer_size=2)
subject.emit(1)
subject.emit(2)


def receive(value):
    print("received:", value)
    if value == 1:
        # Reentrant emit: mutates self._buffer while replay iterates it
        subject.emit(3)


subject.subscribe(receive)
```

On the unfixed code this raises:

```
Traceback (most recent call last):
  File "repro.py", line 12, in <module>
    subject.subscribe(receive)
  File "lateralus_lang/reactive.py", line 635, in subscribe
    for v in self._buffer:
RuntimeError: deque mutated during iteration
```

The failure is precise. `subscribe` iterates the live `self._buffer` deque while delivering values to the new subscriber. When `receive(1)` calls `subject.emit(3)`, `emit` appends `3` to the same deque, structurally mutating it mid-iteration. CPython detects that and raises `RuntimeError: deque mutated during iteration`. Because `super().subscribe()` already registered the observer before the replay loop, the exception leaves a live subscriber with no disposable `Subscription` handle, and the buffered value `2` (the remaining item after the mutation point) is never delivered. The caller sees only `received: 1`.

## Why it happens

The root cause is the ordering inside `ReplaySubject.subscribe`:

1. The observer is registered via `super().subscribe(...)`.
2. The subject immediately replays `self._buffer` by iterating the live deque.
3. During that iteration, the subscriber calls `subject.emit(...)`, which appends to `self._buffer`.

Because iteration happens over the live deque rather than a frozen copy, step 3 corrupts step 2. Two things break:

* **The replay raises.** Mutating a `deque` while iterating it triggers `RuntimeError: deque mutated during iteration`, so `subscribe` itself throws and returns no `Subscription`.
* **Buffered values are lost.** Any items still waiting in the deque after the mutation point are never delivered to the new subscriber.

In short: the observer is registered *before* the replay, so it can reach back into the subject and mutate the very collection being replayed.

## The fix: snapshot before you replay

The fix in PR #2999 takes a snapshot of the buffer before iterating, so reentrant emits can only affect future deliveries, not the replay in progress. The actual diff:

```diff
     def subscribe(self, on_next=None, on_error=None, on_complete=None) -> Subscription:
+        """Subscribe and replay up to ``buffer_size`` most recent values.
+
+        The replay buffer is snapshotted before delivery so that a reentrant
+        ``emit`` inside a subscriber callback cannot mutate the buffer while it
+        is being iterated (which previously raised ``RuntimeError`` and left
+        the new subscriber registered without a disposable handle).
+        """
         sub = super().subscribe(on_next, on_error, on_complete)
         if on_next:
-            for v in self._buffer:
+            for v in list(self._buffer):
                 on_next(v)
         return sub
```

`list(self._buffer)` materializes the current contents into a plain list. The replay loop reads from that snapshot, while `self._buffer.append(...)` from a reentrant `emit` mutates only the live deque. The subscriber still receives every value buffered at subscription time, exactly once, in order — and its own reentrant emit is delivered as part of the normal emission flow rather than corrupting the current replay.

The publishing path is unchanged:

```python
    def emit(self, value):
        self._buffer.append(value)
        super().emit(value)
```

## Before and after

**Before the fix**, subscribing to a subject holding `[1, 2]` with the reentrant `receive` callback prints:

```
received: 1
# RuntimeError: deque mutated during iteration
# subscribe raises; the caller gets no Subscription handle
# value 2 is never delivered
```

**After the fix**, the same subscription prints:

```
received: 1
received: 3
received: 2
```

`3` is emitted reentrantly right after `1`, then the snapshot replay continues with `2`. The history is stable, complete, and delivered exactly once.

## Verification

The regression test added in PR #2999 (`tests/test_reactive.py::test_subscribe_reentrant_emit_does_not_raise`) encodes the exact issue reproduction:

```python
def test_subscribe_reentrant_emit_does_not_raise(self):
    subj = ReplaySubject(buffer_size=2)
    subj.emit(1)
    subj.emit(2)
    seen = []

    def receive(value):
        seen.append(value)
        if value == 1:
            subj.emit(3)

    sub = subj.subscribe(receive)
    assert seen == [1, 3, 2], seen
    subj.emit(4)
    assert seen == [1, 3, 2, 4], seen
    sub.unsubscribe()
    subj.emit(5)
    assert 5 not in seen
```

This asserts:
1. no `RuntimeError` is raised during reentrant emit;
2. delivery order is exactly `[1, 3, 2]` — the nested `emit(3)` lands immediately after `1`, then the snapshot replay continues with `2`;
3. a later `emit(4)` is delivered normally (`[1, 3, 2, 4]`);
4. `unsubscribe()` works — after it, `emit(5)` is not seen.

Running the suite on the fixed code:

```
$ pytest tests/test_reactive.py -q
52 passed in 0.37s
```

All 52 tests pass, including the new reentrant-replay regression test. The unfixed code fails this test with `RuntimeError` before the first assertion.

## Lessons for reactive and event-stream design

This bug is small in code but representative of a broader class of issues in event systems:

* **Reentrancy is the enemy of iteration.** Whenever a callback can trigger the same code path that invoked it, iterate over a snapshot, not the live collection.
* **Separate "publish" from "replay."** Replay should read a point-in-time snapshot; publish should append to the live buffer and notify. Mixing the two over one mutable structure invites exactly this corruption.
* **Defensive copying is cheap insurance.** `list(self._buffer)` is a one-line change that prevents a hard-to-reproduce `RuntimeError`.
* **Registration order matters.** Register the observer, then snapshot — never replay over a structure the new observer can mutate.

For Python event streams, actor mailboxes, and UI store implementations alike, the principle is the same: treat an in-progress broadcast as immutable until it finishes.

## Takeaways

* A ReplaySubject replaying a live `deque` to a newly subscribed observer can raise `RuntimeError: deque mutated during iteration` if that observer re-emits into the subject.
* Reentrant emits can also leave a subscriber registered without a disposable `Subscription` handle and lose buffered values after the mutation point.
* Snapshot the buffer with `list(self._buffer)` before iterating so reentrant mutations cannot corrupt the replay in progress.
* The fix shipped in bad-antics/lateralus-lang PR #2999; the full suite (52 tests) passes.

---

**About the author.** Ridham Bhalla is a Python/JavaScript automation developer based in Ludhiana, Punjab, India. He authored bug-fix PR #2999 in bad-antics/lateralus-lang, which resolved the reentrant-emit issue in the library's ReplaySubject.

**Editor's note / AI disclosure.** This article was drafted with AI assistance (drafting and structural suggestions) and reviewed for technical accuracy against the referenced bug fix. It reflects my own understanding of the issue and the fix; no claim is made that it was written without AI assistance.
