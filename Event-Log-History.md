# Event Log History

Browse historical Indigo event logs with date navigation, filtering, and infinite scroll pagination.

## Overview

The event log tab shows real-time log entries as they happen. With event log history, you can also browse past entries — jump to a specific date, filter by source or severity, and scroll through your entire log history.

## Features

- **Historical browsing** — Load past event log entries beyond the real-time stream
- **Date picker** — Jump to any date to view that day's logs
- **Load Earlier / Load All Day** — Progressively load older entries or fetch an entire day at once
- **Infinite scroll** — Scroll to the top to automatically load older entries
- **Source filtering** — Filter logs by source (plugin, device, system, etc.)
- **Severity filtering** — Filter by severity level (info, warning, error)
- **Timeline bar** — Visual timeline indicator for quick navigation
- **Scroll-to-bottom FAB** — Floating button to jump back to the latest entries
- **Pinned search bar** — Search stays at the top while scrolling through entries
- **Compact layout** — Compressed row spacing with severity accent bar on expand for a denser, more readable display

## How to Use

1. Open the **Event Log** tab to see real-time entries
2. Use the **date picker** to jump to a specific day
3. Tap **Load Earlier** to fetch older entries, or **Load All Day** for the complete day
4. Use the **filter** buttons to narrow by source or severity
5. Tap any entry to expand and see full details with severity indicator

## Requirements

- The [Logs Over Reflector](https://www.indigodomo.com/pluginstore/317/) plugin must be installed for historical log access
- Real-time log streaming works without the plugin

## App Debug Log

Enable **Settings** → **Developer** → **Show App Debug Log** to see Domio's internal diagnostic entries alongside your Indigo logs. These include push notification delivery, WebSocket connection events, and background refresh activity. Filter by "Domio" source to see only app entries. See [Troubleshooting](Troubleshooting) for details.
