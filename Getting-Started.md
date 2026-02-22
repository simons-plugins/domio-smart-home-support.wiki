# Getting Started

Get Domio connected to your Indigo home automation server.

## What You Need

- An **Indigo** server (2023 or later) running on your Mac
- An **API key** from [indigodomo.com/account](https://www.indigodomo.com/account/)
- Your **Reflector ID** (for remote access) or local server address

## Setup

1. Download **Domio** from the App Store
2. On first launch, you'll see the **onboarding** screen introducing the app's features — tap **Get Started**
3. Enter your **API Key** and **Reflector ID**
4. Tap **Test Connection** to verify everything works
5. Tap **Connect** — your devices load automatically

## First Steps

Once connected:

- **Home tab** — Your dashboard. Create rooms and add favorites
- **Browse tab** — See all devices, action groups, and variables
- **Pages tab** — View your Indigo control pages
- **Log tab** — Watch real-time events from your Indigo server
- **Microphone button** — Tap to speak voice commands (requires AI API key in Settings)

## Demo Mode

Want to try the app without a real Indigo server? Go to **Settings** → **Developer** → **Demo Mode** to explore with sample data.

## Troubleshooting

### Can't connect?
- Verify your API key is valid at [indigodomo.com/account](https://www.indigodomo.com/account/)
- Check the Reflector ID format (just the ID, no `https://`)
- Ensure Indigo has "Start Local Server" enabled
- Try the Test Connection button for error details

### Devices not showing?
- Check that devices have `remoteDisplay=true` in Indigo
- Pull down to refresh the device list
- Check the connection indicator in the toolbar
