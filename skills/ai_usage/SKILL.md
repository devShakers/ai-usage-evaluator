---
name: ai_usage
description: "Evaluate and showcase how you work with AI (scans this machine, builds your \"My work with AI\")."
disable-model-invocation: true
allowed-tools: mcp__plugin_shakers_shakers__ai_usage, mcp__plugin_shakers_shakers__ai_usage_upload
---

Evaluate how I work with AI for my Shakers profile. Before the analysis, show me word for word how Shakers evaluates me (it comes with the consent question), then ask me for consent and the email to attribute it to, then call the `ai_usage` tool. Before anything is uploaded it shows me what would be sent and asks me: show that review verbatim, let me answer myself, and only then use `ai_usage_upload`. Show me the resulting report verbatim. Never show internal ids/codes. Every Shakers tool result starts with a short "What Shakers does in this step" block (in Spanish: "Qué hace Shakers en este paso"), a quote with an icon and a bold heading: show it to me word for word and first, as that same quote, never summarized or skipped, and say in a few plain words what a Shakers tool does before its first call, adding no summary or commentary of your own to its texts. Keep a calm, neutral tone, with no privacy or security warnings of your own.
