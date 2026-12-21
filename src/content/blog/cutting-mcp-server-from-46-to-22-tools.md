---
title: "Cutting My Self-Hosted MCP Server From 46 Tools to 22"
description: "My memory MCP server crept up to 46 tools and burned about 8,014 tokens before a prompt even started. I trimmed it to 22 default tools, cut the token payload by 56.5%, and added contract tests so it stays small."
publishDate: "2026-12-21"
author: "Tyler Miranda"
tags: ["MCP", "AI Agents", "TypeScript", "Software Engineering", "Personal Software"]
readTime: "2 min read"
draft: false
---

My self-hosted memory [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) server crept up to 46 tools. Nothing broke all at once, which is usually how this happens. You add a helper when an agent gets stuck, and you keep an old wrapper around so a script keeps working. Before long, every session is loading about 8,014 tokens of tool definitions before it reads your prompt.

None of those 46 tools had MCP annotations or strict input schemas either. If an agent passed a bad parameter name, it could fail late or ignore the extra key instead of flagging it right away.

So I trimmed the default list from 46 tools down to 22, which dropped the definition payload from roughly 8,014 tokens to 3,486 (down 56.5%). I renamed them on a plain `verb_noun` pattern so models have less guesswork between overlapping names. All 22 now have annotations and set `additionalProperties: false`, so unknown parameters get rejected up front.

I didn't want to delete workflows I still use once in a while or break older scripts in one shot. Six specialized tools moved behind an opt-in query parameter and a separate route, so everyday sessions don't pay to load them. The old tool names still work as unadvertised aliases through `tools/call`, even though `tools/list` no longer shows them. I also capped responses at 16 KB so one lookup can't dump a giant payload into the context window, and added per-caller token and query scoping.

To keep the bloat from creeping back in, I added a 5-test contract suite (`tests/mcp-contract.test.ts`) that checks the live tool surface. All 5 pass, catching tool count drift, missing annotations, and loose schemas before they sneak back into every turn.

It's easy to blame the model or keep tweaking system prompts when an agent picks the wrong tool or burns through context. For me, checking how big `tools/list` had gotten was worth a lot more than another round of prompt edits.
