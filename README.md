# PixSwoop — Chrome Extension Website

Official static website and policy pages for the **PixSwoop** Chrome extension, built with zero frameworks or build steps for direct hosting on GitHub Pages.

- **Live Site:** `https://[GITHUB_USERNAME].github.io/pixswoop/`
- **Chrome Web Store:** `[CHROME_WEB_STORE_URL]`
- **Support:** `[SUPPORT_EMAIL]`

## Overview

**PixSwoop** is a fast, privacy-first Chrome extension that extracts and copies text from images, scanned PDFs, local `file://` files, and browser windows straight to your clipboard — working both **online and 100% offline**.

- **100% Local Extraction:** All image/file OCR executes directly inside your browser via bundled WebAssembly. Zero screenshots, files, or copied text ever leave your device.
- **Local `file://` Support:** Supports downloaded PDFs and images once *Allow access to file URLs* is toggled on inside `chrome://extensions`.
- **Free Trial & Licensing:** Includes a [TRIAL_DAYS]-day free trial out of the box with optional paid license upgrades verified over HTTPS.

## Files Included (GitHub Pages Root)

- `index.html` — Responsive landing page (`#features`, `#how-to-use`, `#pricing`, `#faq`)
- `privacy-policy.html` — Chrome Web Store compliant privacy disclosure
- `terms.html` — Terms of Service
- `404.html` — Custom fallback page
- `icons/` — Favicons and brand assets (`icon16.png`, `icon32.png`, `icon48.png`, `icon128.png`)
- `.nojekyll` — Ensures GitHub Pages serves all static files directly without Jekyll processing

## Quick Deployment to GitHub Pages

1. Replace all bracketed placeholders across `index.html`, `privacy-policy.html`, `terms.html`, and `README.md`:
   - `[CHROME_WEB_STORE_URL]`
   - `[SUPPORT_EMAIL]`
   - `[TRIAL_DAYS]` (e.g., `7`)
   - `[GITHUB_USERNAME]`
   - `[EFFECTIVE_DATE]` (e.g., `December 17, 2026`)
2. Push all files inside this folder directly to the root of a public GitHub repository named `pixswoop`.
3. Open **Settings → Pages** in GitHub, choose **Deploy from a branch** (`main` / `/(root)`), and save.
