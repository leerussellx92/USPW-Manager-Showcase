# USPW Manager Showcase

USPW Manager is a personal local workflow app for turning a long-running Total Extreme Wrestling save into a more organized booking notebook. This public repository is a sanitized showcase version: it describes the product thinking, architecture, and workflow without exposing private save data, generated memory, workbooks, OCR caches, or personal notes.

## What It Does

USPW Manager helps organize a results-analysis workflow around a recurring wrestling save:

- Ingest show results from text, spreadsheets, or PDF/OCR sources.
- Parse and review the show before saving it.
- Preserve show history in a browsable Past Shows archive.
- Run analysis against saved shows rather than loose scratch output.
- Keep booking continuity, roster context, and historical memory easier to inspect.

The private working app is built around a Streamlit interface with pages for Show Intake, Analysis Wizard, Edit Show Wizard, Past Shows, Calendar, Source Map, and Reports.

## Why I Built It

The project started as a practical tool for reducing friction in a creative simulation workflow. The problem was not just generating ideas. It was keeping continuity straight across weeks of shows, remembering what already happened, and turning raw game output into something easier to review and act on.

The design goal is a local assistant that feels more like a booking notebook than a debug console.

## Current Focus

The current app direction is:

1. Review source data before saving.
2. Save shows into a durable archive.
3. Analyze only saved shows.
4. Keep legacy scripts separate from the current UI path.
5. Treat private workbooks and memory files as read-only/source-of-truth data.

## Repository Contents

This showcase repo intentionally includes only safe public material:

- `README.md` - high-level project overview
- `docs/ARCHITECTURE.md` - sanitized architecture summary
- `docs/SAMPLE_WORKFLOW.md` - example user workflow with fictionalized data
- `docs/PUBLIC_SHARING_NOTES.md` - what was excluded and why

## What Is Not Included

This repo does not include:

- private save files
- source workbooks
- generated history or memory
- OCR/PDF cache outputs
- copyrighted rule extracts
- personal booking notes
- the full private development history

## Status

This is a portfolio/showcase repository, not the full private working repository.

