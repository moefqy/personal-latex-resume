# Personal LaTeX Resume Collection

[![Engine](https://img.shields.io/badge/Engine-XeLaTeX-008080.svg)](https://tug.org/xetex/)
[![Templates](https://img.shields.io/badge/Templates-4-0E4194.svg)](#template-details)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Introduction

This repository is my personal collection of LaTeX resume templates for different use cases.
Feel free to edit every template in your own detail and adapt them to match your profile and style.

## Requirements

- A TeX distribution:
	- macOS: MacTeX
	- Linux: TeX Live
	- Windows: MiKTeX or TeX Live
- `latexmk`
- `xelatex` (already configured in `latexmkrc` files)

## Template Details

This repository currently includes these templates, and more may be added over time.

### 1. Deedy Modified Resume
- Specs: compact profile for industry/software roles with one-page friendly structure.
- Layout: two-column format with strong section separation.
- Font: Product Sans family loaded from `assets/font/`.
- Bibliography support: yes, via `publications.bib` and bibliography section in `main.tex`.
- Last updated: supported through the `\lastupdated` command.
- Main files:
	- `deedy-modified-resume/main.tex`
	- `deedy-modified-resume/style/style.sty`
	- `deedy-modified-resume/publications.bib`

### 2. Bulma Academic Resume
- Specs: academic/research-oriented profile for publications, grants, and project highlights.
- Layout: single-column structure with clear section hierarchy.
- Font: Raleway family loaded from `assets/font/`.
- Bibliography support: yes, via `publications.bib` and bibliography section in `main.tex`.
- Last updated: supported through the `\lastupdated` command.
- Main files:
	- `bulma-academic-resume/main.tex`
	- `bulma-academic-resume/style/style.sty`
	- `bulma-academic-resume/publications.bib`

### 3. Xeno Academic CV
- Specs: clean academic CV (US Letter) styled with IEEE paper typography—strict uniform font scale, crisp serif hierarchy, and `ieeetr` numbered publications.
- Layout: single-column scholarly layout with left-aligned Small Caps section headers, hairline rules, and clean page-numbered footer.
- Font: TeX Gyre Termes family loaded from `assets/font/`.
- Bibliography support: yes, via `publications.bib` (`ieeetr` style) and bibliography section in `main.tex`.
- Last updated: supported through the `\lastupdated` command.
- Main files:
	- `xeno-academic-cv/main.tex`
	- `xeno-academic-cv/style/style.sty`
	- `xeno-academic-cv/publications.bib`

### 4. Europass CV
- Specs: European Union standard academic/professional CV (A4) with EQF levels, CEFR language self-assessment grid, and optional portrait support.
- Layout: two-column Europass rail structure with two-tone section rules and multi-page footer.
- Font: IBM Plex Sans family loaded from `assets/font/`.
- Bibliography support: yes, via `publications.bib` and bibliography section in `main.tex`.
- Last updated: supported through the `\lastupdated` command.
- Main files:
	- `europass-cv/main.tex`
	- `europass-cv/style/style.sty`
	- `europass-cv/publications.bib`

## Repository Structure

```text
.
|-- deedy-modified-resume/
|   |-- main.tex
|   |-- publications.bib
|   |-- latexmkrc
|   |-- assets/
|   `-- style/
|       `-- style.sty
|-- bulma-academic-resume/
|   |-- main.tex
|   |-- publications.bib
|   |-- latexmkrc
|   |-- assets/
|   `-- style/
|       `-- style.sty
|-- xeno-academic-cv/
|   |-- main.tex
|   |-- publications.bib
|   |-- latexmkrc
|   |-- assets/
|   `-- style/
|       `-- style.sty
|-- europass-cv/
|   |-- main.tex
|   |-- publications.bib
|   |-- latexmkrc
|   |-- assets/
|   `-- style/
|       `-- style.sty
`-- README.md
```



## How to Build?

```bash
cd <latex-resume>
latexmk -pdf main.tex
```

Output PDF will be generated in each template folder.

## Contact

For any inquiries or feedback, you can reach me at moefqy@rocketmail.com.