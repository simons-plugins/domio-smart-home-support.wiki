# Siri & Shortcuts

Domio integrates fully with iOS Shortcuts and Siri, giving you voice control, automations, and one-tap actions for your entire Indigo home — no need to open the app.

## Available Actions

| Action | Siri Phrase | What It Does |
|--------|-------------|--------------|
| **Turn On** | "Domio turn on [device]" | Turns on any relay or dimmer device |
| **Turn Off** | "Domio turn off [device]" | Turns off any relay or dimmer device |
| **Toggle** | "Domio toggle [device]" | Flips a device between on and off |
| **Set Brightness** | "Domio dim [device]" | Sets a dimmer to a specific brightness (0–100%) |
| **Run Scene** | "Domio run [scene]" | Executes an Indigo action group |
| **Set Variable** | "Domio set [variable]" | Sets an Indigo variable to a value |
| **Open Control Page** | "Domio open [page]" | Opens a control page in the app |
| **Ask Domio** | "Domio ask" | Opens the app into AI voice listening mode |

All actions work via **Siri voice commands**, in the **Shortcuts app**, and as part of **Shortcuts automations**.

## Using with Siri

Speak any of the phrases above. Siri recognises both "Domio" and "Indigo" as the app name:

- "Hey Siri, **Domio turn off** kitchen light"
- "Hey Siri, **Indigo run** goodnight"
- "Hey Siri, **Domio dim** bedroom lamp" → Siri prompts for brightness level
- "Hey Siri, **Domio ask**" → opens voice assistant in listening mode

For device commands, Siri searches your device list by name. If there's ambiguity, Siri presents a list to choose from.

## Building Shortcuts

Open the **Shortcuts** app and create a new shortcut. Search for "Domio" or "Indigo" to find all available actions.

### Simple Shortcut Examples

**Goodnight shortcut** (add to Home Screen or Action Button):
1. Add action: Turn Off → "All Hallway Lights"
2. Add action: Turn Off → "Living Room Lamp"
3. Add action: Run Scene → "Goodnight"

**Movie mode**:
1. Add action: Set Brightness → "Living Room" → 20%
2. Add action: Run Scene → "Movie Mode"

**Morning briefing**:
1. Add action: Turn On → "Kitchen Lights"
2. Add action: Ask Domio (opens voice assistant for a query)

## Automations

The real power is in **Shortcuts automations** — actions that run automatically based on triggers like location, time, Focus modes, or NFC tags. Because Domio actions run in the background (except Ask Domio and Open Control Page), automations execute silently without opening the app.

### Location-Based Automations

Use iOS geofencing to trigger Indigo actions when you arrive at or leave a location. iOS handles the location tracking natively — Domio doesn't need background location permissions.

**Arrive home:**
1. Shortcuts → Automation → **Arrive** → set your home address
2. Add actions:
   - Set Variable → `home_occupied` → `true`
   - Turn On → "Hallway Light"
   - Run Scene → "Welcome Home"
3. Set to run automatically (no confirmation needed)

**Leave home:**
1. Shortcuts → Automation → **Leave** → set your home address
2. Add actions:
   - Set Variable → `away_mode` → `active`
   - Run Scene → "Away Mode"
   - Turn Off → "All Lights" (if you have an action group for this)

**Arrive at work:**
1. Shortcuts → Automation → **Arrive** → set your work address
2. Add actions:
   - Set Variable → `location` → `work`
   - Set Brightness → "Home Office Lamp" → 0%

### Time-Based Automations

**Sunset lighting:**
1. Shortcuts → Automation → **Time of Day** → Sunset
2. Add actions:
   - Turn On → "Porch Light"
   - Set Brightness → "Living Room Lamp" → 60%

**Morning routine:**
1. Shortcuts → Automation → **Time of Day** → 7:00 AM (weekdays)
2. Add actions:
   - Run Scene → "Morning"
   - Turn On → "Kitchen Lights"
   - Set Variable → `morning_routine_ran` → `true`

### Focus Mode Automations

**Sleep Focus enabled:**
1. Shortcuts → Automation → **Sleep Focus turns on**
2. Add actions:
   - Run Scene → "Goodnight"
   - Set Variable → `sleep_mode` → `true`

**Work Focus enabled:**
1. Shortcuts → Automation → **Work Focus turns on**
2. Add actions:
   - Set Brightness → "Desk Lamp" → 80%
   - Turn Off → "TV"

### NFC Tag Automations

Place NFC tags around your home for tap-to-trigger actions:

**Bedside NFC tag:**
1. Shortcuts → Automation → **NFC** → scan your tag
2. Add actions:
   - Run Scene → "Goodnight"

**Front door NFC tag:**
1. Shortcuts → Automation → **NFC** → scan your tag
2. Add actions:
   - Run Scene → "Leaving Home"
   - Set Variable → `away_mode` → `active`

## Action Button

Assign any Domio shortcut to your iPhone's Action Button:

1. Settings → **Action Button** → **Shortcut**
2. Choose a Domio action (e.g., Ask Domio, Run Scene, Toggle device)
3. Press the Action Button to trigger instantly

## Tips

- **Combine actions** — chain multiple Domio actions in a single shortcut for complex scenes
- **Use variables for state** — set Indigo variables from Shortcuts, then use those variables in Indigo triggers and schedules for more complex logic
- **No app needed** — device commands, scenes, and variable changes run in the background. Only Ask Domio and Open Control Page open the app
- **Offline variable cache** — device and variable names are cached locally so Siri and Shortcuts can resolve them quickly even if lookup is slow
- **Works with Apple Watch** — shortcuts assigned to Watch complications trigger Domio actions from your wrist
