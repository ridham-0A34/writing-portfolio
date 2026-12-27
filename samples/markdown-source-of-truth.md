# Markdown Is the Right Source of Truth for Client Deliverables

I keep ending up in the same argument with people who build client documents: should the editable master be the Word file, the PowerPoint file, or the thing that generated them?

After generating a sales deck from a structured brief and converting an article between Markdown and DOCX for submission, I've landed firmly on the last option. Markdown — or any plain-text, diffable format — should be the source of truth. The DOCX, PPTX, and PDF are build artifacts.

## What goes wrong when the office file is the master

The first problem is review. When a deck lives only in PowerPoint, "reviewing" means reading slides and hoping you notice what changed. When the content lives in Markdown, a reviewer sees a diff: three lines added, one claim removed, two numbers updated. You can review content in a pull request without opening an application.

The second problem is truthfulness under time pressure. A generated deck is only as honest as its placeholder coverage. In the brief I built from, the client never provided an exact price per square foot, the presenter's name, or service regions. The deck carried explicit markers for those spots:

```
[CLIENT TO FILL: Exact price per square foot]
[CLIENT TO FILL: Service cities / regions]
```

That only works when the content is text you control. Inside a binary `.pptx`, placeholders are hard to find, easy to miss, and easy to overwrite with a guess. In a plain-text brief, they are searchable and reviewable. "Never invent a client's numbers" is much easier to enforce when every unknown is visibly marked.

The third problem is reuse. The same source can produce an article for a submission portal, a DOCX for an editor who wants tracked changes, or slides for a call. Convert once by hand and you've created a fork; come back in a month and you no longer know which copy is current.

## What the plain-text master looks like

You don't need anything exotic. A single file with a stable structure is enough:

```markdown
# Q3 Business Review

## Slide 1 — Title
Q3 Business Review
[CLIENT TO FILL: Presenter name]

## Slide 2 — Headline numbers
- Revenue up 14% quarter over quarter in North America
- Europe up 9%
- APAC flat as two deals slipped
```

From that single source you can render:

* a **Markdown file** for review and version control,
* a **DOCX** for editors who need a familiar format,
* a **PPTX** with real title placeholders and alt text (see the accessibility tutorial in this portfolio), and
* a **PDF** as the frozen output.

The rendering step doesn't need to be clever. A build script that maps `## Slide N` headings to slides and bullets to body text will get most of the way there. The point isn't automation for its own sake; it's that every output traces back to one reviewed text.

## "But design lives in pixels"

This is the fair objection. Layout, typography, and visual hierarchy don't fit in a Markdown file as naturally as prose does. My answer is to split the two concerns: **content and reading order live in the source; visual treatment lives in a template**. The plain-text file says what each slide says and in what order it should be read. The template decides the font, colors, and where the chart sits. When a designer changes the template, every regenerated deck gets the improvement without anyone re-typing content.

This boundary also maps neatly onto accessibility: title placeholders, reading order, and alt text are template responsibilities; the words inside them come from the source.

## When to break the rule

If the deliverable is genuinely bespoke — a one-off illustrated report, a hand-tuned keynote — treat the office file as the master and skip the pipeline. Building a generator for a single document is over-engineering. My rule is simple: if a document will be produced more than twice, or produced by someone other than its author, it should have a plain-text source. If it's a one-off, the office file is fine.

## The takeaway

Client deliverables are not the master copy; they are outputs. Keep the content in a diffable text file, mark every unknown explicitly, keep the design in a template, and generate the formats your clients need. You'll review faster, reuse more, and be far less likely to ship a number nobody gave you.

---

**About the author.** Ridham Bhalla is a Python/JavaScript automation developer based in Ludhiana, Punjab, India. He works on document and presentation generation pipelines, including Markdown-to-DOCX and `python-pptx` deck generation.

**AI disclosure.** This essay was drafted with AI assistance and reviewed before publication.
