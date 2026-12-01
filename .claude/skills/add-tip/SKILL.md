---
name: add-tip
description: Add the day's tip to the Advent calendar. Use when Manu gives a new tip ("añade este consejo").
---

# Add a tip

Each tip is one day of December, in order. The last card is the next day, closed.

1. With the Edit tool, not sed/perl (they double-encode accents), in `index.html`:
   - Turn the closed card into the day's tip, keeping its date:
     `<li id="tip-N"><a href="#tip-N"><p><time datetime="2026-12-N">N de diciembre</time>Text.</p></a></li>`
   - Add after it the closed card for the next day:
     `<li class="soon"><p><time datetime="2026-12-M">M de diciembre</time>Vuelve mañana</p></li>`
2. Manu gives the idea, not the final text. Polish it into a tip: short, in Spanish, teasing and slightly sharp, but above all kind. Keep the idea and Manu's funny words ("pipí").
   Never add, move or swap a detail (place, person, moment) Manu didn't give. If one is open (which door?), ask before writing.
3. Pull, commit to `main` (`feat: add tip N`), push.
4. Check that https://christmas-tips.vercel.app shows it.
