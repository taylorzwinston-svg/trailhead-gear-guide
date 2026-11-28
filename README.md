# Trailhead Gear Guide

Static affiliate content site (plain HTML + one CSS file, no build step, no JavaScript) for camping and hiking gear, designed for GitHub Pages.

## Contents

- `index.html` - home page with links to all guides
- `guides/` - eight buying guides (camping checklist, tents, sleeping bags and pads, camp stoves, headlamps and lanterns, hammock camping, coolers, daypacks)
- `about.html`, `disclosure.html`, `privacy.html`, `contact.html`, `404.html`
- `assets/style.css` - shared stylesheet
- `robots.txt`, `sitemap.xml`

All internal links are relative, so the site works from a GitHub Pages project subpath.

## Before publishing

1. **Replace `taylorzw-20`** in every Amazon link with your real Amazon Associates tracking ID, e.g.:
   `grep -rl 'taylorzw-20' . | xargs sed -i 's/taylorzw-20/your-real-tag-20/g'`
2. Replace `USERNAME` in `robots.txt` and `sitemap.xml` with your GitHub username (and adjust the repo name if it is not `trailhead-gear-guide`).
3. Contact address in `contact.html` is set to the site owner's email; change it there if needed.
