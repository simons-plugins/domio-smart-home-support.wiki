# Device History

Charts showing how device states have changed over time — temperature trends, on/off patterns, energy usage, and more.

## Requirements

Device history requires the **SQL Logger** plugin running on your Indigo server. This plugin logs device state changes to a PostgreSQL database that Domio queries for chart data.

## How to Use

1. Open any device detail sheet (tap a device card)
2. Scroll down to the **history chart** section
3. Choose a time range: **1H**, **6H**, **24H**, **7D**, or **30D**
4. Tap the **column picker** (above the chart) to choose which data to display

## Available Data

The chart shows whatever columns your SQL Logger records for that device:

- **Thermostats** — temperature readings, setpoints, HVAC mode changes
- **Dimmers** — brightness levels over time
- **Relays** — on/off state changes (shown as a filled area chart)
- **Sensors** — temperature, humidity, battery level, any numeric value
- **Energy monitors** — power consumption, cumulative energy

## Chart Features

- **Area fill** with gradient for visual clarity
- **Min/max/current** annotations above the chart
- **Monotone interpolation** for smooth temperature curves
- **Time axis** labels adapt to the selected range
- **Column picker** with persistence — your selection is remembered per device

## Troubleshooting

### No history data?
- Verify SQL Logger is running and configured in Indigo
- Check that the device is being logged (SQL Logger settings)
- Try a longer time range — some devices may not have recent data
- The Domio History API plugin must be installed on your Indigo server
