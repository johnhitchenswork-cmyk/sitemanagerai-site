# Project rules

## 🚫 BANNED DESIGN PATTERNS (John, locked 2026-12-08) — never reintroduce
1. **Two-tone accent headlines** — no coloured/styled spans or em colour rules inside h1-h6 (ranked-list ordinals stay but colour:inherit).
2. **Numbered "01 / 02 / 03" template sections** — no large faded numbers next to bold title + grey description.
3. **Thin high-contrast display serifs** — no Cormorant (any variant), EB Garamond, Playfair Display, DM Serif Display, Instrument Serif, Bodoni or look-alikes; no imports/@font-face/files loading them.
4. **Eyebrow labels with a leading line** — no "—— LABEL" constructs (inline lines, ::before lines, rule elements).
5. **Pill badges / tag chips** — no rounded pills/chips with tinted background + small uppercase text (buttons exempt). Use the parent brand's replacement motif (clip-path tabs/tokens, square tokens with accent edges).

(Public SEO microsite — static marketing HTML only; never commit secrets, .env, keys, or backend code.)
