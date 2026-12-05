# Orange Studio

This folder contains the Orange Studio website split into separate files for GitHub.

## Files
- `index.html` — main webpage
- `style.css` — page styling
- `script.js` — Orange Studio functionality

## Publish with GitHub Pages
1. Create a new repository on GitHub.
2. Upload **all files inside this folder** (not just the ZIP file).
3. Make sure `index.html`, `style.css`, and `script.js` are in the repository's top level.
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and `/ (root)`, then save.
7. Wait for GitHub Pages to publish, then open the website link shown in Settings → Pages.

## Notes
- Keep the three main files together in the same folder.
- The page loads JSZip, Pyodide, Firebase, and Google Fonts from their existing online CDNs.
- Do not publish a private AI API key in the code or website. Enter personal API keys only in the app's local settings.
- Firebase team coding still needs a valid Firebase web app configuration and correctly configured database/security rules.
