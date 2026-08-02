BUILD_DIR := build
LATEX := pdflatex
FLAGS := -interaction=nonstopmode -halt-on-error

.PHONY: pdf clean

pdf:
	mkdir -p $(BUILD_DIR)
	$(LATEX) $(FLAGS) -output-directory=$(BUILD_DIR) main.tex
	$(LATEX) $(FLAGS) -output-directory=$(BUILD_DIR) main.tex
	$(LATEX) $(FLAGS) -output-directory=$(BUILD_DIR) main.tex

clean:
	rm -rf $(BUILD_DIR)
