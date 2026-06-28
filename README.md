IEEE Writing Skill

`ieee-writing` is a Codex skill for drafting, polishing, translating, and auditing IEEE-style academic papers.

It helps Codex write in a precise, technical, contribution-centered style suitable for IEEE conferences and journals, including IEEE Transactions, IEEE Access, ICASSP, INFOCOM, ICRA, IROS, and other IEEE-formatted venues.

## Features

- Draft IEEE-style paper sections
- Polish academic English for IEEE tone
- Translate Chinese technical writing into IEEE-style English
- Improve abstracts, introductions, related work, methods, experiments, results, discussions, and conclusions
- Audit contribution clarity, novelty positioning, evidence support, and organization
- Support IEEE citation wording and placeholder citation integrity
- Check common IEEE LaTeX and IEEEtran issues
- Help draft reviewer responses and rebuttal letters

## Installation

Clone or download this repository into your Codex skills directory:

```bash
git clone https://github.com/linjili/IEEE-skill.git ~/.codex/skills/ieee-writing
```

On Windows, the default path is usually:

```text
C:\Users\<your-username>\.codex\skills\ieee-writing
```

After installation, restart Codex so the skill can be discovered.

## Usage

Invoke the skill explicitly with `$ieee-writing`:

```text
Use $ieee-writing to draft an IEEE-style introduction for my paper.
```

```text
Use $ieee-writing to polish this abstract for an IEEE Transactions journal.
```

```text
Use $ieee-writing to translate this Chinese introduction into IEEE-style academic English.
```

```text
Use $ieee-writing to audit my related work section for IEEE paper quality.
```

```text
Use $ieee-writing to write a response to reviewers for an IEEE journal revision.
```

## What It Covers

The skill includes guidance for:

- IEEE abstract structure
- Introduction logic and contribution framing
- Related work positioning
- Method and experiment section organization
- Conclusion writing
- IEEE citation style
- LaTeX and IEEEtran checks
- Reviewer response writing

## Repository Structure

```text
ieee-writing/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── citations.md
    ├── latex-checklist.md
    ├── reviewer-response.md
    ├── section-patterns.md
    └── style-guide.md
```

## Notes

This skill does not replace official IEEE author instructions. Always check the target venue's latest template, page limits, anonymization rules, submission policy, and camera-ready requirements.

The skill should not fabricate citations, benchmark numbers, experimental results, DOIs, or acceptance claims.
```
