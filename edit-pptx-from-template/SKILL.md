---
name: edit-pptx-from-template
description: Use when an assistant needs to create or modify a PPT/PPTX deck from a user-provided company, brand, or visual template while preserving native layouts, logos, colors, footers, backgrounds, masters, mascots, or other template elements. Triggers include template-based PowerPoint generation, PPT template matching, branded deck production, and visual QA for edited PPTX files.
---

# Edit PPTX From Template

## Overview

Preserve the provided PPTX template as the source of truth. If a user supplies a company or brand template, edit that template in place; do not rebuild a lookalike deck from scratch with `pptxgenjs` or another slide generator unless no usable template exists.

## Workflow

1. Inspect the template before editing. Render thumbnails, extract text, and identify slide roles: cover, agenda, section divider, blank content page, dense content page, and ending page.
2. Create a slide map that records each reusable slide number, its role, editable text, protected visual elements, and safe body area.
3. Unpack the PPTX and replace existing structural text directly in slide XML. Only replace text inside existing `<a:t>` nodes unless a separate tool proves a structure edit is required.
4. Repack from the modified XML while preserving the original package relationships and native template assets.
5. Add body content only on suitable content slides, usually with `python-pptx`, placing new text boxes inside the safe area so top title bars, footers, logos, page numbers, and background marks remain untouched.
6. Duplicate existing template slides when more pages are needed. Reuse the closest matching slide role instead of creating a new visual layout.
7. Run visual QA by converting the final PPTX to PDF/images and inspecting every slide against the original template cues.

Read `references/template-editing-workflow.md` before implementing the workflow or writing commands. Read `references/layout-and-qa-rules.md` when placing body content, duplicating slides, choosing fonts/colors, or diagnosing visual mismatch.

## Hard Rules

- Do not recreate a supplied template from zero when the source PPTX can be edited.
- Do not delete native brand elements such as logos, footers, background textures, page marks, copyright hashes, mascots, or illustrations.
- Do not add or remove XML shape nodes during simple title/agenda/section text replacement.
- Do not assume text is a single XML run; inspect the slide XML before replacing.
- Use template-derived colors and Chinese-safe fonts for Chinese decks. Prefer `微软雅黑` for added Chinese text unless the template clearly uses another font.
- Always produce a visual QA artifact before claiming the deck is ready.

## Quick Checks

| Question | Action |
| --- | --- |
| User provided a PPTX template? | Edit the template package and preserve visuals. |
| Only titles/agenda/section labels change? | Replace existing `<a:t>` text in XML. |
| Need new body copy on blank pages? | Add text boxes inside the safe content area with `python-pptx`. |
| Need more pages? | Duplicate a matching template slide, then edit/add content. |
| Final deck looks slightly off? | Compare rendered slide images with template thumbnails before revising. |

## Common Failure Modes

- A generated deck resembles the template but loses native details. Restart from the template PPTX.
- New body text overlaps the title bar or footer. Move it into the safe area and reduce content density.
- XML replacement corrupts a slide. Restore the unpacked slide file, inspect text runs, and replace only known text nodes.
- Colors drift from the brand palette. Extract `srgbClr` values from the template XML and reuse them.
- QA is skipped because the PPTX opens locally. Still render to images; layout bugs often appear only after conversion.
