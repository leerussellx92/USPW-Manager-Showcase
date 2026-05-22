# Architecture Summary

USPW Manager is organized around a review-first saved-show workflow.

## Core App Shape

The private working app uses a Streamlit shell with these conceptual pages:

- Dashboard
- Show Intake
- Analysis Wizard
- Edit Show Wizard
- Past Shows
- Calendar
- Source Map
- Reports

The app deliberately separates intake, correction, analysis, and archive review. That keeps each step understandable and reduces the chance of silently writing bad data.

## Main Workflow

1. The user provides a show-results source.
2. The app parses that source into structured show data.
3. The user reviews warnings and parsed rows.
4. The user explicitly saves the reviewed show.
5. The saved show appears in Past Shows.
6. Analysis runs against saved shows, not loose scratch text.
7. Any analysis output is linked back to the saved show record.

## Design Principles

- Prefer deterministic parsing over fuzzy correction.
- Prefer explicit save actions over automatic writes.
- Keep source files read-only unless the user asks otherwise.
- Keep generated outputs separate from source data.
- Hide debug details behind review surfaces instead of making them the default UI.
- Preserve historical context without letting old workflows define the current app.

## Legacy Layer

The private project contains older scripts from previous iterations. Those are useful for compatibility and reference, but the current app path is intentionally documented separately so future work lands in the right place.

## Data Safety

The private repo treats workbooks, generated memory, result archives, OCR caches, and show-history files as private project data. Those files are excluded from this public showcase.

