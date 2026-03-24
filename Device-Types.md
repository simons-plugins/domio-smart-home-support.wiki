# Device Types

Domio classifies devices by type to provide the right controls, icons, and voice command behaviour. You can override the auto-detected type for any device.

## Why It Matters

When you say "turn off all the lights", Domio needs to know which devices are lights. A dimmer is obviously a light, but a smart plug controlling a lamp? Indigo sees it as a relay (switch). By tagging it as "Light", it appears in the Lights category pill, shows a lightbulb icon, and responds to voice commands about lights.

## Available Types

| Type | Icon | Auto-detected from |
|------|------|--------------------|
| Light | 💡 | Dimmers (always), relays with "light", "lamp", "pendant", "spotlight", etc. in the name |
| Fan | 🌀 | Speed control devices (always), relays with "fan" in the name |
| Thermostat | 🌡️ | Thermostat devices (always) |
| Sensor | 📡 | Sensor devices (always) |
| Security | 🛡️ | Devices with a security classification (alarm zones, motion sensors, door contacts) |
| Appliance | 🔌 | Sprinkler devices (always) |
| None | — | Explicit override: suppress auto-detection |

## How to Set

### From a device card (quick)
Long-press any device card → **Device Type** → choose a type.

### From the detail sheet
Open the device detail sheet → scroll to **Device Type** section → use the picker.

## Auto-Detection

Most devices are classified automatically:
- All **dimmers** are lights
- All **thermostats** are thermostats
- All **sensors** are sensors (unless they have a security classification)
- All **speed control** devices are fans
- **Relays** and **unknown** devices are matched by keywords in their name

If auto-detection gets it wrong, set it manually. Choose **None** to explicitly exclude a device from all categories.

## Where Types Are Used

- **Category pills** on the Home screen (Lights, Thermostats, Sensors, Security)
- **Voice commands** — "turn off all lights" includes all devices typed as Light
- **Device icons** — relays show a lightbulb if typed as Light, a fan if typed as Fan
- **Browse filtering** — tap a category pill to see all devices of that type

## Custom/Plugin Devices

Devices from custom Indigo plugins may show as "unknown" with a `?` icon. Tag them with the appropriate type and they work just like built-in devices — correct icon, included in the right category pill, and respond to voice commands.
