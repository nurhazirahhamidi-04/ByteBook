# ByteBook — Interactive Book Discovery Website

A responsive, English-language book discovery website built with HTML, CSS, and vanilla JavaScript.

## Features
- Polished responsive dark design with custom book-stack hero artwork
- Book cover images from Open Library Covers (internet required)
- Search titles, authors, categories, descriptions, and tags
- Category chips, sort by featured/title/rating, grid/list view
- Book details modal with summary, topics, year, and rating
- Save/remove favorites with localStorage and personal shelf
- Surprise-me book picker, live counters, show-more and reset filters
- Light/dark theme saved on this device
- Ctrl+K focuses search; Escape closes details

## Run
1. Extract the ZIP.
2. Open the `ByteBook_Interactive` folder in VS Code.
3. Open `index.html`.
4. If Live Server is installed, click **Go Live**. Or open `index.html` directly in your browser.

## Publish on GitHub Pages
Upload the contents of this folder to the root of your repository. In **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/ (root)`, then save. Wait for the published link to appear.

Book cover images are loaded from Open Library and need an internet connection. The collection and descriptions are included in `app.js`. Saved favorites and theme preference stay in this browser's local storage.
