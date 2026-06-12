# Quizletto

A self-contained quiz + concept-mindmap toolkit for revising (and screening) AI Product Engineer knowledge. No build step, no dependencies — two static HTML files.

## Pages

- **[index.html](index.html)** — Senior AI Product Engineer assessment
  - 40 multi-select MCQs across 4 sections: LLM Technology & Concepts, Product Development, LLM in Engineering Practice, AI-Native Product Design
  - 1 open-ended system-design question with a 6-dimension grading rubric (30 pts, manual grading)
  - Per-question "Check answer" with exact-match scoring, explanations, and curated reading links
  - Practice rounds: missed questions return with reworded stems and shuffled options until cleared
- **[mindmap.html](mindmap.html)** — Obsidian-style interactive concept graph
  - 18 LLM concepts across Architecture, Training, Serving, and Usage branches
  - Click a node → side panel with explanation, wiki-style `[[concept]]` cross-links, and reading link
  - Keyword search with highlight + jump

## Run locally

```powershell
python -m http.server 8765
```

Then open http://localhost:8765 (quiz) and http://localhost:8765/mindmap.html (mindmap). Opening the files directly in a browser also works.

## Editing content

- Quiz questions live in the `SECTIONS` array in `index.html` (`q` = main stem, `vq` = practice variant, `answers` = correct option indexes). Reading links are in the parallel `LINKS` array.
- Mindmap concepts live in the `BRANCHES` array in `mindmap.html`; `[[id|text]]` markers inside `explain` render as clickable cross-references and auto-generate graph edges.
