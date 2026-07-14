# Repository Guidelines

## Project Structure & Material Organization

This repository is a study-material collection rather than a software project. Keep subject areas in clearly named top-level directories. The current Git material lives in `Git/`, with `OSDC_Git-tips-and-tricks_2023.04.11.pdf` as a reference document.

Place related notes beside their source material when practical, for example `Git/notes.md`. Use descriptive, stable filenames: `topic-summary.md`, `exercise-01.md`, or `lecture-2026-07-14.md`. Avoid vague names such as `new.md` or `final-final.pdf`.

## Working With Documents

Preserve original reference files. Do not edit, recompress, rename, or replace PDFs unless the change is explicitly requested. Put derived content—summaries, extracted text, answers, or annotations—in new Markdown files and cite the source filename near the top.

For a new subject, create a focused directory rather than mixing unrelated materials at the repository root:

```text
Database/
  lecture-01-notes.md
  exercises.md
```

## Build, Test, and Development Commands

There are currently no build scripts, application code, or automated tests. Do not claim that commands such as `npm test`, `make`, or `pytest` apply here. If tooling is introduced, document the exact setup and verification command in this file and keep generated outputs out of version control unless they are intentional course deliverables.

## Writing Style & Naming

Write notes in concise Markdown with meaningful headings. Prefer one idea per paragraph, fenced code blocks for commands, and explicit paths such as `Git/notes.md`. Preserve command spelling and output exactly when recording terminal examples. Use UTF-8 text; Chinese and English are both acceptable when terminology remains consistent within a document.

## Commit & Pull Request Guidelines

No Git history is available in the current workspace, so there is no established commit convention to follow. If this directory is initialized as a repository, use focused imperative commits such as `docs: add Git study notes` or `docs: correct command example`. Keep each change limited to one topic. Pull requests should summarize the added or revised materials, identify source documents, and include screenshots only when visual layout changes matter.
