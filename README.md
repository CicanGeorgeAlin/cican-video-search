# CICAN VIDEO SEARCH

**A fast, free-first federated video search tool by CICAN GEORGE ALIN.**

Live website: https://cicangeorgealin.github.io/cican-video-search/

## Federated Search V1

Enter one search phrase and CICAN prepares it for eight public video search destinations:

- YouTube
- Google Videos
- Bing Videos
- TikTok
- Facebook
- Instagram (public Reels discovery through Google indexing)
- Vimeo
- Dailymotion

Choose a destination to open its live search results in a new tab. No API key, account, subscription or paid service is required by CICAN.

## How it works

This is a static website hosted on GitHub Pages. Browser-side JavaScript encodes the search phrase and creates the corresponding public search URLs. The results are served by each original platform or search engine.

**Federated search is not a single merged video index.** CICAN does not scrape platforms or claim to retrieve every result into its own database. Coverage, ranking and access vary by provider. Instagram discovery uses Google's public indexing and will not expose every Reel.

## Free-first policy

No paid APIs, subscriptions, paid hosting or paid downloader services are part of V1. Future integrations must use official, permitted access and must not introduce paid dependencies without explicit approval.

## Privacy and permissions

- The search phrase is sent only to the platform the visitor chooses to open.
- CICAN does not operate a video database or collect platform search results.
- The project does not scrape behind logins, bypass privacy controls, defeat DRM or circumvent platform download restrictions.
- Video playback and downloading remain on the original platform and subject to its rules and the visitor's rights.

## Hosting

This repository is designed for GitHub Pages. The workflow in `.github/workflows/pages.yml` deploys the repository root. In GitHub, set **Settings → Pages → Build and deployment → Source → GitHub Actions** if it is not already selected.

## Principles

- Fast, simple and mobile-friendly.
- Free-first, with no paid dependencies.
- Public content and permitted access only.
- Original sources remain clearly identified.
- No false promises about universal search or downloads.

## Support

https://buymeacoffee.com/cican
