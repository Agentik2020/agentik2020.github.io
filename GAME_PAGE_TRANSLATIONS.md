# Agentik Studio — Game Detail Description Rules

Use the layout of `cozy-cafe/index.html` for game pages. Game content must be specific to each game.

- Keep an “About the game” heading and the same eight-paragraph structure: introduction, gameplay, unique mechanic, levels, boosters, rewards, player experience, and an accurate ads/purchases disclosure.
- Store each full translation in the `descriptions` object keyed by the same exact language code as the language dropdown. The 31 currently supported codes are: en, ru, ar, de, es, fil, fr, hi, id, it, ja, ko, ms, nl, pl, pt-BR, th, tr, uk, vi, zh-CN, zh-TW, sv, nb, da, fi, cs, ro, hu, el, he.
- Display the translation with `renderDescription(lang)`; keep `lead` on paragraph 1 and `disclosure` on paragraph 8. Set right-to-left text direction for `ar` and `he`. Fall back to English only if a translation is missing.
- Never leave `#full-description` empty in the source HTML. Pre-render all eight English paragraphs as visible HTML so that content remains if JavaScript fails. The language script replaces them when available.
- Preserve icon, screenshot, support, legal links and site styling during a description-only update.
- Verify 31 keys, eight nonempty paragraphs per language, Arabic/Hebrew direction and static HTML fallback after edits.

Reuse this specification for future Agentik Studio games.

## Arrows Ghost page (arrows-ghost-puzzle)

This page uses a different structure than the eight-paragraph rule above: it mirrors the Google Play listing.

- `texts[lang]` is an array of 25 strings: 0 short description, 1 lead, then heading/paragraph pairs (How to play, Ghost arrows, Endless puzzles), four booster lines, Combos and daily quests, Play at your own pace, 17 ads/purchases line, 18-24 the "guide" heading and six steps.
- The Russian texts must stay identical to the live Google Play listing. The H1 is localized only where the Play title is known (`titles`, currently `ru`).
- The static English HTML in `#full-description` is pre-rendered from the same data; keep it in sync when `texts.en` changes.
