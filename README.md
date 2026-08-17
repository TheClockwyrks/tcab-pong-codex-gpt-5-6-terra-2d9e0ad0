# Carom

Carom is an offline neon top-down paddle duel with spin-curved shots and bank-shot obstacles.

Install and run: `npm ci`, then `npm run dev`. Create the static production site with `npm run build` (output: `dist/`).

Controls: use Up/Down and W/S to navigate menus. In Solo, move the left paddle with W/S or Up/Down. In Versus, left is W/S and right is Up/Down. `P` or `Esc` pauses, `M` mutes, and backtick toggles the diagnostic overlay.

The deterministic browser automation API is exposed at `window.__carom`; see `specs/instrumentation.md` for its full contract.
