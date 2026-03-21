# Changelog

All notable changes to this DTU LaTeX report template are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/).

## [1.0.0] — 2026-03-21

Complete modernisation of the original DTU student template.

### Added
- **Abstract page** between frontpage and table of contents (roman numeral front matter, not in TOC)
- **Engineering packages:** `siunitx` (SI units), `circuitikz` (circuit diagrams), `pgfplots` (data plots)
- **Smart cross-referencing** with `cleveref` (loaded after `hyperref`)
- **Times New Roman font** via `mathptmx` (IEEE standard) for body and math
- **Helvetica** via `helvet` for DTU describer text in footer
- **DTU red colour** `#990000` defined as `\definecolor{dtured}{HTML}{990000}`
- **DTU logo in footer** (left side) with "Technical University of Denmark" describer per [designguide.dtu.dk/brand-hierarchy](https://designguide.dtu.dk/brand-hierarchy)
- **`.latexmkrc`** — auto-builds nomenclature (no manual `makeindex` step)
- **`.gitignore`** — excludes LaTeX temp files, keeps PDF tracked for GitHub preview
- **Section heading formatting** via `titlesec` — sections uppercase, subsections normal
- **TOC/LOF/LOT formatting** via `tocloft` — consistent bold titles, tighter spacing
- **Comments on every `\usepackage`** explaining what it does and when to use it
- **Section comments** throughout `main.tex` explaining document structure
- **Step-by-step custom list** environment (`steps`)

### Changed
- **Encoding:** `\usepackage[latin2]{inputenc}` → `\usepackage[utf8]{inputenc}`
- **Margins:** 2.25 cm → 2.54 cm (1 inch, standard)
- **Logo:** updated to `root/dtu_logo.pdf` (official Corporate Red PDF); removed references to old `dtu.png`, `logo.pdf`, `small_logo.pdf`
- **Frontpage title** now uses `\Title` macro (synced with `main.tex` `\title{}`) instead of hardcoded text
- **Frontpage rules** coloured DTU red
- **Table in `1_introduction.tex`** converted from old `|c|c|c|` + `\hline` style to `booktabs` (`\toprule`, `\midrule`, `\bottomrule`, no vertical lines)
- **`\makenomenclature`** moved from `9_nomenclat.tex` to `main.tex` preamble (correct placement)
- **`headheight`** consolidated to single `26pt` value in `geometry` (removed conflicting `\setlength{\headheight}{16pt}`)

### Removed
- **Duplicate `\usepackage{titling}`** (was loaded twice)
- **Duplicate `\usepackage{booktabs,caption}`** (was loaded twice)
- **Triple `\lhead{\Title}`** — cleaned up to single declaration
- **`\usepackage{indentfirst}`** — removed (LaTeX default paragraph spacing)
- **Obsolete `latin2` encoding**
