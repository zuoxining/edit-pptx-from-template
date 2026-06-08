# Edit PPTX From Template

Reusable Agent Skill for editing PowerPoint decks from an existing PPTX template while preserving native visual elements such as layouts, logos, footers, backgrounds, brand colors, and master-slide assets.

This repository contains the skill package in:

```text
edit-pptx-from-template/
```

## What It Does

- Starts from a user-provided `.pptx` template instead of rebuilding a lookalike deck from scratch.
- Preserves native template elements whenever possible.
- Guides the assistant through template inspection, XML text replacement, body-content insertion, slide duplication, and visual QA.
- Works for general branded decks, company reports, education decks, sales decks, pitch decks, and other template-driven PPTX workflows.

## Privacy And Content Review

This public version contains only generic workflow instructions. It does not include:

- Personal identifiers or account identifiers.
- User-local filesystem paths.
- Proprietary PPTX templates, images, logos, or customer content.
- Brand-specific notes from the original source material.

## Install

If your ChatGPT or agent product supports Skills, upload or install the `edit-pptx-from-template` skill folder according to that product's skill-installation flow.

The required file is:

```text
edit-pptx-from-template/SKILL.md
```

Keep the whole folder together because the skill also uses:

```text
edit-pptx-from-template/references/
edit-pptx-from-template/agents/openai.yaml
```

## Example Prompt

```text
Use $edit-pptx-from-template to create a presentation from my PPTX template.

Do not rebuild the deck from scratch. Preserve the template's logos, footer, background, colors, and native layout. Render the final deck for visual QA before saying it is ready.

Here is my content:
[paste content]
```

## Notes

- This repository does not include a PPTX template. Provide a task-specific template when using the skill.
- Tool paths in the skill are intentionally generic. Use equivalent local PPTX, LibreOffice, PDF-rendering, and `python-pptx` tooling in your environment.
