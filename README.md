# Cartridge Arcade

A browser arcade styled like an early-80s home computer, with five games inspired by how classics played on the Atari 800XL. All characters, artwork, music and sound effects are original.

| Game | Inspired by |
| --- | --- |
| Jungle Dash | Pitfall! |
| Deep Digger | Dig Dug |
| Star Swarm | Galaga |
| Bug Garden | Centipede |
| Duck Crossing | Frogger |

## Playing

- **Joystick / Fire:** on-screen controls, or arrow keys / WASD to move and Space or Z to fire.
- **Start:** play from the menu, pause or resume during a game (P on the keyboard).
- **Select:** next game in the menu, or back to the menu during play (Esc).
- **Option:** sound on or off (M).
- **Reset:** restart the current game.

High scores are saved in the browser.

## Project layout

Everything lives in a single self-contained `index.html` (HTML, CSS and JavaScript, with sound made in code through the Web Audio API). The only outside resource is the pixel font from Google Fonts.

## Deploying

The site is static. `netlify.toml` tells Netlify to publish the repository root with no build step, so every push to `main` deploys automatically.

To try it locally, open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.
