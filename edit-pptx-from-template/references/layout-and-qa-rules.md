# Layout And QA Rules

Use this reference for slide mapping, body text placement, typography, colors, and visual review.

## Slide Role Mapping

Create a map for the specific template before editing. The following example shows a common branded report template structure and should be treated as a sample, not a universal rule:

| Slide | Role | Preferred edit method |
| --- | --- | --- |
| slide1 | Cover | XML text replacement for title/subtitle. |
| slide2 | Agenda | XML text replacement for section names. |
| slide3 | Section divider | XML text replacement for section label. |
| slide4 | Blank content page | Add body content with `python-pptx`. |
| slide5 | Section divider | XML text replacement for section label. |
| slide6 | Blank content page | Add body content with `python-pptx`. |
| slide7 | Section divider | XML text replacement for section label. |
| slide8-10 | Blank content pages | Add body content with `python-pptx`. |
| slide11 | Ending page | Usually leave unchanged unless user asks. |

For a different template, generate a fresh mapping from thumbnails and extracted text.

## Safe Content Area

Many branded templates use a top title bar around the first 2 cm and a footer around the last 2 cm. A typical body text box starts near:

```text
left = cm(1.5)
top = cm(2.5)
width = cm(22)
height <= cm(14)
```

Treat these as starting coordinates only. Recalculate if the template has a larger header, side rail, page number area, watermark, or lower information band.

## Typography

| Element | Size | Color | Bold |
| --- | --- | --- | --- |
| Page title | 18-20 pt | Template primary color | Yes |
| Item/project name | 13 pt | Dark body color | Yes |
| Body explanation | 11 pt | Mid gray | No |
| Emphasis | 11 pt | Template primary color | No |
| Warning or constraint | 11-12 pt | Red or gold accent | Yes |
| Spacer line | 4-8 pt | Any | No |

For Chinese decks, default added text to `微软雅黑` unless the source template clearly uses another Chinese font. Avoid Calibri or Arial for new Chinese body content.

## Paragraph Pattern

Use dense but readable content structures:

- Title line: `序号. English Name 中文名`, 13 pt, bold.
- Explanation line: 11 pt gray, indented with three spaces.
- Emphasis line: 11 pt primary color when needed.
- Between items: one 6 pt blank line.
- Bottom warning: optional gold/red sentence only when it adds decision-critical context.

## Color Extraction

Extract colors from template XML instead of guessing:

```bash
grep -R "srgbClr" unpacked/ppt/theme unpacked/ppt/slides unpacked/ppt/slideLayouts
```

The sample primary green is `088C60`, but every template should be checked. Build a small palette from the template: primary, dark body, mid gray, warning red, and accent gold.

## Visual QA Checklist

Inspect rendered slide images, not only the PPTX file:

- Native template details remain visible: logos, mascots, illustrations, footer, page numbers, backgrounds, textures, watermarks, and copyright marks.
- Text stays inside the safe area and does not collide with title bars, decorative marks, or footers.
- New text uses the template's visual hierarchy and font family.
- Replaced structural text fits in its original shape without clipping.
- Duplicated slides preserve backgrounds, layouts, relationships, and ordering.
- The deck opens after repacking and renders cleanly to PDF/images.

## High-Risk Mistakes

1. Rebuilding a supplied template with `pptxgenjs` and losing native visual fidelity.
2. Editing XML structure when only text replacement is needed.
3. Adding body text before repacking structural XML changes.
4. Ignoring split text runs and accidentally replacing only part of a visible string.
5. Removing unknown hash-like strings that may be copyright, anti-counterfeit, or tracking marks.
6. Skipping visual QA after a successful save.
