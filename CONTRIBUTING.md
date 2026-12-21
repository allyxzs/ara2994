# Contributing to ARA 2994 · Home Guardian

Thank you for helping home parties stay warm, welcoming and safe.

## Ground rules
- **Local-first:** no accounts, no tracking, no network calls for user data. Safety notes, allergy details and emergency contacts stay in the browser unless the user exports them.
- **i18n parity:** every user-facing string exists in English, Português (pt-BR) and Español. Add safety guidance in all three languages in the same change.
- **Responsible advice:** prefer prevention and clear escalation ("call emergency services first") over improvised medical instructions. Never present this agent as a substitute for professional or emergency help.
- **Real, specific content:** concrete checks, times and quantities beat vague warnings.
- **Accessibility:** keyboard navigation, visible focus, sufficient contrast, labels for every control, and text that works at 200% zoom.
- **Privacy and consent:** never commit real addresses, door codes, health details or photos of guests or children. Use fictional examples and ask consent before sharing images.

## Before you open a pull request
1. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

2. Open `index.html` locally and try the changed flow in EN, PT and ES.
3. Check `docs/guide.md` and `examples/scenarios.md` still match the behaviour.
4. Keep commits small and descriptive; one topic per commit.

## Good first contributions
- A safety sweep for gardens, pools or small apartments, in all three languages.
- Allergy labelling templates for buffet tables.
- A calm-corner checklist for children and sensory-sensitive guests.
- Translation fixes that keep safety terminology consistent across README, guide and scenarios.

## Reporting problems
Describe the browser, the language selected, the steps to reproduce, and what you expected. Do not include private guest or health information in issues.
