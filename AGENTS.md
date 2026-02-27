# AGENTS.md

## Cursor Cloud specific instructions

This is a static HTML website (AllEvents Photobooth & Party Rentals) with no build tools, no package manager, no linting, and no test framework.

### Running the dev server

Serve the site with any static file server from the repository root:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/index.html` in Chrome.

### Key notes

- There are 4 HTML pages: `index.html`, `services.html`, `pricing.html`, `contact.html`.
- Bootstrap 5.3.3 CSS/JS is loaded from the jsDelivr CDN; internet access is required for full styling.
- The contact page embeds a Google Form via iframe (works without it, but form won't render).
- There is no build step, no linting, and no automated tests. Manual browser testing is the only verification method.
