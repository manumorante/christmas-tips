---
name: add-tip
description: Add the day's tip to the Advent calendar. Use when Manu gives a new tip ("añade este consejo").
---

# Add a tip

Tips live in `tips.json`, one object per December day: `{ "day": N, "text": "…" }`.
The page renders them, and the next day's closed card, by itself.

1. With the Edit tool, not sed/perl (they double-encode accents), append the tip with the next day.
   If it came from `docs/ideas/tips.md`, remove it there.
2. Manu gives the idea, not the final text. Polish it into a tip: short, in Spanish, teasing and slightly sharp, but above all kind. Keep the idea and Manu's funny words ("pipí").
   Never add, move or swap a detail (place, person, moment) Manu didn't give. If one is open (which door?), ask before writing.
3. Pull, commit to `main` (`feat: add tip for December N`), push.
4. Check that https://christmas-tips.vercel.app shows it.
