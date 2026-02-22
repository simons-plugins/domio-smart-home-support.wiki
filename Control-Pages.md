# Control Pages

Browse, view, and share your Indigo control pages directly from the Domio app.

## Overview

Control pages are custom web-based dashboards you build in Indigo. Domio brings them into the app with full authentication, caching, and deep link sharing.

## Features

- **Pages tab** — Browse all your Indigo control pages in a searchable list
- **Full-screen viewing** — Tap any page to view it full-screen with authenticated web rendering, loading and error states
- **Favorites** — Mark pages as favorites for quick access from your home screen
- **Room assignment** — Assign control pages to rooms so they appear alongside your devices
- **Deep links** — Share control pages via iMessage using `domio://page/{id}` links — tapping opens directly to that page
- **Siri & Shortcuts** — Open a specific control page via Siri or the Shortcuts app ("Open [page name]")
- **Caching** — CSS, JS, and images are cached so pages load faster after the first view
- **Multi-line names** — Long page names wrap across two lines instead of truncating

## How to Use

1. Open the **Pages** tab to see all your control pages
2. Tap a page to view it full-screen
3. Long-press or use the menu to add to favorites or assign to a room
4. Share a page link via iMessage — recipients with Domio installed will open directly to that page

## Deep Links

You can share any control page using the `domio://page/{id}` URL scheme. When someone with Domio installed taps the link in iMessage, the app opens directly to that page.

## Requirements

- Indigo server with control pages configured
- Pages are rendered from your Indigo web server, so the server must be reachable
