# amey-vikramsingh.github.io

Personal portfolio of Amey Vikram Singh — backend & applied AI engineer.

Live: https://amey-vikramsingh.github.io

## What updates by itself
- **GitHub activity**: the "Latest on GitHub" panel loads my most recently pushed repos and recent commits from the GitHub API each time the page opens. Nothing to do.

## What I update by hand
- **LinkedIn posts**: edit `data/linkedin.json`. On LinkedIn click `…` → *Copy link to post*, then add an entry to `posts`:
  ```json
  { "title": "Shipped Cortex v1", "summary": "One line about the post.", "date": "2026-12-01", "url": "https://www.linkedin.com/posts/..." }
  ```
  Commit it (you can edit right on github.com) and the site updates in about a minute.

## Contact form
Messages go through [Web3Forms](https://web3forms.com) to my Gmail. The access key is `WEB3FORMS_KEY` near the top of the script in `index.html`. If it is empty, the form falls back to opening the visitor's mail app.

## Files
- `index.html` — the whole site (HTML, CSS, JS in one file)
- `data/linkedin.json` — LinkedIn posts shown on the site
- `og-image.png` — preview image for LinkedIn / WhatsApp link cards
- `.nojekyll` — serve files as-is on GitHub Pages
