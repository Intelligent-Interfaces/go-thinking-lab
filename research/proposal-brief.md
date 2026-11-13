# Proposal Brief: Learning Strategic Thinking Through Go

**Status:** Initial framing; questions and methods need source review.

## Working question

How can a small, tested Go-language model of selected Go (weiqi) rules support
beginner learning, and how do fictional and documentary accounts of expertise
shape what learners think strategic and AI research involve?

## Motivation

This program brings together four complementary activities: learning the game,
learning the programming language, studying *Hikaru no Go*, and reflecting on
AI research through *The Thinking Game*. The connection is educational rather
than an assumption that these activities are equivalent. A runnable model can
make selected rules inspectable; media analysis can prompt questions about
mentorship, expertise, competition, and public accounts of research.

## Candidate work packages

1. **Rules model:** implement a small board and selected rules in Go, with
   explicit assumptions and tests.
2. **Learning journal:** keep annotated positions and reflect on which rule
   concepts become clearer or remain difficult.
3. **Media study:** record source-grounded notes on how learning and research
   are represented in *Hikaru no Go* and *The Thinking Game*.
4. **Prior-work review:** select one comparison from the Go–Tetris manuscript,
   define measurable terms, and look for counterexamples.
5. **Research-artifact study:** examine selected projects in the DeepMind
   repository for documentation, dependencies, tests, and reproducibility
   instructions.
6. **Software construction case study:** use the Go environment's GTP
   coordinate parser as a concrete example of defect analysis, representation
   invariants, regression testing, and transparent reporting of validation
   limits. See the [case study](software-construction-case-study.md).
7. **Architecture and symmetry study:** use an evidence-linked catalogue of
   sequence-modeling ideas to define a small-board Go experiment comparing
   attention, state-space, and \(D_4\)-equivariant approaches under a fixed
   ruleset, data split, and compute budget. See the [Transformer research
   update](after-attention-update.tex).

## Evaluation ideas

- Tests demonstrate that the software follows its stated rules for selected
  positions, including edge cases.
- A software-construction case study connects a reported defect to a precise
  invariant, reproducible tests, and explicit limits on what the evidence
  establishes.
- A learning log records concepts understood, misconceptions found, and
  changes made after testing.
- Media claims are tied to specific scenes or episodes and checked against
  independent sources where possible.
- Any Go–Tetris comparison has an explicit definition, examples, limitations,
  and at least one attempted counterexample.
- A proposal can be followed by another learner using the cited sources and
  documented steps.
- Architecture comparisons state their assumptions and evidence status,
  distinguish the game of Go from the Go programming language, and measure
  symmetry behavior rather than infer it from model names.

## Open decisions for later drafts

- Which Go ruleset and board size should the initial model use?
- Should the first software artifact be a command-line board, a rules library,
  or a visual teaching tool?
- Which editions, episodes, and authoritative sources will be used for the
  media study?
- Which DeepMind repository projects best illustrate reproducibility or
  game-playing research, and what is their relationship to the documentary's
  narrative?
- What audience and learning outcome should a first proposal prioritize?

## Related materials

- [Research index](README.md)
- [Program design](../design/program.md)
- [Story and viewing notes](../stories/README.md)
