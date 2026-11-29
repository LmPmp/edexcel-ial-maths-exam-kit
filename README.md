# IAL Maths Mock Exam LaTeX Kit

LaTeX source and practical guidance for producing original International A Level mathematics mock papers in a familiar exam-paper format.

> **Independent resource.** This repository is not affiliated with, endorsed by, or produced by Pearson or Edexcel. It contains no Pearson logo and its papers are not official examination materials. Edexcel is used only to identify the qualification and specification being supported.

## Contents

- [`templates/IAL-P1-template.tex`](templates/IAL-P1-template.tex) — the current P1 starting source.
- [`examples/`](examples/README.md) — personal mock-paper examples across P1, P2, P3, P4, M3, and S2, with diagrams and a P3 preview PDF.
- [`docs/AI-MOCK-EXAM-PIPELINE.md`](docs/AI-MOCK-EXAM-PIPELINE.md) — a question-by-question workflow for planning, writing, checking, and typesetting a mock exam, with reusable prompts.

The P1 file is a worked source template: replace its question content while keeping the page structure and LaTeX layout you want to reuse. The example papers are kept separately so readers can see how the format works across units.

## Compile the LaTeX

The template uses the `exam` document class and packages from a standard TeX Live installation, including TikZ/PGFPlots, `geometry`, `marginnote`, and `enumitem`.

1. Install TeX Live or another LaTeX distribution that includes those packages.
2. Clone or download this repository.
3. From the repository root, run `cd templates`, then compile with `pdflatex -interaction=nonstopmode IAL-P1-template.tex`. Run it twice so TikZ page overlays can settle. `latexmk -pdf IAL-P1-template.tex` is also suitable.
4. Open the PDF and inspect every page, especially page breaks, diagrams, marks boxes, and the right-hand margin. The source uses A4 page geometry and page-positioned TikZ elements; inspect the output after changing paper size, margins, or diagram scaling.

## Editing a paper

- Save a new copy of the `.tex` file for each mock paper.
- Replace question text, values, diagrams, and mark totals while retaining the layout commands you want.
- Keep qualification and unit boundaries explicit. For example, do not add geometric sequences or the binomial theorem to an IAL P1 paper unless the current specification expressly places them there.
- Check that question marks sum to the stated total and that every question has a complete, independently verified solution.
- Use the AI workflow in [`docs/AI-MOCK-EXAM-PIPELINE.md`](docs/AI-MOCK-EXAM-PIPELINE.md) when generating new questions.

## Reuse and attribution

This repository does not currently grant a reuse licence. Unless a licence is added, copyright remains with the author; public visibility on GitHub does not by itself grant permission to redistribute or adapt the files. The qualification names and marks belong to their respective owners.
