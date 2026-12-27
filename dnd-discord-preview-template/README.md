# D&D Beyond Discord Preview Pages

A free GitHub Pages template for character-specific Discord link previews.

Each character gets a separate URL and their own Open Graph title, description, and image. When a person opens the link in a browser with JavaScript enabled, the page immediately redirects to that character's D&D Beyond sheet.

## 1. Create your GitHub repository

1. Sign in to GitHub and create a new **public** repository.
2. Give it a name, for example `dnd-character-previews`.
3. Upload the contents of this folder to the repository (not the ZIP file itself).
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Choose the `main` branch and `/ (root)`, then save.
7. Wait for GitHub Pages to publish. Your site will be at:
   `https://YOUR-USERNAME.github.io/dnd-character-previews/`

## 2. Add your first character

1. Open `characters/character-name/index.html`.
2. Replace every placeholder:
   - `CHARACTER NAME`
   - `WRITE YOUR CHARACTER'S SHORT DESCRIPTION HERE.`
   - `YOUR-USERNAME`
   - `YOUR-REPOSITORY`
   - `character-name`
   - `PASTE-CHARACTER-ID-HERE`
3. Put your portrait image in the same folder and name it `portrait.jpg` (or change the image URL in the metadata to match your filename).
4. Commit/save the changes.

Your character URL will be:
`https://YOUR-USERNAME.github.io/dnd-character-previews/characters/character-name/`

## 3. Add more characters

Duplicate the `characters/character-name` folder, rename the copy to a URL-friendly character slug (for example `velvet-ash`), then edit its `index.html` and add that character's artwork.

Each character folder has independent metadata and a separate redirect destination.

## Artwork tips for Discord

- Use a publicly accessible image committed to this GitHub repository.
- A **1200 × 630 px** JPG or PNG is a good target for a large Discord preview.
- Use a direct image URL in `og:image`, not a GitHub file-page URL.
- Keep the image reasonably small (ideally under 8 MB).
- Discord caches previews. After changing an image or metadata, the old preview may remain for a while. A new URL path is often the easiest way to force a fresh preview.

## Important behavior

- The Open Graph tags are in the HTML head so Discord can read them without running JavaScript.
- The redirect uses `window.location.replace()` after the metadata. It is immediate for ordinary browsers with JavaScript enabled.
- A crawler that does not run JavaScript should still be able to read the preview metadata.
- If someone has JavaScript disabled, the page displays a manual link instead of auto-redirecting.

## Example folder layout

```text
dnd-character-previews/
├── index.html
├── README.md
└── characters/
    ├── character-name/
    │   ├── index.html
    │   └── portrait.jpg
    └── another-character/
        ├── index.html
        └── portrait.png
```
