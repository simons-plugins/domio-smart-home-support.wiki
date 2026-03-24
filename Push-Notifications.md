# Push Notifications

Instant alerts from your Indigo home — no third-party notification services needed.

## How It Works

Domio sends push notifications through a secure relay:

```
Indigo Plugin → Cloudflare Relay → Apple Push Notification service → Your iPhone
```

Two types of push:
- **Visible alerts** — banner notifications with sound, deep links to devices or scenes
- **Silent pushes** — background widget refresh, no banner shown

## Setup

1. Install the **Domio Push** plugin on your Indigo server (available from the Indigo Plugin Store)
2. In the Domio app, go to **Settings** → **Notifications** → enable notifications when prompted
3. Subscribe to push notifications (optional subscription, covers your whole family via Family Sharing)
4. The plugin automatically detects your device and starts sending notifications

## Triggers

Push notifications are sent by Indigo triggers you create. Common examples:

- **Door opened** — "Front door opened" when a contact sensor trips
- **Temperature alert** — "Kitchen temperature below 15°C" from a thermostat
- **Motion detected** — "Garden motion detected" from a security sensor
- **Automation alert** — "Washing machine finished" from a smart plug state change

Configure triggers in Indigo using the Domio Push plugin's actions.

## Deep Links

Tap a notification to jump directly to:
- A specific **device** detail view
- A **control page**
- An **action group** to execute
- The **event log**

Deep links are configured in the Indigo trigger action.

## Notification History

View past notifications in the app: **Settings** → **Notifications** → **Notification History**. Each entry shows the timestamp, message, and a link to the source device.

## Widget Refresh

Silent push notifications automatically refresh your home screen widgets when device states change. This keeps widget data current without waiting for the next scheduled background refresh.

## Family Sharing

One push notification subscription covers everyone in your Apple Family Sharing group. Each family member receives notifications on their own device.

## Troubleshooting

### Not receiving notifications?
- Check **Settings** → **Notifications** — ensure permissions are granted
- Verify the Domio Push plugin is running in Indigo (check the Indigo event log)
- Check that your subscription is active in **Settings** → **Subscription**
- For TestFlight builds: debug Xcode builds don't receive production pushes

### Notifications delayed?
- Silent pushes may be throttled by iOS — Apple limits delivery when the app is backgrounded
- Visible alert notifications are delivered immediately and are not throttled

### Widget not updating?
- Enable the **App Debug Log** in Settings to see push delivery and widget refresh events
- Check that silent pushes are arriving (debug log shows "Silent push received")
