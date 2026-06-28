---
name: ieee-writing
description: Draft, revise, polish, translate, and audit IEEE-style academic papers and manuscripts. Use when Codex is asked to write or improve IEEE conference or journal content, including titles, abstracts, introductions, related work, methods, experiments, results, discussion, conclusions, cover letters, reviewer responses, IEEE citation wording, LaTeX manuscript structure, or Chinese-to-English technical academic writing for IEEE venues such as IEEE Transactions, IEEE Access, ICASSP, ICCV-style IEEE proceedings, INFOCOM, ICRA, IROS, or other IEEE-formatted papers.
---

# IEEE Writing

## Core Principle

Write like an IEEE paper: precise, technical, contribution-centered, evidence-aware, and concise. Prefer concrete claims over broad editorial language. Preserve the user's scientific meaning, terminology, notation, and intended venue constraints.

## Operating Workflow

1. Identify the task type: draft, polish, translate, restructure, audit, citation support, LaTeX help, or reviewer response.
2. Ask only for missing critical inputs: target venue, section type, main contribution, method name, experimental evidence, word limit, and whether the paper is conference or journal format.
3. If enough information exists, proceed directly and state any assumptions briefly.
4. Keep claims proportional to provided evidence. Mark unsupported claims as needing evidence instead of inventing citations or results.
5. Maintain consistent terminology for method names, datasets, baselines, metrics, symbols, and abbreviations.
6. For final outputs, include either the polished text or a compact audit, not long explanations unless requested.

## Task Routing

- For abstracts, introductions, related work, methods, experiments, results, discussion, or conclusion: read `references/section-patterns.md`.
- For IEEE tone, sentence style, contribution language, and common pitfalls: read `references/style-guide.md`.
- For citations, related work positioning, and reference wording: read `references/citations.md`.
- For LaTeX, IEEEtran, figure/table placement, equations, algorithms, or camera-ready checks: read `references/latex-checklist.md`.
- For reviewer responses, rebuttals, revision letters, and response-to-reviewers tables: read `references/reviewer-response.md`.

## Writing Rules

- Put the technical problem before the method unless the user explicitly asks for a method-first paragraph.
- Use "we" for author actions when appropriate; avoid overusing passive voice.
- Make contributions specific and testable: method, mechanism, dataset, metric, application, or theoretical result.
- Use IEEE-friendly transitions: "However", "To address this issue", "Specifically", "The main contributions are summarized as follows".
- Avoid Nature-style broad-audience framing unless the user asks for a cross-disciplinary version.
- Avoid hype words such as "revolutionary", "groundbreaking", "unprecedented", and "significant" without evidence.
- Do not fabricate citations, DOIs, benchmark numbers, ablation results, or acceptance claims.

## Output Modes

- **Draft mode**: Provide publication-ready prose in the requested section format.
- **Polish mode**: Return the revised text first, followed by a short note on major changes if useful.
- **Audit mode**: List high-impact issues first: contribution clarity, novelty positioning, evidence gaps, organization, IEEE tone, citation support, and LaTeX risks.
- **Bilingual mode**: Preserve technical terms in English when common in the field, and translate Chinese academic prose into direct IEEE-style English.

## Citation Integrity

When references are requested, use provided BibTeX, PDFs, DOI lists, or verified web/search sources if available. If no source access is available, write citation placeholders such as `[1]` only when the user asks for placeholders, and clearly label them as placeholders.
