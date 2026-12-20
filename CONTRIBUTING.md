# Contributing to ARA 2758 — Elephant Fauna Guide

Thank you for helping improve this local-first, trilingual (EN/PT/ES) elephant fauna guide.

## Principles
- **Local-first:** works offline from `index.html`; no account, tracking or required network calls. Herd locations stay on the device by default.
- **i18n parity:** every English string needs Portuguese (pt-BR) and Spanish (es) equivalents in the same change, across READMEs, guide and scenarios.
- **Guest and elephant safety:** briefings and routes must keep generous distance and never encourage approaching, feeding or calling elephants.

## Running tests
```sh
node tests/run.mjs
```
All checks must pass before a pull request. Add a check for new strings, files or workflows.

## Making changes
1. Branch from `main`, keep commits small and specific.
2. Update `docs/guide.md` and `examples/scenarios.md` in all three languages when behaviour changes.
3. Describe changes, testing and translation choices in the pull request.

## Content guidelines
Use specific guiding detail — briefings, wind, crossing order, musth signs, interpretation of feeding and cooling — and delayed, generalized sightings only.
