# Che Cheng - Academic CV

This folder contains the school- and advisor-neutral English CV for Fall 2027 PhD outreach and applications.

## Files

- `Che_Cheng_CV.tex`: editable LaTeX source.
- `../Che_Cheng_CV.pdf`: stable public PDF after compilation and visual review.
- `build/`: LaTeX auxiliary files.
- `CONTENT_CHECKLIST.md`: facts to reconfirm before external use.
- `TEMPLATE_LICENSE.md`: template attribution and license note.

## Compile

From this folder, run:

```bash
make
```

The Makefile compiles into `build/` and copies the final PDF to `../Che_Cheng_CV.pdf`.
The equivalent direct command is:

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error -synctex=1 \
  -outdir=build Che_Cheng_CV.tex
```

After any content update, render and check every page before sending the CV.

## Positioning

The CV is intentionally broad rather than tailored to one lab. COVIS is presented as ongoing work on physical belief under partial observability; MARS, Absorb3D, and PACE-Eval provide bounded evidence across multimodal grounding, 3D scene reasoning, and reliable evaluation.
