## About this copy (CultureReset)

This is CultureReset's fork of **[gmh5225/voyant](https://github.com/gmh5225/voyant)** (default branch `master`). Upstream describes itself as: Fact-Verified Travel AI Agent.

- **Why it is here:** Saved as a reference while building NODE's agents, memory and tools.
- **Does anything run from it:** No.
- **Sync state:** This copy's history shares no commits with upstream's current `master`, so GitHub cannot compare them. It is an imported copy, not a synced fork. The only CultureReset commit is the README note listed below (checked 2026-12-07).
- **License:** see upstream; this fork does not change it. For updates and issues, use [upstream](https://github.com/gmh5225/voyant).

### Changes made in this fork

| Commit | Date | What it does |
|---|---|---|
| `e9452ea` | 2026-11-11 | Added a short CultureReset note to the top of this README. This section replaces it. No code, config or other file was changed. |

The upstream README follows unchanged.

---

# Voyant Travel Assistant

Voyant is a travel assistant with one disciplined meta-agent instead of a committee in a trench coat.
It plans tool calls, executes them, stores receipts, and verifies the answer before speaking too confidently.

## Quick Start

Run `cd root && npm install && npm run build && npm run start` for the API, or `cd root && npm run cli` for the terminal flow.
Minimum env is `LLM_PROVIDER_BASEURL` plus `LLM_API_KEY` or `OPENROUTER_API_KEY`; travel and search keys stay optional until you need those tools.

## How It Works

The meta-agent analyzes the request, picks tools, executes them asynchronously, blends the response, then records receipts and optional verification artifacts.
The result is a fast travel workflow with provenance, which is more useful than eloquence on its own.

## Perks

- One-agent orchestration with strict JSON control instead of vague tool chaos.
- Receipts and `/why`-style verification for answers that need to stand up later.
- Resilient I/O, explicit timeouts, and a test suite that leans toward real conversations.

Built by Alex Chernysh — alex@hireex.ai
