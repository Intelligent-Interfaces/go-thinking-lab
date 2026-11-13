# Research

This folder holds the program's questions, source notes, and proposal drafts.
Start with the [proposal brief](proposal-brief.md); update it as evidence is
collected.

## Software construction case study

- [Go coordinate parsing](software-construction-case-study.md) — a focused
  examination of a GTP coordinate parser fix in the DeepMind Research
  `physics_planning_games` Go environment. It records the defect, invariant,
  regression evidence, validation limits, and next experiments.
- [ACM-style paper source](software-construction-case-study.tex) and
  [rendered PDF](software-construction-case-study.pdf) — the paper version of
  the case study, with its [bibliography](software-construction-case-study.bib).

To rebuild the paper from this directory, use `pdflatex` and `bibtex`:

```sh
pdflatex software-construction-case-study.tex
bibtex software-construction-case-study
pdflatex software-construction-case-study.tex
pdflatex software-construction-case-study.tex
```

## Transformer research update

- [After “Attention Is All You Need”](after-attention-update.tex) — a
  2017–2025 update, a screened and annotated sample of “all you need” title
  variants, and proposed contributions for AI Expressions and the Go
  Thinking Lab.
- [Rendered PDF](after-attention-update.pdf) and
  [bibliography](after-attention-update.bib).

Rebuild from this directory with:

```sh
pdflatex after-attention-update.tex
bibtex after-attention-update
pdflatex after-attention-update.tex
pdflatex after-attention-update.tex
```

## AI Expressions and love

- [Love Is All You Need](love-is-all-you-need.tex) — a perspective essay
  connecting AI Expressions' opening commitment to love with Chapman's
  love-language vocabulary and bell hooks' ethical account of love. It
  treats the language categories as optional design prompts, not user
  diagnoses, and proposes a care-oriented interaction contract.
- [Rendered PDF](love-is-all-you-need.pdf) and
  [bibliography](love-is-all-you-need.bib).

Rebuild from this directory with:

```sh
pdflatex love-is-all-you-need.tex
bibtex love-is-all-you-need
pdflatex love-is-all-you-need.tex
pdflatex love-is-all-you-need.tex
```

## Existing starting points

- [Go–Tetris duality manuscript](../../../research/games/go-tetris-duality/README.md)
  — an existing manuscript making structural comparisons between Go and
  Tetris. Treat its claims as hypotheses for formalization and critical
  evaluation. The folder includes a LaTeX source, bibliography, and PDF.
- [DeepMind Research](../../../deepmind-research/README.md) — a public
  collection of implementations and illustrative code accompanying research
  publications. It can inform study of research artifacts and reproducibility.

These are distinct sources: the first is the project's own prior work; the
second is an external research-code collection. Neither alone establishes the
story presented in *The Thinking Game*.

## Research note template

For each note, record:

- **Question**
- **Source and source type**
- **Specific claim or passage** (page, section, episode, or timestamp)
- **What the source supports**
- **What it does not establish**
- **Interpretation or hypothesis**
- **Follow-up / counterexample to seek**

Add one note or bibliography file per focused topic as the program grows.
