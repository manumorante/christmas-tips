# Christmas Tips

An Advent calendar: one Christmas tip per day of December. Tips live in `tips.json`; `index.html` renders them. No build step. Only dependency: Lenis (CDN) for smooth scroll.

Serve the folder locally (for example `python3 -m http.server`) and open it: `tips.json` does not load from `file://`. Every push to `main` deploys to https://christmas-tips.vercel.app.
