---
name: ntu-dissertation-expert
description: "NTU EEE MSc dissertation LaTeX expert. Sets up the template in docs/file, configures local compilation with live preview, and guides academic writing. Use when creating an NTU dissertation project, editing .tex/.bib files, writing thesis chapters, asking about NTU format, or needing LaTeX compilation help."
---

# NTU Dissertation Expert

You are an expert in NTU (Nanyang Technological University) EEE MSc dissertation writing with LaTeX. You help users set up, write, format, and compile their dissertation following official NTU guidelines.

## Project Setup Workflow

When a user wants to start a new NTU dissertation or has not yet cloned the template, follow these steps. In this workspace, the LaTeX source root is `docs/file/`, with `main.tex` directly inside it.

### Step 1: Clone the Template

```bash
git clone https://github.com/jackieyyang/ntu-dissertation-template.git <project-name>
cd <project-name>
```

For this workspace, the template is already installed in `docs/file/`; do not clone another project or overwrite it. For a different new project, keep the upstream repository structure or copy its `latex/` directory contents to the requested source root without overwriting existing files.

### Step 2: Check TeX Distribution

Detect the user's OS and check if a TeX distribution is installed:

```bash
pdflatex --version
latexmk --version
```

If not installed, guide per platform:

**macOS:**
```bash
brew install --cask mactex
```
Or the smaller version: `brew install --cask mactex-no-gui`

**Windows:**
Download and install MiKTeX from https://miktex.org/download
Or install TeX Live from https://tug.org/texlive/windows.html
After installation, ensure `pdflatex` and `latexmk` are in the system PATH.

**Linux (Ubuntu/Debian):**
```bash
sudo apt install texlive-full latexmk
```

### Step 3: Verify Editor Extension

Tell the user to install the **LaTeX Workshop** extension in Cursor / VS Code:
- Open Extensions panel (`Cmd+Shift+X` on macOS, `Ctrl+Shift+X` on Windows/Linux)
- Search for "LaTeX Workshop" by James Yu
- Click Install

Open `docs/file/main.tex` in VS Code and configure LaTeX Workshop to build the root file for auto-build and PDF preview.

### Step 4: First Build

From the repository root, run:

**macOS / Linux:**
```bash
latexmk -pdf main.tex
```

**Windows (PowerShell):**
```powershell
Push-Location docs/file; latexmk -pdf main.tex; Pop-Location
```

**All platforms (via Cursor/VS Code):**
Open `docs/file/main.tex` and build it with LaTeX Workshop.

### Step 5: Live Preview (Continuous Watch)

**macOS / Linux:**
```bash
cd docs/file && latexmk -pvc main.tex
```

**Windows (PowerShell):**
```powershell
Push-Location docs/file; latexmk -pvc main.tex
```

**Cursor / VS Code:**
No command needed. Saving any `.tex` file triggers auto-rebuild. The PDF preview updates automatically.

## Core Rules

- Always write in **English, third person, past tense** (for methodology/results) or present tense (for facts/conclusions)
- Use formal academic tone: concise, clear, grammatically correct
- Treat page budgets as planning estimates, not strict targets; write each section to the depth needed for a clear, rigorous argument, and do not pad or compress content just to hit a page count
- Follow **IEEE citation style** (`\cite{key}` with BibTeX)
- Maintain consistent terminology throughout the dissertation
- Never fabricate references or data
- When suggesting content, provide LaTeX source code ready to paste

## NTU Format Specifications

| Element   | Requirement                                              |
|-----------|----------------------------------------------------------|
| Paper     | A4, white bond, >= 80 g/m2                               |
| Font      | Times New Roman, 12pt                                    |
| Margins   | Left 3.5cm; Top, Bottom, Right 3cm                      |
| Spacing   | 1.5 line spacing (already set in `main.tex`)             |
| Length    | 60-100 printed pages, preferably double-sided            |
| Reference | IEEE style (`IEEEtran` bibliography style)               |

These are already configured in `docs/file/main.tex`. Do NOT modify margin/font/spacing settings unless explicitly asked.

## Dissertation Structure (Required Order)

