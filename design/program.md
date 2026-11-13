# Research Program

## Purpose

Go Thinking Lab is a learning-led research program about strategic play,
software construction, cultural storytelling, and the practice of AI research.
Its intended outcome is a set of small, defensible project proposals supported
by reading, observation, and reproducible software experiments.

## Four connected strands

### 1. Go (weiqi): rules and strategic concepts

Build practical familiarity with the board, turns, liberties, capture, ko,
territory, life and death, and scoring. Use annotated positions and short
practice games to make questions concrete.

### 2. Go (programming language): executable models

Learn Go by incrementally implementing a board representation, legal-move
checks, group/liberty analysis, captures, and tests. Document the rule
assumptions explicitly; scoring and rule variations should not be smuggled into
the implementation as universal defaults.

### 3. *Hikaru no Go*: representation and learning

Study how the series represents mentorship, practice, competition, expertise,
and the social life of Go. Compare narrative choices with historical and
educational sources rather than treating fiction as a rules reference.

### 4. *The Thinking Game*: research in public

Use the documentary as a case study in how AI research is framed for a broad
audience: teams, long-term goals, milestones, evaluation, and the relationship
between a technical result and its public meaning. Keep scene observations,
external claims, and personal interpretation separate, and record timestamps
and verifiable sources.

## Initial research questions

1. Which Go concepts are easiest to teach through a small, tested software
   model, and where does the model fail to capture human judgment?
2. How does *Hikaru no Go* portray the acquisition of expertise, and which
   parts of that portrayal align with or diverge from documented Go practice?
3. How does *The Thinking Game* narrate the development and evaluation of AI?
   Which claims can be checked against papers, code, and other primary sources?
4. Can the Go–Tetris comparisons in the existing manuscript be stated as
   operational definitions and tested on examples, rather than presented as
   universal equivalences?
5. What can open research repositories teach a new programmer about
   reproducibility, documentation, and the gap between a research paper and a
   runnable artifact?

## Method and outputs

- Keep an annotated bibliography with source type and claim being supported.
- Use game records and small board positions as examples; record rule set and
  board size.
- Build software in small increments, with unit tests for each rule and
  documented limitations.
- Maintain episode/scene notes with timestamps for the media studies.
- For each proposal, state a research question, motivation, related work,
  method, expected artifact, evaluation plan, risks, and open assumptions.
- Review claims for counterexamples before turning them into design principles.

## First phase

1. Establish a source list for Go rules, *Hikaru no Go*, *The Thinking Game*,
   Go-playing AI, and research reproducibility.
2. Learn the core rules through a small number of annotated positions.
3. Create a minimal Go-language board model and tests.
4. Revisit the Go–Tetris manuscript and turn one comparison into a falsifiable
   question.
5. Draft one proposal that connects a learning artifact to an observable
   research question.

## Scope and care

This is an independent learning and proposal-development project, not an
official DeepMind, Google, or media-franchise project. It will cite and link
to sources rather than redistribute them. The program does not assume that
fictional scenes document real practice, that a documentary is a complete
technical record, or that a research code release is a turnkey reproduction.
