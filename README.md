# DTU LaTeX Report Template

A clean, well-commented LaTeX report template for students at **Danmarks Tekniske Universitet (DTU)**. Designed for electrical engineering courses but suitable for any DTU report.

## Preview

The compiled PDF is included in the repository — see [`main.pdf`](main.pdf).

## Quick Start

1. **Clone** the repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/dtu-latex-template.git
   cd dtu-latex-template
   ```
2. **Compile** with latexmk (nomenclature builds automatically):
   ```bash
   latexmk -pdf main.tex
   ```
3. **Edit** — open `main.tex` and start writing.

### Requirements

| Tool | Tested with |
|------|-------------|
| TeX distribution | MiKTeX (Windows) |
| Build tool | latexmk |
| Editor | Any (VS Code + LaTeX Workshop recommended) |

All packages used are available in MiKTeX and TeX Live.

## Project Structure

```
├── main.tex               ← root document — compile this
├── .latexmkrc             ← auto-builds nomenclature (no manual makeindex)
├── .gitignore             ← keeps compiled junk out of Git (PDF is tracked)
├── document.bib           ← BibTeX references (IEEE style)
├── sources/
│   ├── 0_frontpage.tex    ← title page with DTU logo and red rules
│   ├── 1_introduction.tex ← example body section
│   └── 9_nomenclat.tex   ← abbreviations and symbols list
├── figures/               ← put your images here
└── root/
    └── dtu_logo.pdf       ← official DTU logo (Corporate Red)
```

## What's Included

### Document Setup
- **12pt Times New Roman** body font (IEEE standard via `mathptmx`)
- **A4 paper**, 2.54 cm margins
- **UTF-8 encoding** — Danish characters (ae, oe, aa) work out of the box
- **IEEE citation style** (`ieeetr`) with BibTeX

### Pages
| Page | Description |
|------|-------------|
| Title page | DTU logo, red horizontal rules, title, author, date |
| Abstract | Placeholder abstract (front matter, not in TOC) |
| Table of Contents | Auto-generated |
| Body sections | Multi-file via `\input{}` |
| List of Figures | Auto-generated |
| List of Tables | Auto-generated |
| Nomenclature | Abbreviations and symbols (auto-built) |
| References | IEEE numbered style `[1]` |
| Appendix | Ready to use |

### Headers & Footers
- **Header:** document title (left), current section (right)
- **Footer:** DTU logo + "Technical University of Denmark" describer (left), page number (centre)
- Follows [designguide.dtu.dk/brand-hierarchy](https://designguide.dtu.dk/brand-hierarchy)

### Engineering Packages
| Package | What it does | Example |
|---------|-------------|---------|
| `siunitx` | SI units and numbers | `\qty{230}{\volt}` |
| `circuitikz` | Circuit diagrams | `\draw (0,0) to[R, l=$R_1$] (2,0);` |
| `pgfplots` | Data plots | `\addplot coordinates {(0,0)(1,1)};` |
| `booktabs` | Professional tables | `\toprule`, `\midrule`, `\bottomrule` |
| `amsmath` | Equations | `\begin{align}...\end{align}` |

### Other Notable Packages
- `hyperref` — clickable cross-references and PDF bookmarks
- `cleveref` — smart references (`\cref{fig:x}` auto-inserts "Figure")
- `listings` + `matlab-prettifier` — MATLAB code blocks
- `nomencl` — symbol/abbreviation list
- `fancyhdr` — custom headers and footers

## How to Customise

### Change the title
Edit one line in `main.tex`:
```latex
\title{Your Report Title Here}
```
The title automatically appears on the frontpage and in the header.

### Change the author
Edit `sources/0_frontpage.tex`:
```latex
Your Name — sXXXXXX  % replace with your name and student ID
```

### Add a new section
1. Create a new file, e.g. `sources/2_theory.tex`
2. Add it in `main.tex`:
   ```latex
   \section{Theory} \label{ch2}
   \input{sources/2_theory.tex}
   ```

### Add a nomenclature entry
Add a line in `sources/9_nomenclat.tex`:
```latex
\nomenclature{PWM}{Pulse Width Modulation}
```

## DTU Branding

- Logo: official `dtu_logo.pdf` in Corporate Red
- Colour: DTU red `#990000` (defined as `\color{dtured}`)
- Footer describer follows [designguide.dtu.dk/brand-hierarchy](https://designguide.dtu.dk/brand-hierarchy)

## License

This template is provided as-is for DTU students. The DTU logo is property of Danmarks Tekniske Universitet and must be used in accordance with [DTU's design guidelines](https://designguide.dtu.dk/).
