MSX-Egypt — Egyptian Media Hub for Media Station X
=================================================

Files in this package:
- egyptian_media_hub.json    -> the JSON file to host (used by Media Station X)
- icons/                     -> folder with SVG icons used by the JSON
- README.md                  -> this file

Quick upload instructions (GitHub Pages):
1. Create a new public repository on GitHub named: msx-egypt
2. Upload all files and folders from this ZIP (egyptian_media_hub.json and the 'icons' folder).
   Make sure the file paths are preserved (icons/*.svg).
3. In the repository settings, enable GitHub Pages from the main branch (or gh-pages).
4. After publishing, your files will be available at:
   https://<your-github-username>.github.io/msx-egypt/egyptian_media_hub.json
   (Example: https://zico.github.io/msx-egypt/egyptian_media_hub.json)

Media Station X — Start Parameter:
- Use this URL in Media Station X -> Settings -> Start Parameter:
  https://msx.benzac.de/start?url=https://<your-github-username>.github.io/msx-egypt/egyptian_media_hub.json

Notes:
- The JSON uses relative icon paths (icons/*.svg). Keep the 'icons' folder next to the JSON file on GitHub.
- If you prefer PNG icons, convert the SVGs and update the JSON icon fields.
- If some channels require direct stream URLs or special handlers, replace the 'url' value with the direct stream/player link.