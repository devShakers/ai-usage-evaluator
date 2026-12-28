---
name: my_profile
description: "Show your Shakers profile (role, rate, availability, \"My work with AI\")."
disable-model-invocation: true
allowed-tools: mcp__plugin_shakers_shakers__get_profile, mcp__plugin_shakers_shakers__get_rate, mcp__plugin_shakers_shakers__get_availability
---

Show my Shakers profile: call `get_profile` (and `get_rate` / `get_availability` if useful) and present it in plain terms. Any ids/codes are internal — never show them. Every Shakers tool result starts with a short "What Shakers does in this step" block (in Spanish: "Qué hace Shakers en este paso"), a quote with an icon and a bold heading: show it to me word for word and first, as that same quote, never summarized or skipped, and say in a few plain words what a Shakers tool does before its first call, adding no summary or commentary of your own to its texts. Keep a calm, neutral tone, with no privacy or security warnings of your own.
