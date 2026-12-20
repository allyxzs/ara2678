# Contributing to ARA 2678 — Seasons Chronicler · Solstices

Thank you for helping this local-first, trilingual (EN/PT/ES) earth & climate agent grow. Contributions should keep the chronicle honest: dated, place-aware, repeatable observation of how the year turns around the solstices.

## Principles
- **Local-first:** the page must work offline from `index.html` with no build step, no trackers, no accounts and no network calls. Chronicle data belongs to the observer; never add code that uploads entries, photos or locations.
- **i18n parity:** every user-facing string and every document section exists in English, Portuguese (Brasil) and Spanish with the same meaning. When you change one language, change all three in the same commit; keep `README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md` and `examples/scenarios.md` in sync.
- **Role-specific content:** examples must be real Seasons Chronicler work — solstice/equinox anchors, phenology rounds, first/last frost, migration markers, festival calendars — not generic seasonal text. State hemisphere and latitude whenever a date is given.
- **Accuracy and honesty:** never back-fill unobserved dates, never present a single early spring as a climate trend, and always distinguish weather from climate signal. Definitions (for example what counts as "first frost") must be explicit and stable.

## Before you commit
1. Run the test suite: `node tests/run.mjs` — it must pass with no failures.
2. Open `index.html` locally and check all three languages, keyboard navigation and a narrow mobile viewport.
3. If you touched documentation, re-read the EN, PT and ES versions side by side for parity.
4. Keep commits small and descriptive, one logical change per commit.

## Adding a scenario or guide section
- Anchor it to a named place, latitude and hemisphere, with real dates or clearly labelled typical dates.
- Include the method: route, definitions, observer effort and how years will be compared (medians and ranges over at least five years).
- Provide the English text plus Portuguese and Spanish summaries for scenarios, and full trilingual text for guide sections.

## Reporting problems
Open an issue with the place, date, language and what you observed versus what the page or guide said. For phenology corrections, cite your observation method and definition so the chronicle stays comparable.
