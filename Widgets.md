# Home Screen Widgets

Keep an eye on your home without opening the app. Widgets show live device status on your iPhone home screen and lock screen.

## Widget Types

### Device Status (Small)
A single device with its current state — on/off, brightness, temperature, or sensor reading.

### Variable Value (Small)
A single Indigo variable showing its name and current value.

### Device Grid (Medium)
A 2×2 grid of devices with compact state indicators. Great for a room overview.

### Device Detail (Medium)
A rich single-device view with more detail — ideal for thermostats (showing current temp and setpoint) or dimmers (showing brightness).

## Adding Widgets

1. Long-press your home screen → tap **+** (top-left)
2. Search for **Domio**
3. Choose a widget type and size
4. Tap **Add Widget**
5. Long-press the widget → **Edit Widget** to choose which device or variable to display

## How Widgets Update

Widgets refresh their data through three mechanisms:

1. **Push notifications** — silent pushes from the Domio plugin trigger immediate refresh
2. **Background app refresh** — iOS periodically wakes the app to fetch fresh data
3. **Widget actions** — toggling a device from a widget triggers an immediate data refresh

## Widget Actions

Some widgets support direct interaction:

- **Device Grid** — tap a device to toggle it on/off
- **Device Detail** — tap to toggle the device
- **Action groups** — execute with a single tap

## Troubleshooting

### Widget shows stale data?
- Check that background app refresh is enabled for Domio in iOS Settings
- Enable push notifications — silent pushes keep widgets current
- Open the app briefly — this forces a data refresh that widgets pick up

### Widget shows "Connect in app"?
- Open Domio and sign in — widgets need credentials stored in the shared keychain
- Make sure you're connected to your Indigo server
