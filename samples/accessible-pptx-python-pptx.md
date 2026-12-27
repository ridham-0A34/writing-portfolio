# Building Accessible PowerPoint Decks with python-pptx

You can generate a slide deck with a few lines of Python. Generating a deck that a screen reader can actually navigate takes a little more care — and most of that care has to happen before you ever look at the rendered slides.

In this tutorial I'll build a small report deck with `python-pptx` and pay attention to the things accessibility checkers flag: real title placeholders, alt text, decorative markers, reading order, and language tags. The same ideas apply to PptxGenJS and other generators; the property names differ, the model doesn't.

## Why generation-time accessibility matters

When you build a deck by hand in PowerPoint, you can run the Accessibility Checker at the end and fix what it finds. When you generate 200 weekly decks from a script, nobody runs a checker on each one — so the template has to be correct by construction. The good news is that the fixes are small and repeatable.

## Setup

```bash
pip install python-pptx
```

```python
from pptx import Presentation
from pptx.util import Inches, Pt
from pptx.enum.lang import MSO_LANGUAGE_ID
from pptx.enum.shapes import MSO_SHAPE_TYPE
from pptx.oxml.ns import qn
from lxml import etree

prs = Presentation()  # default 4:3 template; fine for this example
```

## Start from a layout with a real title placeholder

The most common accessibility bug in generated decks is a "title" that is just a text box. A text box with large bold text looks like a title, but it is not a title to a screen reader, and the slide will show up as untitled in the outline and in the checker.

Use a layout that contains a title placeholder instead of a blank layout:

```python
title_only = prs.slide_layouts[5]   # "Title Only" in the default template
slide = prs.slides.add_slide(title_only)

slide.shapes.title.text = "Q3 Revenue by Region"
slide.shapes.title.name = "Slide Title"
```

Now `slide.shapes.title` returns the real placeholder, the text appears in the outline view, and the accessibility checker sees a title for the slide.

## Add body content in the order it should be read

Reading order is the order the shapes appear in the slide's shape tree — which is the order you add them, not their position on the canvas. Add the elements in the sequence you want a screen reader to announce them:

```python
body = slide.shapes.add_textbox(Inches(0.8), Inches(1.7), Inches(5.5), Inches(3.2))
body.name = "Body Text"
tf = body.text_frame
tf.word_wrap = True

lines = [
    "North America led growth at 14% quarter over quarter.",
    "Europe grew 9%, driven by two enterprise renewals.",
    "APAC was flat as two deals slipped into Q4.",
]
for i, line in enumerate(lines):
    p = tf.paragraphs[0] if i == 0 else tf.add_paragraph()
    run = p.add_run()
    run.text = line
    run.font.size = Pt(18)
    run.font.language_id = MSO_LANGUAGE_ID.ENGLISH_US
```

If you add a chart or picture before the body text, it will be read before the body text — even if it sits visually on the right. That's the next point.

## Give informative images alt text

Every picture that carries information needs a text alternative. With `python-pptx`, the alt text is the `descr` attribute on the picture's non-visual properties:

```python
pic = slide.shapes.add_picture("q3-by-region.png", Inches(6.5), Inches(1.7), width=Inches(3.4))
pic.name = "Q3 Revenue Chart"
pic._element.nvPicPr.cNvPr.set(
    "descr",
    "Bar chart of Q3 revenue growth: North America 14%, Europe 9%, APAC 0%.",
)
```

Write the alt text as the finding, not as "a chart." The reader can't see the bars; tell them what the bars say.

## Mark purely decorative visuals as decorative

A divider line, a logo repeated on every slide, or a background flourish is decoration. Marking it decorative tells assistive technology to skip it, instead of announcing "Picture" on every slide. Office handles this with a `decorative` extension on the shape:

```python
ADEC_NS = "http://schemas.microsoft.com/office/drawing/2017/decorative"

def _cnvpr(shape):
    el = shape._element
    for tag in ("p:nvSpPr", "p:nvPicPr", "p:nvGraphicFramePr", "p:nvCxnSpPr"):
        part = el.find(qn(tag))
        if part is not None:
            return part.find(qn("p:cNvPr"))
    raise ValueError("unsupported shape type")

def mark_decorative(shape):
    cNvPr = _cnvpr(shape)
    cNvPr.set("descr", "")  # empty alt text
    ext_lst = cNvPr.find(qn("a:extLst"))
    if ext_lst is None:
        ext_lst = etree.SubElement(cNvPr, qn("a:extLst"))
    ext = etree.SubElement(ext_lst, qn("a:ext"))
    ext.set("uri", "{C183D7F6-B498-43B3-948B-1728B52AA6E4}")
    dec = etree.SubElement(ext, f"{{{ADEC_NS}}}decorative")
    dec.set("val", "1")
```

If your deck contains absolutely no content in a purely visual element, deleting it is usually better than marking it decorative — less to maintain and nothing for the reader to skip.

## Fix reading order when insertion order is wrong

Sometimes the natural insertion order isn't the reading order. For example, you might add a logo first as part of the template, then the title and body. You can move a shape to the end of the reading order by reordering the shape tree:

```python
def move_to_end(slide, shape):
    sp_tree = slide.shapes._spTree
    el = shape._element
    sp_tree.remove(el)
    sp_tree.append(el)
```

Use this sparingly. If you find yourself reordering every slide, change the generation order instead — it's easier to read and harder to break.

## Set document properties and speaker notes

Document properties give the file a real title and author, which assistive tools and file explorers surface:

```python
prs.core_properties.title = "Quarterly Business Review — Q3"
prs.core_properties.author = "Ridham Bhalla"
prs.core_properties.subject = "Regional revenue and outlook"
```

Speaker notes are the right place for the narrative you'd say out loud; they don't clutter the slide, and the presenter can read them. Add them per slide:

```python
slide.notes_slide.notes_text_frame.text = (
    "Lead with North America, then explain the APAC slip, then the outlook."
)
```

## Validate the output

Generation doesn't guarantee correctness. Walk the generated file and check the basics automatically:

```python
for number, s in enumerate(prs.slides, start=1):
    title = s.shapes.title.text if s.shapes.title is not None else "(none)"
    print(f"Slide {number}: {title}")
    for shape in s.shapes:
        if shape.shape_type == MSO_SHAPE_TYPE.PICTURE:
            alt = shape._element.nvPicPr.cNvPr.get("descr")
            print(f"  picture {shape.name!r} alt={alt!r}")
```

For a final check, open one generated sample in desktop PowerPoint and run **Review → Check Accessibility**. The checker catches edge cases (like text in images or duplicate titles) that a script won't. If you have a PDF export step, compare the exported page count and titles against the source to catch missing slides.

## Checklist

* Use a layout with a real title placeholder; never fake a title with a large text box.
* Insert shapes in the reading order you want.
* Write informative alt text that states the finding, not "image."
* Mark purely decorative shapes as decorative, or remove them.
* Set language on text runs so screen readers pronounce it correctly.
* Set document title/author properties.
* Run a scripted check plus PowerPoint's Accessibility Checker on a sample.

None of this is hard. It's just a list that has to be designed into the template once — after which every deck your script produces carries it automatically.

---

**About the author.** Ridham Bhalla is a Python/JavaScript automation developer based in Ludhiana, Punjab, India. He builds presentation and document-generation tooling, including a 10-slide commercial cleaning sales deck generated with `python-pptx` for a freelance contest brief.

**AI disclosure.** This tutorial was drafted with AI assistance and reviewed against the `python-pptx` API before publication.
