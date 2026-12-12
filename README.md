# grok-build-x-search

Use the **Grok Build CLI** as a real-time X (Twitter) search backend inside an AI agent workflow.

I run a personal agent stack (market research, scheduled reports, home automation). Web search covers pages; it does not cover what people are saying on X right now. Grok's `x_search` fills that gap, and the standalone Grok Build CLI exposes it headlessly, which makes it scriptable from any agent.

## Why the standalone 1.x CLI

- **Do not use Grok Build 2.x ("unified" builds) for X search — it does not work there.** The unified builds are a Cursor-platform merger: sign-in goes through cursor.com, and XSearch fails with *"X search is not available for this account."* In 1.x, `x_search` runs on your Grok account's own entitlement. Verified first-hand on 2026-12-01 with 2.0.5 vs 1.0.97.
- Stay on the standalone 1.x CLI (1.0.97 verified working) and don't let an update migrate the install to the unified channel.

## Setup

```bash
# Install with the official installer from x.ai (writes under ~/.grok)
export PATH="$HOME/.grok/bin:$PATH"

# Sign in with your own Grok/X account (device-code flow)
grok login --device-code

# Verify sign-in state before searching
grok models   # expect: "You are logged in with grok.com"
```

Sessions expire. If `grok models` prints *"You are not authenticated"*, re-run the device-code login. Treat expiry as routine, not a setup failure.

## Running a search

One scoped, read-only search per question (~26s in testing):

```bash
grok --no-subagents --max-turns 6 --reasoning-effort low -p "<prompt>"
```

A prompt that works well covers all of:

1. Instruct the agent to use X Search (`x_search`) and skip web search when you want X only.
2. Name the exact topic, accounts, or hashtags, plus a date range when recency matters.
3. Forbid every write action in explicit words — posting, replying, liking, reposting, following. State the task is read-only.
4. Ask for a bounded number of representative posts, each with date, account, a short summary, and the direct x.com URL.
5. Ask for an honest "not found" instead of invented posts.
6. Ask for the answer in your language.

## Cost and limits

Searches draw on your Grok subscription pool. Keep calls infrequent, scoped, and low-effort rather than broad and repeated. In my setup this runs before every A-share market open (overnight US/Korea/Japan discussion) plus ad-hoc research — enough to exhaust a Premium weekly quota, which is exactly why usage pool size matters for always-on agent workflows.

## How it's used in my stack

- **Pre-open market checks** — overnight X discussion on US semis, Fed expectations, and China ADRs feeds a 09:00 global-markets report and a 09:20 trading-desk decision.
- **Topic research** — "what is X saying about this product/announcement" with source links, attributed to accounts, short quotes only.
- **Fallbacks** — if the CLI session is expired and re-auth isn't possible, fall back to another x_search route or web search; never fabricate posts.

## License

MIT
