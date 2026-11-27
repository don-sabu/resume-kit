# AGENTS.md — Agent Guidelines for Resume Kit

Welcome! This repository contains a minimal, containerized, version-controlled LaTeX resume template designed for automated builds and consistent output across any machine.

---

## 1. Project Overview & Architecture

- **Engine**: LaTeX compiled via `latexmk` inside a lightweight Debian/TeX Live Docker container.
- **Goal**: High-quality, ATS-friendly PDF resume compilation without requiring TeX installed on the host machine.
- **Output**: `build/main.pdf` (local) or `<username>_<tag>.pdf` (GitHub Release).

### File Structure

```
├── Makefile                    # Make targets to build Docker image and compile PDF
├── Dockerfile                  # Minimal TeX Live 2024 environment with required packages
├── texlive.profile             # TeX Live non-interactive installation profile
├── src/
│   ├── main.tex                # Root LaTeX file: metadata and section imports (\input)
│   ├── resume.cls              # Custom LaTeX document class (geometry, fonts, environments)
│   └── sections/               # Modular LaTeX files for each resume section
│       ├── 01_Header.tex       # Name, contact info, portfolio/social links
│       ├── 02_Introduction.tex # Professional summary
│       ├── 03_Education.tex    # Degrees, university, graduation dates, GPA
│       ├── 04_Experience.tex   # Work history (contains active bullets + banked bullets in comments)
│       ├── 05_Projects.tex     # Project entries, descriptions, and tech stacks
│       ├── 06_Skills.tex       # Categorized technical skills
│       ├── 07_Certifications.tex
│       ├── 08_Publications.tex
│       ├── 09_Achievements.tex
│       └── 10_Reference.tex
├── build/                      # Build output artifacts (ignored by git except .gitkeep)
└── .github/workflows/
    └── build.yml               # Automated CI/CD pipeline triggered on git tags (v*)
```

---

## 2. Common Commands

All build workflows run through Docker via `make`:

| Command | Action |
| :--- | :--- |
| `make image` | Builds the `latex-resume-kit:latest` Docker image. |
| `make build` | Compiles `src/main.tex` into `build/main.pdf` using containerized `latexmk`. |
| `make watch` | Starts continuous build watcher (`latexmk -pvc`) for live preview while editing. |
| `make clean` | Cleans all generated artifacts inside `build/`. |

---

## 3. LaTeX Conventions & Styling Rules

### Document Class (`src/resume.cls`)
- Base class: `article` with `10pt, a4paper`.
- Font: Charter with T1 encoding and ATS glyphtounicode enabled.
- Margins: 1cm on all sides (configured in `geometry` package in `resume.cls`).
- Caution: Avoid modifying `resume.cls` unless explicitly asked to adjust global spacing, margins, or document class styling.

### Custom Environments
When adding or editing entries, use the custom environments defined in `resume.cls`:

- **`twocolentry{<right-col-content>}`**: Used for entry headers with date or link aligned to the right.
  ```latex
  \begin{twocolentry}{
      May 2025 – Present
  }
  \textbf{Role Title, Company Name}
  \end{twocolentry}
  ```
- **`onecolentry`**: Full-width container for content blocks:
  ```latex
  \begin{onecolentry}
      ...
  \end{onecolentry}
  ```
- **`highlights`**: Tight bulleted list for achievements and responsibilities:
  ```latex
  \begin{onecolentry}
      \begin{highlights}
          \item Action verb + task + quantified result/impact.
      \end{highlights}
  \end{onecolentry}
  ```
- **`header`**: Centered top block for name and contact info with `\hrefWithoutArrow{url}{label}`.

### Escaping Special Characters
Always escape LaTeX special characters in resume content:
- `&` $\rightarrow$ `\&`
- `%` $\rightarrow$ `\%`
- `_` $\rightarrow$ `\_`
- `$` $\rightarrow$ `\$`
- `#` $\rightarrow$ `\#`

---

## 4. Editing Guidelines for Agents

1. **Section Selection & Ordering (`src/main.tex`)**:
   - Sections are included using `\input{sections/...}`.
   - To reorder, move the `\input` lines up or down.
   - To disable/enable a section, comment or uncomment the `\input` line (do not delete the file).
   - Keep document metadata updated (`\ResumeTitle`, `\ResumeAuthor`, `\ResumeKeywords`).

2. **Tailoring & Bullet Banking (`src/sections/04_Experience.tex`)**:
   - `04_Experience.tex` contains extensive commented-out bullet points covering various domains (e.g. Speech AI, Text-to-SQL, Multi-Agent systems, Clinical trials).
   - When tailoring the resume for a specific job description, prefer selecting and swapping relevant bullets from the commented bank over inventing unverified experience.
   - Maintain the existing format and preserve the commented-out inventory for future revisions.

3. **Page Length Considerations**:
   - Typically, standard resumes aim for 1 or 2 full pages without trailing orphaned lines or single-line spillover onto an extra page.
   - Adjust spacing using `\vspace{-0.1cm}` or tuning section items if content needs to fit cleanly onto an exact page count.

---

## 5. Git & Release Workflow

GitHub Actions (`.github/workflows/build.yml`) builds and publishes releases only when a tagged commit is pushed.

- **Tag format**: `vYYYY.MM.Iteration_Description`
  - Examples: `v2025.11.1_one_page`, `v2026.02.1_backend_role`
- **Commands**:
  ```bash
  git add .
  git commit -m "Update resume for <target role>"
  git tag -a v2026.10.1_role -m "Resume variant"
  git push --follow-tags
  ```
- The workflow compiles the PDF and uploads it as a release asset named `<github_username>_<tag_name>.pdf`.
