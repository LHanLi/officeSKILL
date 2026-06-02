# Project Pitfalls

## Preserve bold from Word

- Do not parse paragraphs as plain text only.
- Read run-level XML from `w:r` nodes.
- Convert bold runs to `<strong>...</strong>`.
- Merge adjacent runs with the same bold state to keep HTML simpler.

## Group content by section and subheading

- Main navigation sections should map to stable top-level containers.
- Child headings should become sub-containers inside the main section.
- If text appears under a main section before any child heading, place it in one untitled child container instead of splitting it into many small cards.

## Fix browser image compatibility

- Browsers may fail to render `TIFF` images directly in report HTML.
- When that happens, convert them to PNG and update the HTML to use the PNG versions.
- In this workspace, `sips` was available and worked for TIFF to PNG conversion.

## Build a true single-file deliverable

- Replace local `src="..."` references with `data:` URIs.
- Verify the bundled HTML no longer contains local asset folder paths.
- Expect file size growth after inlining images.

## Make current-section navigation stable

- Long sections may not activate reliably with `IntersectionObserver` thresholds alone.
- Prefer scroll-position logic:
  - get each main section's `offsetTop`
  - account for sticky navigation height
  - activate the last section whose top is above the reading trigger line
