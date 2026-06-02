---
name: word-to-visual-html
description: Transform Word `.docx` reports into presentation-friendly HTML that preserves original wording, heading hierarchy, bold emphasis, and images. Use when Codex needs to turn a Word report, whitepaper, proposal, or research document into a visual HTML page with top navigation, grouped sections, optional single-file packaging, and minimal deviation from the source text.
---

# Word To Visual Html

## Overview

Use this skill when the user wants a Word document turned into a presentation-ready HTML page while staying close to the original text and structure.

Prefer minimal edits. If the workspace has extra rules about showing a plan first or getting approval before edits, follow them.

## Quick Path

If the current workspace already has reusable scripts such as `generate_report_html.py` and `bundle_report_html.py`, inspect and adapt them before rewriting the workflow from scratch.

Use `/Users/h1nlee/miniconda3/bin/python` in this workspace when running Python scripts.

## Workflow

### 1. Read the source structure first

- Confirm the `.docx` exists and inspect the workspace contents.
- Treat `.docx` as a zip package and read `word/document.xml`, `word/_rels/document.xml.rels`, and `word/media/*`.
- Identify:
  - the top-level sections the user wants in navigation
  - whether the document has a generated TOC block at the front
  - where images appear
  - whether bold emphasis must be preserved

### 2. Preserve Word semantics, not just plain text

- Parse paragraphs from XML instead of flattening the whole document into plain text.
- Read run-level content so bold text can become `<strong>...</strong>` in HTML.
- Preserve paragraph order, heading hierarchy, and image positions.
- Skip decorative repackaging that changes the wording or sequence unless the user explicitly asks for it.

### 3. Build the HTML around the document hierarchy

- Create a top area that can show the first TOC image when the user wants a report-style landing area.
- Build top navigation from the agreed main sections.
- Group content as:
  - one main container per top-level navigation section
  - one child container per subheading under that main section
  - one untitled child container for content that sits under a main section before any subheading
- Do not split normal body paragraphs into many small cards if the user wants each section to feel continuous.

### 4. Handle images as document content

- Export media files from `word/media/`.
- Keep each image near its original paragraph position.
- If the browser cannot reliably render a format, convert it and update references.
- In this workspace, `TIFF` images were the main compatibility issue. Prefer PNG for browser delivery when needed.

### 5. Add presentation helpers only after the source is stable

- Keep navigation anchored to the main sections.
- If the user wants active-state navigation while scrolling, implement it against the main section containers only.
- For long sections, prefer scroll-position logic over fragile intersection-only logic.

### 6. Produce two delivery modes when useful

- Standard HTML:
  - external local assets are acceptable
  - easier to inspect and iterate
- Single-file HTML:
  - inline local images as `data:` URIs
  - use this for easy sharing or delivery without a dependency folder

### 7. Verify the output

- Check that the expected main sections exist.
- Check that navigation targets match those sections.
- Check that bold emphasis is present in the HTML.
- Check that unsupported images were converted and now display through compatible references.
- For single-file output, verify no external asset paths remain.

## Output Expectations

Unless the user asks otherwise, aim for:

- original wording preserved
- heading hierarchy preserved
- bold emphasis preserved
- images preserved in order
- top navigation aligned with requested main sections
- optional single-file HTML when delivery convenience matters

## References

- Read `references/pitfalls.md` when you need the concrete lessons from this project:
  - Word run parsing for bold preservation
  - section/container grouping rules
  - TIFF-to-PNG compatibility handling
  - single-file bundling
  - stable current-section navigation
