# Apple Watch Voice Control

Control your Indigo home with voice commands directly from your Apple Watch.

## Overview

The Domio Watch app uses a relay architecture — voice is captured on the Watch, sent to your iPhone for AI processing, and the response is displayed and spoken back on the Watch. This keeps the Watch app lightweight while leveraging the full AI pipeline on your iPhone.

## Features

- **Voice-only UI** — Tap to speak your command on the Watch
- **Relay architecture** — Watch captures voice, iPhone processes with AI, response sent back to Watch
- **Natural language** — Use the same commands as the iPhone app
- **Text-to-speech** — Responses are spoken aloud on the Watch
- **Timeout handling** — If processing takes longer than 12 seconds, shows "Still working on it..." instead of hanging
- **Error states** — Clear error messages displayed for 6 seconds for readability on the small screen

## How to Use

1. Open the **Domio** app on your Apple Watch
2. Tap the microphone button to speak your command
3. The response appears on screen and is spoken aloud

## Example Commands

- "Turn off the bedroom lights"
- "What's the temperature downstairs?"
- "Set the heating to 21 degrees"
- "Run the goodnight scene"

## Requirements

- Apple Watch paired with an iPhone running Domio
- iPhone must be reachable (uses WatchConnectivity)
- Indigo server must be reachable from the iPhone
