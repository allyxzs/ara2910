# Contributing to ARA 2910 · Host · Cleaning

Thanks for helping this local-first, trilingual (EN/PT/ES) home agent stay useful for hosts.

## Principles
- **Local-first**: no accounts, no tracking, no network calls for core features; user data stays in the browser/device.
- **Trilingual parity (i18n)**: every user-facing string, README section, guide paragraph and scenario must exist in English, Portuguese (pt-BR) and Spanish with the same meaning. When you add EN text, add PT and ES in the same change.
- **Cleaning safety**: never recommend mixing bleach with ammonia/acids; include ventilation, gloves and label/dilution guidance where chemicals appear.
- **Small, specific commits**: one clear change per commit with a descriptive message.

## Develop & test
1. Open `index.html` directly in a browser — no build step.
2. Run the test suite before and after your change:

   ```sh
   node tests/run.mjs
   ```

3. Check the page in EN, PT and ES; confirm layout, headings and buttons in all three.
4. Update `docs/guide.md` and `examples/scenarios.md` when behavior or hosting advice changes, keeping trilingual parity.
5. Add a `CHANGELOG.md` entry for user-visible changes.

## Pull requests
Describe what changed, why, which languages were updated, and the output of `node tests/run.mjs`. Screenshots are welcome for UI changes. By contributing you agree your work is licensed under the repository LICENSE.

## PT-BR resumo
Contribua mantendo o princípio local-first, paridade trilíngue EN/PT/ES em todo texto visível, segurança na limpeza e testes com `node tests/run.mjs` antes de enviar.

## ES resumen
Contribuye manteniendo el principio local-first, paridad trilingüe EN/PT/ES en todo texto visible, seguridad en la limpieza y pruebas con `node tests/run.mjs` antes de enviar.
