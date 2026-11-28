# Brainrot Boulevard 3D

A browser-based 3D Roblox-inspired collectible tycoon built with HTML, CSS, JavaScript and Three.js.

## Run locally
Open `index.html` in a modern browser. It loads Three.js from jsDelivr, so an internet connection is needed.

## Publish as a GitHub website
1. Create a new GitHub repository.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. Open the URL shown in the Pages section.

## Controls
- WASD: move
- Mouse: look around (click the game to lock the pointer)
- E: buy a conveyor creature or steal one from the rival plot
- Shift: sprint

Progress is saved in the browser using localStorage. This is a single-player prototype; purchases and stealing are local game mechanics, not online multiplayer.
