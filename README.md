# Brick Builder

A 3D brick-building game with step-by-step instructions, a badge for every 5 finished builds, and an admin page.

## Run it
Put `index.html` in the root of your repository. In GitHub, open Settings > Pages, choose "Deploy from a branch", then pick `main` and `/ (root)`.
It needs an internet connection to load three.js and the font.

## Notes
- Progress is saved in each player's own browser.
- The admin lock is checked in the browser, so it is not real security. To change the code, replace `ADMIN_HASH` with the SHA-256 hash of your new one.
- To add a build, add a line to `B` in `index.html`: colour, width, depth, x, layer, z for each brick.
