# Configurable AI Models

Customize which AI model powers the voice assistant from the app's Settings.

## Overview

By default, Domio uses Claude Haiku 4.5 for voice commands — it's optimised for speed so responses come back quickly. If you prefer more detailed or nuanced responses and don't mind a slightly longer wait, you can switch to a larger model.

## Features

- **Per-provider model selection** — Choose specific Claude or OpenAI model IDs
- **Automatic fallback** — If a custom model returns a 404 or 400 error, the app automatically retries with the default model
- **Persistent settings** — Your model choice is saved and used for all future voice commands

## How to Use

1. Go to **Settings** → **Voice Assistant** → **AI Models**
2. Enter your preferred model ID (e.g., `claude-sonnet-4-5-20250514`)
3. If the model isn't available, the app falls back to the default automatically

## Available Models

| Model | Speed | Detail |
|-------|-------|--------|
| `claude-haiku-4-5-20251001` | Fastest | Good for simple commands (default) |
| `claude-sonnet-4-5-20250514` | Medium | More detailed responses |

## Notes

- Invalid model IDs are handled gracefully with automatic fallback
- The model setting applies to both iPhone and Apple Watch voice commands
