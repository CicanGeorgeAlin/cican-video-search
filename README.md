# CICAN VIDEO SEARCH

**A simple, free-first video discovery tool by CICAN GEORGE ALIN.**

Live website: https://cicangeorgealin.github.io/cican-video-search/

## Features
- One search interface that prepares searches across YouTube, Google Videos, Bing Videos, Facebook, TikTok, Instagram and Vimeo.
- Search destination cards appear even when no API key is configured; each opens live results on its original platform or search engine.
- Integrated YouTube result cards when a visitor supplies their own YouTube Data API v3 key.
- Optional integrated YouTube results using the official YouTube Data API v3.
- Relevance, newest, most-viewed and duration filters for YouTube search.
- Preview YouTube videos using the official embed player.
- Preview and attempt browser download of direct video files that the user owns or is authorized to download.
- Mobile-first dark interface and Buy Me a Coffee link.

## Free-first policy
No paid APIs, subscriptions, paid hosting or paid downloader services are part of this project. If an integration requires payment, it will not be added without explicit approval.

The site uses GitHub Pages and browser-side JavaScript. YouTube API keys are entered by the visitor and stored only in that visitor's browser local storage. Do not commit API keys to this repository. Restrict any Google API key to this site's HTTP referrers and the YouTube Data API.

See the [official YouTube quota documentation](https://developers.google.com/youtube/v3/determine_quota_cost).

## Important limitations
There is no universal, unlimited, free API that searches every social network. The federated search page opens live platform/search-engine results in separate tabs; it does not merge or scrape every platform's results into one index. Integrated result cards are currently available for YouTube when a visitor supplies an API key. Other platforms use public search destinations where an official, free, permitted integrated API is not available.

This project does not scrape behind logins, bypass privacy controls, defeat DRM, or circumvent platform download restrictions. YouTube search results open on YouTube; the API does not provide a general video-file download endpoint. The direct-file preview/download tool works only where the source server permits browser access and downloading.

## Enable YouTube search
1. Create a project in [Google Cloud Console](https://console.cloud.google.com/).
2. Enable **YouTube Data API v3**.
3. Create an API key.
4. Restrict the key to HTTP referrers for this GitHub Pages website and restrict the API to YouTube Data API v3.
5. Open the website, choose **API settings**, paste the key and save.

Platform search links work without an API key.

## Hosting
This repository is designed for GitHub Pages. The workflow in `.github/workflows/pages.yml` deploys the repository root. In GitHub, set **Settings → Pages → Build and deployment → Source → GitHub Actions** if it is not already selected.

## Principles
- Simple and effective.
- Free-first, with no paid dependencies.
- Public content and permitted access only.
- Original sources remain clearly identified.
- No false promises about universal search or downloads.
