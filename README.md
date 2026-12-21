# Crimson Eclipse — Interactive Webcomic Platform

**Current project identity:** Crimson Eclipse  
**Project lineage:** The Last Moon → The Last Moon — Editor Edition → Crimson Eclipse

Crimson Eclipse is a static, responsive interactive graphic-novel experience and the foundation for an illustrated-story publishing workflow. Readers experience chapter-based stories through a cinematic web interface; creators can edit and organize story content using the browser-based editor.

## Project lineage

This repository represents the current Crimson Eclipse identity. The earlier **The Last Moon** and **The Last Moon — Editor Edition** versions, including the associated `Lunara-` repository, belong to the same project lineage. They are historical foundations, not separate active products.

## Current architecture

- HTML, CSS, and vanilla JavaScript
- Inline SVG comic illustrations
- Static-site architecture suitable for GitHub Pages
- Browser LocalStorage for editor-managed chapter data
- JSON import/export for moving or backing up editor content

No build framework or shared publishing backend is required by the described static-site foundation.

## Reader experience

- Responsive mobile and desktop reading layout
- Scroll-based storytelling and reveal effects
- Original comic-style SVG illustrations
- Reading progress indicator
- User-activated ambient sound
- High-contrast and reduced-motion accessibility support
- Interactive chapter endings and chapter navigation

## Creator/editor experience

The optional `editor.html` interface supports chapter creation and editing, story text, illustration URLs, source/reference links, and JSON import/export.

**Storage limitation:** editor changes are stored in the current browser's LocalStorage. They are not automatically uploaded or published for other readers. To publish changes to every visitor, the content must be incorporated into the repository or a separately designed publishing backend must be implemented. Importing a reference URL does not scrape or copy external content.

## Run locally

1. Open `index.html` in a modern browser, or serve the repository with any simple static file server.
2. Open `editor.html` to manage local story content.
3. Use JSON export to preserve editor changes before changing browsers or devices.

## Publish with GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Choose **Deploy from a branch**.
3. Select the repository's existing `Main` branch and `/(root)` folder.
4. Save and wait for GitHub Pages to publish the site.

The exact branch name is case-sensitive. This repository already exists; do not create a replacement repository as part of the publishing process.

## Project boundaries and next steps

Crimson Eclipse is currently a static webcomic/editor foundation. A shared multi-user publishing system, hosted content database, account system, collaborative editing, and automatic publishing pipeline should be treated as future work—not existing capabilities.

Preserve the static-site baseline and keep future platform work separately scoped, reviewed, and evidence-backed.
