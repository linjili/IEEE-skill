# IEEE LaTeX Checklist

## IEEEtran Basics

Use the official IEEE template when possible. Common document classes:
- `\documentclass[conference]{IEEEtran}` for conference papers.
- `\documentclass[journal]{IEEEtran}` for journal submissions.

Do not manually tune margins, font sizes, or spacing unless the venue explicitly permits it.

## Figures and Tables

Check:
- figures are readable in two-column width;
- axis labels, legends, and annotations remain legible after scaling;
- captions explain the takeaway, not only the visual content;
- tables avoid excessive decimal places;
- `figure*` and `table*` are used only when full-width placement is necessary.

## Equations and Algorithms

Define all symbols before or immediately after use. Keep equation numbering only for equations referenced in the text. For algorithms, ensure inputs, outputs, and complexity are clear.

## Common LaTeX Fixes

- Use `\label` after `\caption`.
- Avoid forcing floats with excessive `[h]`; prefer `[t]`, `[tb]`, or controlled placement.
- Use `\IEEEtriggeratref` only for final page balancing when appropriate.
- Avoid packages that conflict with IEEEtran unless required by the venue.

## Camera-Ready Checks

Verify page limits, font embedding, figure resolution, author block rules, copyright notice, anonymous submission rules, supplementary material policy, and bibliography formatting.
