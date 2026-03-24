# Voice Assistant

AI-powered natural language control for your Indigo home. Speak commands in plain English and the assistant understands what you want and controls your devices.

## Features

- **Floating microphone button** — always accessible from any tab
- **Natural language** — "turn off the kitchen lights", "set heating to 21", "what lights are on?"
- **Multi-device commands** — "turn off all the lights in the bedroom"
- **Clarification** — asks follow-up questions when a command is ambiguous
- **HVAC control** — "set the thermostat to cool mode" or "turn the heating to 21 degrees"
- **Device queries** — "what's the temperature in the living room?"
- **Voice responses** — hear spoken confirmation of actions
- **Configurable voice** — choose from available system voices
- **Device scope** — limit to room devices or include all devices
- **Bulk exclusions** — exclude specific devices from voice control
- **Device types** — devices tagged as "Light" are included in "turn off all lights"

## How to Use

1. Tap the **microphone button** (floating, bottom-centre on any tab)
2. Speak your command
3. The AI processes your request and executes device commands
4. You hear a voice confirmation of what was done

## AI Providers

Choose your preferred AI in **Settings** → **Voice Assistant**:

| Provider | API Key Required | Notes |
|----------|-----------------|-------|
| **Claude** (Anthropic) | Yes | Default. Haiku is fast and accurate |
| **ChatGPT** (OpenAI) | Yes | GPT-4o or GPT-4o-mini |
| **Grok** (xAI) | Yes | |
| **Local LLM** | No | Connect to LM Studio or Ollama on your network |

See [Configurable AI Models](Configurable-AI-Models) for model selection.

## Also Available Via

- **CarPlay** — hands-free voice control while driving (see [CarPlay](CarPlay))
- **Apple Watch** — voice control from your wrist (see [Apple Watch Voice Control](Apple-Watch-Voice-Control))
- **Siri** — "Hey Siri, ask Indigo to..." (see [Siri & Shortcuts](Siri-and-Shortcuts))
- **Action Button** — assign to your iPhone's Action Button for one-tap access

## Configuration

Go to **Settings** → **Voice Assistant** to configure:
- AI provider and API key
- AI model selection — see [Configurable AI Models](Configurable-AI-Models)
- Voice response toggle and voice selection
- Device scope (room-only or all devices)
- Bulk device exclusions

## Tips

- Be specific when you have similar device names: "turn off the study pendant" not "turn off the light"
- Tag relay devices as "Light" so they respond to bulk light commands — see [Device Types](Device-Types)
- The assistant reads device state in real-time, so "what's on?" always reflects the current state