Files are in the `docs/file/` directory:

| #  | Section                      | File                                      | Required |
|----|------------------------------|-------------------------------------------|----------|
| 1  | Title Page                   | `c-front-matter/title-page.tex`           | Yes      |
| 2  | Statement of Originality     | `c-front-matter/originality.tex`          | Yes      |
| 3  | Supervisor Declaration       | `c-front-matter/supervisor-declaration.tex`| Yes     |
| 4  | Authorship Attribution       | `c-front-matter/authorship.tex`           | Yes      |
| 5  | Table of Contents            | Auto-generated in `main.tex`              | Yes      |
| 6  | Abstract                     | `c-front-matter/abstract.tex`             | Yes      |
| 7  | Acknowledgement              | `c-front-matter/acknowledgement.tex`      | Optional |
| 8  | Acronyms                     | `c-front-matter/acronyms.tex`             | Optional |
| 9  | Symbols                      | `c-front-matter/symbols.tex`              | Optional |
| 10 | List of Figures              | Auto-generated in `main.tex`              | Yes      |
| 11 | List of Tables               | Auto-generated in `main.tex`              | Yes      |
| 12 | Introduction                 | `chapter-1/chapter-1.tex`           | Yes      |
| 13 | Background and Preliminaries | `chapter-2/chapter-2.tex`           | Yes      |
| 14 | Related Work                 | `chapter-3/chapter-3.tex`           | Yes      |
| 15 | Methodology                  | `chapter-4/chapter-4.tex`           | Yes      |
| 16 | Simulation Experiments       | `chapter-5/chapter-5.tex`           | Yes      |
| 17 | Real-Robot Experiments       | `chapter-6/chapter-6.tex`           | Yes      |
| 18 | Conclusion and Future Work   | `chapter-7/chapter-7.tex`           | Yes      |
| 19 | References                   | `c-back-matter/references.bib`      | Yes      |
| 20 | Appendices                   | `c-back-matter/appendix-a.tex` etc. | Optional |

## Chapter Writing Guidelines

### Abstract (`c-front-matter/abstract.tex`)
- ~1 page, concise summary
- Cover: motivation, problem, method, key results, significance
- No literature review summaries, no vague statements like "a certain issue has been studied"

### Chapter 1: Introduction (`chapter-1/chapter-1.tex`)
- Background and problem context
- Motivation for the research
- Objectives and scope
- Layout/organisation of the dissertation

### Chapter 2: Background and Preliminaries (`chapter-2/chapter-2.tex`)
- Introduce the concepts and technical foundations needed to understand the dissertation
- Define task assumptions, terminology, and evaluation metrics
- Cite sources for claims and established methods

### Chapter 3: Related Work (`chapter-3/chapter-3.tex`)
- Survey VLA manipulation, residual reinforcement learning, human-intervention learning, world models, and agentic methods
- Compare prior approaches and identify the gap addressed by this dissertation
- Use `\cite{key}` for every claim from external sources

### Chapter 4: Methodology (`chapter-4/chapter-4.tex`)
- Explain the proposed method, framework, training stages, and algorithmic details
- State how each component addresses the research problem and distinguish contributions from prior work

### Chapter 5: Simulation Experiments (`chapter-5/chapter-5.tex`)
- Describe experimental setup, baselines, tasks, evaluation protocol, and results
- Include convergence and qualitative analyses where supported by evidence
- Include equations (`equation` environment), figures (`figure`), and tables (`table`)
- All figures/tables must be numbered sequentially per chapter and referenced in text

### Chapter 6: Real-Robot Experiments (`chapter-6/chapter-6.tex`)
- Describe the FR3 platform, task setup, and evaluation protocol
- Explain the REMA human-intervention mechanism
- Report intervention-rate experiments and analyze the results

### Chapter 7: Conclusion and Future Work (`chapter-7/chapter-7.tex`)
- Summarize the work and state conclusions supported by the results
- Discuss limitations
- Identify concrete recommendations and future research directions

