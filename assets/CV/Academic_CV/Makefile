MAIN := Che_Cheng_CV.tex
NAME := Che_Cheng_CV
BUILD := build
PUBLIC_PDF := ../Che_Cheng_CV.pdf

.PHONY: all clean
all:
	mkdir -p $(BUILD)
	latexmk -pdf -interaction=nonstopmode -halt-on-error -synctex=1 -outdir=$(BUILD) $(MAIN)
	cp $(BUILD)/$(NAME).pdf $(PUBLIC_PDF)

clean:
	latexmk -C -outdir=$(BUILD) $(MAIN)
