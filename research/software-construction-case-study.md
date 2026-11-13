# Case Study: Go Coordinate Parsing as Software Construction

**Status:** Initial case study; targeted local checks completed, full project
test module not run.

## Context

The `physics_planning_games` project contains a physical board-game environment
for Go. Its Go logic translates between zero-based internal board positions and
Go Text Protocol (GTP) coordinates passed to an external Go engine:

- [Go logic implementation](../../../deepmind-research/physics_planning_games/board_games/go_logic.py)
- [Go logic tests](../../../deepmind-research/physics_planning_games/board_games/go_logic_test.py)
- [Project overview](../../../deepmind-research/physics_planning_games/README.md)

This case studies one small maintenance change in that code. It is an example
of research about software construction—not a claim that the environment or
the change is an official contribution to the original project.

## Question

Does the coordinate parser correctly decode every row number representable by
a 19×19 Go board, and can the expected behavior be expressed as a testable
invariant?

## Defect and hypothesis

The encoder forms a GTP coordinate from a column letter and the one-based row
number. The parser previously required a two-character string, which works
for rows 1–9 but rejects valid coordinates for rows 10–19. For example, an
internal position at row index 18 and column index 17 encodes as `s19`, but
the former parser's length assertion failed on that string.

**Hypothesis:** parsing the first character as the column and the remaining
characters as a positive row number will preserve the existing one-digit
behavior and correctly handle two-digit rows.

## Construction decision

The parser now reads the numeric suffix as a whole, converts the one-based GTP
row to the internal zero-based row, and raises `ValueError` for malformed
vertices. Pass handling is unchanged.

The core invariant is:

```text
decode(encode(position)) == position
```

for every valid board position. This is a representation round-trip property;
it does not establish that a move is legal under Go rules.

## Evidence collected

- The project test file now applies the existing encode/decode round-trip check
  to positions on rows 1, 2, 10, and 19, including `s10` and `s19`.
- A dependency-free local check of the parser and encoder passed for those
  positions and confirmed malformed examples raise `ValueError`.
- Python syntax checks and `git diff --check` passed.
- The project test module could not be run: importing the package failed
  because `dm_control` is not installed. The dependency-free check is useful
  evidence for the conversion functions, but does not replace the project test
  suite or an engine integration test.

## Limitations

- The round-trip samples do not exhaust all 361 intersections on a 19×19 board.
- The parser does not receive a board size, so it checks coordinate syntax and
  a positive row but cannot enforce that a coordinate is within a particular
  board's bounds. Legality must be checked by the game logic.
- The local check exercised the conversion functions without loading the
  environment or starting GnuGo; it does not demonstrate end-to-end behavior
  with OpenSpiel or an external engine.
- The parser and tests remain inside a module whose test setup depends on
  project-level packages and engine configuration. That coupling made a small
  conversion change harder to validate in this environment.

## Next experiment

1. Exhaustively test encode/decode round trips for each intersection on the
   supported board sizes.
2. Add tests for malformed syntax and coordinates that exceed a selected
   board's bounds at the layer that knows the board size.
3. Consider separating pure coordinate conversion from environment and engine
   initialization so its tests can run without heavyweight dependencies.
4. Run the full Go logic tests and a GTP integration test in an environment
   with the documented dependencies installed.

## Relevance to the program

This is a compact example of turning an observed software defect into a
falsifiable claim, expressing a representation invariant, adding regression
examples, and reporting the limits of available validation. It also makes an
important distinction for the Go Thinking Lab: this particular change is in
Python in an existing research artifact; it is not itself a Go-language
implementation or a study of Go strategy.
