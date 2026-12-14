# Trailhead Gear Guide

Static affiliate content site (plain HTML + one CSS file, no build step, no JavaScript) for camping and hiking gear, designed for GitHub Pages.

## Contents

- `index.html` - home page with links to all guides
- `guides/` - eight buying guides (camping checklist, tents, sleeping bags and pads, camp stoves, headlamps and lanterns, hammock camping, coolers, daypacks)
- `about.html`, `disclosure.html`, `privacy.html`, `contact.html`, `404.html`
- `assets/style.css` - shared stylesheet
- `robots.txt`, `sitemap.xml`

All internal links are relative, so the site works from a GitHub Pages project subpath.

## Current setup

- Live at https://trailheadgearguide.com (custom domain via the `CNAME` file; HTTPS enforced in GitHub Pages settings).
- Amazon Associates tracking ID for this site: `taylorzwcamp-20`. To change it later:
  `grep -rl 'taylorzwcamp-20' . | xargs sed -i 's/taylorzwcamp-20/new-tag-20/g'`
- Every page has a `<link rel="canonical">` to https://trailheadgearguide.com/... and the Cloudflare Web Analytics beacon for this domain.
- Keep these files/tags: `CNAME`, `googlea61a34234d56ee67.html` (Google Search Console), and the `p:domain_verify` meta tag in `index.html` (Pinterest).
- Contact address in `contact.html` is the site owner's email.
