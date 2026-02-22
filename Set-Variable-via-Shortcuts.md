# Set Variable via Shortcuts

Set Indigo variable values using iOS Shortcuts, enabling powerful location-based automations without requiring background location permissions in the app.

## Overview

This feature adds a **Set Variable** action to the iOS Shortcuts app. Combined with iOS location triggers, you can automatically update Indigo variables when you arrive at or leave a location — no background location permissions needed because iOS Shortcuts handles the geofencing natively.

## Features

- **Set Variable intent** — A Shortcuts action that sets any Indigo variable to a specified value
- **Variable search** — Variables are searchable by name within the Shortcuts app
- **Location automations** — Combine with iOS location triggers (arrive/leave geofences) to automatically set variables
- **Validation** — The intent validates the variable exists and reports success or errors
- **Offline resolution** — Variable list is cached so Siri and Shortcuts can resolve variable names quickly

## How to Use

1. Open the **Shortcuts** app on your iPhone
2. Create a new automation → **Arrive** or **Leave** a location
3. Add the **Set Variable** action from Domio
4. Search for and select your Indigo variable
5. Enter the value to set

## Example Automations

| Trigger | Variable | Value | Use Case |
|---------|----------|-------|----------|
| Arrive home | `home_occupied` | `true` | Turn on lights, disable alarm |
| Leave home | `away_mode` | `active` | Arm alarm, turn off HVAC |
| Arrive at work | `location` | `work` | Adjust home thermostat |

## Requirements

- Variables must exist in Indigo before they can be set
- Indigo server must be reachable when the automation runs
