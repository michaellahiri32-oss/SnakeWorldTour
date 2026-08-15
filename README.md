# Snake World Tour

Twelve cities, twelve rules. Snake, rebuilt around the world's great landmarks.

This repository serves two things over GitHub Pages:

- **The game** at the site root — an installable web app that works offline
- **The privacy policy** at `/privacy/` — the public URL required by Google Play

## Updating the game

Replace `index.html`, then bump the cache version in `sw.js`
(`snake-world-tour-v1` → `-v2`). Without the bump, phones keep serving the
cached copy.