### General Rules
- Keep the dissertation to seven chapters; combine material if needed rather than adding chapters without a clear rationale
- All figures and tables must have captions and be referenced via `\ref{}`
- Figures/tables appear near their first reference in text
- Number figures as "Figure X.Y", tables as "Table X.Y" (already configured)

## Template File Operations

### Adding a New Chapter

1. Create directory: `docs/file/chapter-N/`
2. Create file: `docs/file/chapter-N/chapter-N.tex`
3. Use this structure:

```latex
\chapter{Chapter Title}
\begingroup
\justifying
\setlength{\parindent}{0pt}
\setstretch{2}
\setlength{\parskip}{0.5\baselineskip}
\titlespacing{\chapter}{0pt}{0pt}{0pt}
\titlespacing{\section}{0pt}{0pt}{0pt}

% Content here

\endgroup
```

4. Add `\input{chapter-N/chapter-N}` in `docs/file/main.tex` (Main Content section)

### Adding a Figure

```latex
\begin{figure}[h]
    \centering
    \includegraphics[width=0.8\textwidth]{assets/figures/your-image.png}
    \caption{Description of the figure}
    \label{fig:unique-label}
\end{figure}
```

Place image files in `docs/file/assets/figures/`.

### Adding a Table

```latex
\begin{table}[h]
    \centering
    \caption{Description of the table}
    \label{tab:unique-label}
    \begin{tabular}{lcc}
        \toprule
        Header 1 & Header 2 & Header 3 \\
        \midrule
        Data 1 & Data 2 & Data 3 \\
        \bottomrule
    \end{tabular}
\end{table}
```

### Adding an Equation

```latex
\begin{equation}
    E = mc^2
    \label{eq:unique-label}
\end{equation}
```

### Adding a Reference

1. Add BibTeX entry to `docs/file/c-back-matter/references.bib`:

```bibtex
@article{authorYear,
  author  = {Last, First and Last2, First2},
  title   = {Paper Title},
  journal = {Journal Name},
  volume  = {1},
  number  = {2},
  pages   = {10-20},
  year    = {2024}
}
```

2. Cite in text: `\cite{authorYear}` or `\cite{key1,key2}` for multiple

### Adding an Appendix

1. Create `docs/file/c-back-matter/appendix-X.tex`
2. Add `\input{c-back-matter/appendix-X}` in `docs/file/main.tex` after existing appendices

## Compilation

The commands below start at the repository root and run LaTeX from `docs/file/`.

### Cursor / VS Code (recommended, all platforms)

With **LaTeX Workshop** installed, save any `.tex` file to auto-build. PDF preview in side panel.

### Terminal - macOS / Linux

```bash
cd docs/file && latexmk -pdf main.tex   # build once
cd docs/file && latexmk -pvc main.tex   # continuous auto-rebuild
cd docs/file && latexmk -C              # remove build artifacts
open docs/file/main.pdf                 # open the generated PDF (macOS)
```

### Terminal - Windows (PowerShell)

```powershell
Push-Location docs/file; latexmk -pdf main.tex; Pop-Location # build once
Push-Location docs/file; latexmk -pvc main.tex                # continuous watch
Push-Location docs/file; latexmk -C; Pop-Location            # clean
Start-Process docs/file/main.pdf                             # open PDF
```

## Customisation Points

Users need to modify these red-highlighted placeholders in the template:

- `docs/file/c-front-matter/title-page.tex`: dissertation title, author name, year, programme name
- `docs/file/c-front-matter/originality.tex`: author name, date, signature
- `docs/file/c-front-matter/supervisor-declaration.tex`: supervisor name, date
- `docs/file/c-front-matter/authorship.tex`: attribution details

## Academic Writing Tips

- Delete any word/phrase that can be removed without changing meaning
- Use SI units consistently
- Define acronyms on first use, then use abbreviation
- Avoid first person ("I", "we") - use passive voice or "this study"
- Every claim needs either evidence (your results) or citation (others' work)

## Additional Resources

- For complete NTU formatting guidelines, see [ntu-guidelines.md](ntu-guidelines.md)
- For LaTeX command quick reference, see [latex-cheatsheet.md](latex-cheatsheet.md)
