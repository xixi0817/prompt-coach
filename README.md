# Prompt & Mode Coach

A single-page web app that reviews a prompt before you run it. It checks for sensitive data, recommends where the work should happen (Project, Chat, Temporary Chat, or not a chat task), scores the prompt on six dimensions, rewrites it, and suggests follow-up questions.

**Live site:** https://xixi0817.github.io/prompt-coach/

## How it works
- **Offline rules (default):** everything runs in your browser. Nothing is sent anywhere.
- **AI mode (optional):** paste your own Anthropic API key in Settings. The key stays in your browser and is sent only to the Anthropic API. No key is stored in this repository.
- History is saved only in your browser's local storage and can be cleared in Settings.

## About
School project for CIS 9559 (AI for Business) at Baruch College. Non-commercial. This is not an official Baruch College tool.
