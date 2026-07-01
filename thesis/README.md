# Thesis

Master's thesis drafting. This is separate from the conference paper — it covers
a broader scope, includes the full diagnostic arc of experiments, and is written
at a different level of detail.

## Working title

*Wearable Piezoelectric Sensing for Speech Enhancement: Characterisation,
Limitations, and Scaling Directions*

(Placeholder — update when confirmed with advisor.)

## Chapter outline

| Chapter | Title | Status |
|---|---|---|
| 1 | Introduction | draft |
| 2 | Related work | outline |
| 3 | System design: FASE-ACT | draft |
| 4 | Articulatory content of the piezo signal | in progress |
| 5 | Enhancement: does sensor content help? | in progress |
| 6 | Recognition: content-rewarding task probe | in progress |
| 7 | Discussion and scaling directions | not started |
| 8 | Conclusion | not started |

## Directory layout

```
chapters/    One .tex file per chapter
figures/     Figures shared across chapters (paper figures may be symlinked)
```

## Building the thesis

```bash
cd thesis/
pdflatex thesis_main.tex      # or latexmk -pdf thesis_main.tex
```

(Add `thesis_main.tex` to this folder when drafting begins.)
