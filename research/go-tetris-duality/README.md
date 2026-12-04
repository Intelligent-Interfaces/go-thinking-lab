# Between Void and Matter

**Manuscript PDF**: [`main.pdf`](main.pdf) (Exploratory Design Paper)  
**LaTeX Master Source**: [`main.tex`](main.tex)  
**Bibliography**: [`references.bib`](references.bib) (compiled via BibTeX)  
**Author**: Intelligent Interfaces Group  
**Status**: Exploratory design draft (no hybrid implementation yet)

---

## Summary

This exploratory design paper examines structural contrasts between **Go** (weiqi) and **Tetris** as **design hypotheses** for fluid-interface hybrid games, rather than claiming a proved mathematical duality.

Key revisions and boundaries:
- **Corrected geometry & rules:** Distinguishes the **7 one-sided tetrominoes** used in Tetris from the **5 free tetrominoes**; corrects the **ponnuki** (4 orthogonally disconnected stones adjacent to **9** empty intersections on an empty interior board, not a 12-liberty tetromino); notes that Tetris stack height decreases on line clears; and states Go's two-true-eyes rule as a **sufficient** condition rather than an exact biconditional.
- **Counterexamples:** Explicitly tests the void-polarity hypothesis against counterexamples on both sides (*false eyes*, *dead eye shapes*, and *seki* in Go; *well columns* and *T-spin overhangs* in Tetris).
- **Testable hybrid specification:** Defines **Capillary Tetromino-Go (v0.1)**, a small $9\times 9$ ruleset with an explicit 4-step resolution order and 3 concrete unit-test invariants.
- **Implementation status:** No implementation or test suite for Capillary Tetromino-Go is included in this directory yet.

---

## Compilation

```bash
make
# or
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```
