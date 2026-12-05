---
name: tips-add
description: Add the day's tip to the Advent calendar. Use when Manu gives a new tip ("añade este consejo").
---

# Add a tip

Tips live in `tips.json`, one object per December day: `{ "day": N, "text": "…" }`.
Each tip opens by itself at midnight (Spanish time) of its day, so tips can be added days ahead.

1. With the Edit tool, not sed/perl (they double-encode accents), append the tip with its day: the day Manu names, or the next free one.
   If it came from `docs/ideas/tips.md`, remove it there.
2. Manu gives the idea, not the final text. Polish it into a tip: short, in Spanish, teasing and slightly sharp, but above all kind. Keep the idea and Manu's funny words ("pipí").
   It is carved in wood, so keep it simple: as few words as it takes and no punctuation. A `\n` starts the joke on a new line.
   Keep every detail Manu gives (place, person, moment) as he gave it; when one is open (which door?), ask.
3. Pull, commit to `main` (`feat: add tip for December N`), push.
4. Check that https://christmas-tips.vercel.app/tips.json has it.
