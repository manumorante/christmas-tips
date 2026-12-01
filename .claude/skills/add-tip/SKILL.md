---
name: add-tip
description: Add a Christmas tip to the list. Use when Manu gives a new tip ("añade este consejo").
---

# Add a tip

1. With the Edit tool, not sed/perl (they double-encode accents), append to the `<ol class="tips">` list in `index.html`, with the next id:
   `<li id="tip-N"><a href="#tip-N"><p>Text.</p></a></li>`
2. Manu gives the idea, not the final text. Polish it into a tip: short, in Spanish, teasing and slightly sharp, but above all kind. Keep the idea and Manu's funny words ("pipí").
   Never add, move or swap a detail (place, person, moment) Manu didn't give. If one is open (which door?), ask before writing.
3. Pull, commit to `main` (`feat: add tip N`), push.
4. Check that https://christmas-tips.vercel.app shows it.
