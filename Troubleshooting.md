# Troubleshooting

Common issues and how to resolve them.

## Connection Issues

### Can't connect to Indigo
- Verify your API key at [indigodomo.com/account](https://www.indigodomo.com/account/)
- Check Reflector ID format — just the ID, no `https://` prefix
- Ensure "Start Local Server" is enabled in Indigo preferences
- Tap **Test Connection** in Settings for specific error details

### Connection drops frequently
- Check your network stability (WiFi signal, router health)
- The app auto-reconnects with exponential backoff (1s → 2s → 4s → up to 30s)
- If on local mode, ensure the Indigo server IP/hostname hasn't changed

### Local connection not working
- Enter the server's IP address or hostname (e.g., `jarvis.local` or `192.168.1.100`)
- The local server port is usually 8176 (HTTPS)
- You'll need to accept the self-signed certificate on first connection

## Device Issues

### Devices not showing
- Check that devices have `remoteDisplay=true` in Indigo
- Pull down to refresh the device list
- Some device types (custom plugins) show as "unknown" — this is normal

### Device state out of date
- Check the connection indicator (green dot = connected)
- The app uses WebSocket for real-time updates — if disconnected, states may be stale
- Pull down to force a refresh

### Wrong device icon
- Long-press the device card → **Device Type** to set the correct classification
- See [Device Types](Device-Types) for details

## Voice Assistant Issues

### Voice not responding
- Check that you've entered an AI API key in **Settings** → **Voice Assistant**
- Verify the API key is valid (test at the provider's dashboard)
- Check your internet connection — voice commands require an API call

### Voice controls wrong device
- The assistant matches by device name — rename ambiguous devices in Indigo
- Use [Device Types](Device-Types) to ensure devices are correctly classified
- Try being more specific: "turn off the study pendant" instead of "turn off the light"

### Voice too slow
- Use Claude Haiku (default) — it's the fastest option
- Local LLM models are significantly slower (see [Configurable AI Models](Configurable-AI-Models))

## Push Notification Issues

See [Push Notifications → Troubleshooting](Push-Notifications#troubleshooting)

## Widget Issues

See [Widgets → Troubleshooting](Widgets#troubleshooting)

## App Debug Log

For hard-to-diagnose issues, enable the debug log:

1. Go to **Settings** → **Developer** → **Show App Debug Log**
2. Reproduce the issue
3. Open the **Log** tab and filter by "Domio" source
4. You'll see push delivery, connection events, and background refresh entries

This is especially useful for diagnosing push notification delivery and widget refresh problems.
