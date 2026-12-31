# Rudy's Blog Open Source

> An interactive, editorial-press style personal blog template built with pure HTML, CSS, Vanilla JavaScript, and PWA support — zero build step required.

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

---

## Features

- **Editorial Press Aesthetic**: Magazine-inspired typography using self-hosted WOFF2 fonts (`Newsreader`, `Inter`, `JetBrains Mono`) and a refined light/dark reading experience.
- **Zero-Build Static Architecture**: Pure HTML, CSS (`tailwind.min.css` + custom styles), and modular Vanilla JS — deploy directly to GitHub Pages, Cloudflare Pages, Vercel, or any static host.
- **Modular Sections**:
  - **Articles & Editorial Spreads** (`js/app.js`) — interactive reading flow and Spotlight search
  - **Listening Room / Vinyl Archive** (`js/art.js`) — curated audio, vinyl, and podcast showcase
  - **Moments** (`js/moment.js`) — short updates and moderated reader notes
  - **Work & Study Vault** (`js/work.js`) — structured notes and JSON backup export
  - **Mentors** (`js/mentors.js`) — curated thinkers, references, and inspirations
  - **Author Profile & Admin Settings** (`js/profile.js`) — customizable profile and site controls
- **PWA Ready**: Includes `manifest.json` and a Service Worker (`sw.js`) for offline caching and installability.

---

## Project Structure

```text
.
├── index.html          # Main entry point
├── manifest.json       # PWA web app manifest
├── sw.js               # Service Worker for caching
├── css/
│   ├── fonts.css       # Local @font-face declarations
│   ├── styles.css      # Core editorial layout & animations
│   └── tailwind.min.css
├── fonts/              # Self-hosted WOFF2 fonts (SIL OFL 1.1)
├── js/
│   ├── core.js         # Backend config placeholders & shared utilities
│   ├── app.js          # Navigation, spreads & Spotlight search
│   ├── art.js          # Listening Room & media curation
│   ├── moment.js       # Moments & reader notes
│   ├── work.js         # Work/Study vault & export
│   ├── mentors.js      # Mentors & references
│   ├── profile.js      # Author profile & admin panel
│   └── vendor/
│       └── supabase.min.js
├── LICENSE             # CC BY-NC-SA 4.0 License
└── README.md
```

---

## Quick Start & Configuration

1. **Use this template** (click **Use this template** on GitHub, or clone the repository).
2. **Replace the configuration placeholders** with your own values before deploying:

| Placeholder | Where to Update | Description |
| :--- | :--- | :--- |
| `YOUR_SUPABASE_PROJECT_ID` | `js/core.js`, `index.html` | Your Supabase project reference ID |
| `YOUR_SUPABASE_PUBLISHABLE_KEY` | `js/core.js` | Your Supabase anon/publishable API key |
| `YOUR_WORKER_DOMAIN` | `js/core.js`, `index.html` | Your Cloudflare Worker / API endpoint domain |
| `YOUR_MEDIA_DOMAIN` | `js/core.js`, `index.html`, `js/art.js` | Your R2 / CDN media asset domain |
| `YOUR_DOMAIN` | `index.html`, `js/app.js` | Your site's public domain |
| `author@YOUR_DOMAIN` | `index.html` | Your contact email address |
| `YOUR_GITHUB_USER/YOUR_PRIVATE_VAULT` | `js/core.js` | Optional private backup repository reference |

3. **Customize branding**: Update the site title, bio, and metadata in `index.html`, `manifest.json`, and `js/profile.js`.
4. **Preview locally**: Serve the folder with any static HTTP server (for example `python3 -m http.server 8000`) and open localhost in your browser.
5. **Deploy**: Push to GitHub and enable **GitHub Pages** (or connect to Cloudflare Pages / Vercel).

> **Security Note**: Never commit backend worker source files (`worker.js`), `.env` secrets, or private backup archives to a public repository. They are already listed in `.gitignore`.

---

## License & Attribution / 开源协议与署名要求

Copyright (c) 2026 **Rudy**.

This project is licensed under the **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License (CC BY-NC-SA 4.0)**. See [LICENSE](./LICENSE) for full details.

### What You Must Follow

- **Attribution (BY / 必须署名)**: If you use, adapt, or publish a site based on this template, you **must** give clear credit to the original author **Rudy**, provide a link to this repository and the license, and indicate if changes were made.
  - Recommended footer credit: `Template based on Rudy's Blog Open Source by Rudy (CC BY-NC-SA 4.0)`
- **NonCommercial (NC / 禁止商用)**: You may **not** use this template, its design, or its code for commercial purposes — including selling the template, monetized SaaS/agency client work, paid themes, or commercial brand sites — without explicit written permission from **Rudy**.
- **ShareAlike (SA / 相同方式共享)**: If you remix, transform, or build upon this template and distribute it, you must distribute your contributions under the **same CC BY-NC-SA 4.0 license**.

### Third-Party Assets

- Self-hosted fonts in `fonts/` (`Inter`, `JetBrains Mono`, `Newsreader`) are licensed under the **SIL Open Font License 1.1 (OFL-1.1)**.
- Third-party libraries in `js/vendor/` and `css/tailwind.min.css` remain under their respective open-source licenses.
