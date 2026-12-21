# Contributing to ARA 3071 — Storyteller · Villains

Thanks for helping the Storyteller tell better tales. This is a local-first, trilingual (EN/PT/ES) dreams & fantasy agent in a single `index.html`; contributions should keep it that way.

## Ground rules
- **Local-first, always.** No accounts, no servers, no analytics, no external requests at runtime.
- **One file agent.** The agent stays in `index.html`; docs in `docs/`, examples in `examples/`, tests in `tests/`.
- **Villains with a voice.** New story material should give villains narration, a debt to collect, or a mercy they hide — never cruelty for its own sake.

## Before you open a pull request
1. Run the test suite:

   ```bash
   node tests/run.mjs
   ```

   All checks must pass; the suite verifies the agent page, the three READMEs, the banner, and the license.
2. Open `index.html` locally and try your change in all three languages.
3. Keep commits small and descriptive, one logical change per commit.

## i18n parity (EN / PT-BR / ES)
Every user-facing string exists in English, Portuguese (PT-BR), and Spanish.
- Add or change strings in all three languages in the same commit.
- Keep `README.md`, `README.pt-BR.md`, and `README.es.md` in sync: same sections, same order, same meaning.
- Mirror guide changes across the EN, PT, and ES sections of `docs/guide.md`.
- Prefer natural storytelling phrasing over literal translation, keeping voices and lengths equivalent.

## What makes a good contribution
- New premises, narrative voices, or villain archetypes with trilingual labels.
- Accessibility fixes: keyboard navigation, contrast, reduced motion.
- New scenarios in `examples/scenarios.md` with PT/ES summaries.
- Bug fixes with a premise that reproduces the problem.

## What to avoid
- Dependencies, build steps, or frameworks.
- Tracking or storing anything beyond local browser storage.
- Machine-translated strings without a human pass.

## Reporting issues
Include your browser, the selected language, the exact premise, and what you expected versus what the Storyteller produced. Your stories never leave your device unless you paste them into the issue yourself.
