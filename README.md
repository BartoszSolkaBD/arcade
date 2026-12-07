# Arcade

A small collection of browser games, served as static files on GitHub Pages.
The landing page (`index.html`) shows one tab per game and plays the selected
game in a full-height frame. Each tab has its own link (`#<game-id>`), and each
game can also be opened full screen on its own page.

Games made with AI tools.

## Layout

```
index.html        landing page (tab bar + game frame); reads games.json
games.json        list of games shown as tabs, in order
games/<id>/       one static build per game (its own index.html + assets)
.nojekyll         serve files as-is (no Jekyll processing)
```

## Add a game

1. Build the game as a static site that works from a sub-folder: relative asset
   paths (for Vite, `base: './'`), no source maps, no dev/review-only features.
2. Copy the build output to `games/<id>/` (it must contain `index.html`).
3. Add one line to `games.json`:

   ```json
   { "id": "<id>", "title": "Game Title", "path": "games/<id>/", "description": "One-line description." }
   ```

4. Check it locally: `python3 -m http.server 8000`, then open
   `http://localhost:8000/#<id>`.
5. Commit and push to `main`. GitHub Pages republishes in a minute or two.

The first entry in `games.json` is the default tab.
