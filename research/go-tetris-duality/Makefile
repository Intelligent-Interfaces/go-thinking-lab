# Makefile for Go-Tetris Exploratory Design Manuscript

PDFLATEX := $(shell command -v pdflatex 2>/dev/null || echo /Library/TeX/texbin/pdflatex)
BIBTEX   := $(shell command -v bibtex 2>/dev/null || echo /Library/TeX/texbin/bibtex)

all: main.pdf

main.pdf: main.tex references.bib figures/fig1_duality.tex figures/fig2_annihilation.tex
	$(PDFLATEX) -interaction=nonstopmode main.tex
	$(BIBTEX) main
	$(PDFLATEX) -interaction=nonstopmode main.tex
	$(PDFLATEX) -interaction=nonstopmode main.tex

clean:
	rm -f *.aux *.log *.out *.bbl *.blg *.toc *.synctex.gz

distclean: clean
	rm -f main.pdf
