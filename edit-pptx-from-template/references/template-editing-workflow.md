# Template Editing Workflow

Use this reference when implementing a PPTX deck from a supplied template.

## 1. Analyze The Template

Render thumbnails and extract text before deciding how to edit. If your environment provides PPTX helper scripts, use their equivalents for thumbnail generation and text extraction:

```bash
python path/to/pptx/scripts/thumbnail.py template.pptx
python -m markitdown template.pptx
```

If those helpers are unavailable, use equivalent local tooling: LibreOffice/soffice to PDF, `pdftoppm` or ImageMagick for slide images, and `python-pptx`, `markitdown`, or direct unzip/XML inspection for text.

Record a slide map:

| Field | What to capture |
| --- | --- |
| Slide number | 1-based PowerPoint slide number and XML file name. |
| Role | Cover, agenda, divider, content, ending, appendix, etc. |
| Editable text | Existing `<a:t>` strings that can be replaced safely. |
| Protected elements | Logo, footer, mascot, background, page marker, watermark, copyright hash. |
| Safe area | Coordinates where added content will not cover template chrome. |

## 2. Unpack The Template

Prefer package-level editing for structural text. If your environment provides PPTX helper scripts, use their unpack command:

```bash
python path/to/pptx/scripts/office/unpack.py template.pptx unpacked/
```

If the helper is unavailable, unzip the PPTX into a working directory and preserve the directory layout exactly.

## 3. Replace Existing Structural Text

Use XML text replacement for existing cover titles, subtitles, agenda items, section labels, and ending text. Inspect before replacing:

```bash
grep -o '<a:t>[^<]*</a:t>' unpacked/ppt/slides/slide1.xml
```

Then replace only known text nodes:

```bash
sed -i 's|<a:t>原文本</a:t>|<a:t>新文本</a:t>|' unpacked/ppt/slides/slideN.xml
```

For one-off edits, use a precise string replacement tool instead of broad regex. Escape XML-sensitive characters in replacement text: `&`, `<`, `>`, quotes, and apostrophes.

Never add/delete `<p:sp>` nodes for simple text changes. If text is split across multiple `<a:r>` runs, inspect the surrounding paragraph and update cautiously rather than forcing a blind replacement.

## 4. Repack

Clean and repack with the original PPTX as the reference package when helper scripts are available:

```bash
python path/to/pptx/scripts/clean.py unpacked/
python path/to/pptx/scripts/office/pack.py unpacked/ output_base.pptx --original template.pptx
```

If using generic zip tooling, ensure `[Content_Types].xml`, `_rels`, `ppt/_rels`, media, theme, slide layouts, and masters stay intact.

## 5. Add Body Content On Content Slides

Use `python-pptx` for added body text after structural XML edits are repacked:

```python
from pptx import Presentation
from pptx.util import Emu, Pt
from pptx.dml.color import RGBColor

prs = Presentation("output_base.pptx")

def cm(value):
    return int(value * 360000)

GREEN = RGBColor(0x08, 0x8C, 0x60)
DARK = RGBColor(0x1A, 0x1A, 0x2E)
MID = RGBColor(0x55, 0x55, 0x55)

def add_body_text(slide, left, top, width, height, paragraphs):
    box = slide.shapes.add_textbox(Emu(left), Emu(top), Emu(width), Emu(height))
    frame = box.text_frame
    frame.word_wrap = True
    for i, item in enumerate(paragraphs):
        text, size, color, bold = item
        paragraph = frame.paragraphs[0] if i == 0 else frame.add_paragraph()
        run = paragraph.add_run()
        run.text = text
        run.font.size = Pt(size)
        run.font.color.rgb = color
        run.font.bold = bold
        run.font.name = "微软雅黑"

slide = prs.slides[3]
add_body_text(slide, cm(1.5), cm(2.5), cm(22), cm(14), [
    ("页面大标题", 18, GREEN, True),
    ("", 6, MID, False),
    ("1. 项目名称", 13, DARK, True),
    ("   详细说明文字", 11, MID, False),
])

prs.save("final.pptx")
```

Adjust coordinates from the real slide map. Do not assume every template has the same title bar or footer dimensions.

## 6. Duplicate Slides When Needed

When a deck needs more pages, duplicate an existing slide with the closest role, then edit the new copy. Preserve relationships for images, layouts, notes, and media. If the public helper exists, use its slide-copy utility; otherwise prefer a tested PPTX/OOXML copy routine over constructing a blank slide.

After duplicating, update `ppt/presentation.xml` slide ordering only as required, and keep slide IDs valid and unique.

## 7. Visual QA

Render the final deck:

```bash
python path/to/pptx/scripts/office/soffice.py --headless --convert-to pdf final.pptx
pdftoppm -jpeg -r 150 final.pdf slide
ls -1 "$PWD"/slide-*.jpg
```

Inspect all rendered slide images. Check that title bars, footers, page numbers, logos, mascots, backgrounds, and body text positions match the template intent.
