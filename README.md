# Beat Saber HSV Previewer

A static, client-side HitScoreVisualizer JSON editor and previewer designed for GitHub Pages.

## Run locally

Open `index.html` in a modern browser. No build step or server is required.

## Publish with GitHub Pages

1. Create a GitHub repository (for example `beat-saber-hsv-previewer`).
2. Upload `index.html` and this README to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site.

## Features

- Split-screen stage preview and JSON editor.
- Load `.json`, `.hsv`, and `.hsvconfig` files.
- Format and download valid JSON.
- Notes, Chains, Bad Cuts and Miss preview tabs.
- Preswing, accuracy and afterswing sliders.
- Custom local background image upload.
- Conditional colour rule editor with overall, accuracy, preswing and afterswing ranges.

## Important compatibility note

The conditional-colour rule editor is currently a previewer-side extension. The official HitScoreVisualizer source/config schema supplied with this project does not define `conditionalColors`; the official mod ignores unknown config properties. To make conditional colours work in Beat Saber, the mod itself must be modified to parse and apply these rules. The website does not claim that those rules are already supported in-game.

The simulator implements the source's threshold selection, score components, supported format tokens, basic TextMeshPro tags, chain-head judgement list, bad-cut display selection and miss display selection. It is a browser approximation, not Unity/TextMeshPro itself; some layout, animation, randomization and in-game positioning behaviour will differ.
