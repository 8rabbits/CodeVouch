# CodeVouch

**Your AI wrote it. Who reviewed it?**

CodeVouch is a VS Code extension that scans AI-generated code for the bugs AI actually makes — hallucinated APIs, placeholder URLs, SQL string formatting, silent fallbacks, hardcoded secrets — before they ship.

[![VS Code Marketplace](https://img.shields.io/badge/VS%20Code-Marketplace-blue)](https://marketplace.visualstudio.com/items?itemName=codevouch-ai.codevouch)
[![Website](https://img.shields.io/badge/Web-codevouch.codes-orange)](https://codevouch.codes)

![CodeVouch scan](media/walkthrough-1-scan.png)

## Why

In our own dogfooding across **75 AI-generated files**, **81%** contained at least one issue — **2,277 findings** in total. AI assistants produce statistically plausible code, not necessarily correct code. CodeVouch catches what your eyes skip at AI speed.

## Install

**Free on the VS Code Marketplace:**
https://marketplace.visualstudio.com/items?itemName=codevouch-ai.codevouch

Or in VS Code: Extensions view → search `CodeVouch` → Install.

## Free vs Pro

| | Free | Pro |
|---|---|---|
| Workspace scan (static rules) | ✅ | ✅ |
| Quality report & export | ✅ | ✅ |
| **Deep Review** (per-file & full workspace) | — | ✅ |
| Devices | — | 3 |
| Price | Free | $15/mo or $150/yr |

**Upgrade:** https://codevouch.codes/#pricing

## Open-sourced detection rules

This repository hosts CodeVouch's public detection rule library — the patterns that power the free static scan:

- `rules/patterns.json` — core issue patterns (placeholder URLs, hardcoded secrets, silent fallbacks, ...)
- `rules/react_ai.yaml` — React/Next.js AI-code pitfalls
- `rules/fastapi_kimi.yaml` — FastAPI / LLM-SDK pitfalls

Found a bug pattern that AI assistants keep producing? **Pull requests welcome.** The scanning engine and Pro Deep Review are closed source.

## Report issues

Bug reports and feature requests: use the [Issues](../../issues) tab above, or email support@codevouch.codes.

## Links

- Website: https://codevouch.codes
- Marketplace: https://marketplace.visualstudio.com/items?itemName=codevouch-ai.codevouch
- Privacy: https://codevouch.codes/privacy.html — your code never leaves your machine.
