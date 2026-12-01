# StarTime Website

**Your longest sharp exposure.**

<img src="assets/icon.png" alt="StarTime app icon" width="128" height="128">

StarTime is a free, offline iPhone app for untracked star photography. It works out the longest shutter setting before stars visibly trail, for your camera, lens and part of the sky, using the full NPF rule by Frédéric Michaud for the Société Astronomique du Havre.

This repository holds the StarTime landing page, privacy policy and support page. The app itself lives in [StarTime-iOS](https://github.com/halans/StarTime-iOS).

## About this site

The site is three static pages that share one stylesheet. It has no build step, no JavaScript and makes no requests to other sites. It's dark only, like the app, and the Night red switch in the header is a CSS-only checkbox.

- **Preview:** open `index.html` in a browser.
- **Publish:** GitHub Pages serves the repository root from `main`.

| Path | Contents |
| --- | --- |
| `index.html` | The landing page. |
| `privacy.html` | The privacy policy. |
| `support.html` | Frequently asked questions and how to get in touch. |
| `assets/site.css` | Styles shared by every page. |
| `assets/screens/` | Simulator captures from the app repo's `marketing/AppStore/screenshots/`, resized to JPEG. |
| `assets/icon.png` | App icon, 512 px. |
| `assets/og-image.png` | Link preview (Open Graph and X card), 1200 × 630 px. |
| `assets/apple-touch-icon.png` | Home Screen icon for the site, 180 px. |
| `assets/favicon.ico` | Browser tab icon, 16, 32 and 48 px. |
| `assets/favicon-192.png` | Browser tab icon for high-resolution displays, 192 px. |
| `assets/favicon.png` | The icon in the navigation bar, 64 px. |
| `assets/app-store-badge.svg` | Apple's "Download on the App Store" badge, for when the app is live. |
| `robots.txt`, `sitemap.xml` | Tell search engines what to index. Update `lastmod` in the sitemap when a page changes. |

The icons and link preview are made by `scripts/make_site_assets.py` in the app repo: `python3 scripts/make_site_assets.py ../StarTime-site`.

## When the app is live

1. Add `<meta name="apple-itunes-app" content="app-id=…">` to every page for the Smart App Banner.
2. Replace the "Coming soon" badge in `index.html` with the App Store badge linking to the app.
3. Add `downloadUrl` and `installUrl` to the JSON-LD in `index.html`.

NPF rule by Frédéric Michaud for the Société Astronomique du Havre (SAH); non-commercial use. iPhone and iPhone Duo are trademarks of Apple Inc.
