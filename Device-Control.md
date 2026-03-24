# Device Control

Real-time control of your Indigo devices with instant visual feedback and live state synchronisation.

## Supported Device Types

### Relay Devices (Switches)

On/off control for switches, outlets, and other binary devices.

- Tap the device card to toggle on/off immediately
- Optimistic UI — the switch flips instantly, then confirms with the server
- Real-time state sync keeps all views up to date

### Dimmer Devices (Lights)

Brightness control with a smooth slider and power toggle.

- Large brightness percentage display (0–100%)
- Drag the slider to adjust brightness with haptic feedback
- Auto-off when slider reaches 0, auto-on when moved from 0
- Tap the power toggle for quick on/off
- 300ms debounce prevents command spam during slider drags
- Colour light support (RGB, colour temperature) where the device supports it

### Thermostat Devices

Full HVAC control with mode selection and setpoint adjustment.

- Current temperature display
- HVAC mode selector: Heat, Cool, Auto, Off
- Heat and cool setpoint adjustment (tap +/−)
- Unit-aware display based on device configuration

### Sensor Devices

Read-only display for temperature sensors, motion detectors, and other monitoring devices.

- Current reading display (temperature, humidity, etc.)
- Battery level indicator for battery-powered devices
- Last changed timestamp
- Values update in real-time

### Speed Control Devices (Fans)

Variable speed control with a slider.

- Speed level display (0–100%)
- Drag the slider to adjust speed
- Power toggle for on/off

### Sprinkler Devices

Zone control for irrigation systems.

### Custom/Plugin Devices

Devices from custom Indigo plugins may appear as "unknown". You can tag them with a [Device Type](Device-Types) so they show the correct icon and respond to voice commands.

## How to Use

1. Find your device in the **Home** tab (rooms/favorites) or **Browse** tab (all devices)
2. Tap a relay card to toggle it directly
3. Tap a dimmer, thermostat, sensor, fan, or other card to open the detail sheet
4. Adjust controls — changes are sent to Indigo immediately
5. All changes from other sources (other apps, schedules, triggers) appear in real-time

## Device Detail Sheet

Every device has a detail sheet with:
- Device-specific controls (brightness slider, thermostat setpoints, etc.)
- **Device Type** picker — classify the device for voice and category pills
- **Device History** chart (if SQL Logger data is available)
- **Device Info** section with raw state data

## Real-Time Sync

All device states update automatically via WebSocket. If the connection drops, the app reconnects with exponential backoff (1s → 2s → 4s → up to 30s) and refreshes all device states on reconnect. Cached data is shown immediately on app launch so you always see your last known state.
