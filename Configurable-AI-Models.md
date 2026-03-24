# Configurable AI Models

Customize which AI model powers the voice assistant.

## Overview

By default, Domio uses **Claude Haiku** for voice commands — it's optimised for speed and tool-calling accuracy. You can switch providers or choose specific models if you prefer.

## Supported Providers

### Claude (Anthropic)
- Default and recommended for voice control
- Enter your API key from [console.anthropic.com](https://console.anthropic.com)

### ChatGPT (OpenAI)
- Enter your API key from [platform.openai.com](https://platform.openai.com)

### Grok (xAI)
- Enter your API key from [console.x.ai](https://console.x.ai)

### Local LLM
- Connect to a local model running on your network via LM Studio, Ollama, or any OpenAI-compatible API
- No API key required (or use whatever key your server expects)
- Enter the base URL (e.g., `http://192.168.1.100:1234`)
- **Note:** Local models at 7-14B parameters are significantly slower and less accurate at tool calling than cloud providers. Best suited for users who prioritise privacy or offline operation.

## How to Configure

1. Go to **Settings** → **Voice Assistant**
2. Choose your **AI provider**
3. Enter your **API key** (not needed for Local LLM)
4. Optionally tap **AI Models** to choose a specific model ID

## Custom Model IDs

In **Settings** → **Voice Assistant** → **AI Models**, you can enter a specific model ID for each provider:

| Provider | Default Model | Alternatives |
|----------|--------------|-------------|
| Claude | `claude-haiku-4-5-20251001` | `claude-sonnet-4-5-20250514` (slower, more detailed) |
| OpenAI | `gpt-4o-mini` | `gpt-4o` (slower, more capable) |
| Grok | Provider default | Check xAI docs for available models |
| Local LLM | Auto-detected from server | Whatever model you load in LM Studio/Ollama |

## Automatic Fallback

If a custom model ID returns a 404 or 400 error (model not found), the app automatically retries with the default model. This prevents broken voice commands if a model is retired or renamed.

## Notes

- Model settings apply to both iPhone and Apple Watch voice commands
- Larger models give more detailed responses but are slower — for voice interaction, speed matters more than detail
- Local LLM accuracy depends heavily on the model's tool-calling capability. Qwen 2.5 7B Instruct is a reasonable starting point, but cloud providers are significantly better for this use case
