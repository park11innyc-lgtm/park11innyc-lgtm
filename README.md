### Hi, I'm Parker 👋

I build and run working systems with AI coding agents, and I test whether AI models actually work before anyone trusts them. AI agents write most of the code; I design the system and the tests it has to pass. University of Miami '28.

**Start here**
- [**agent-ops-kit**](https://github.com/park11innyc-lgtm/agent-ops-kit): the guardrails I run a fleet of coding agents under, including an independent review gate, a WIP gate, model routing and secret-safe key entry. Read the [case study](https://github.com/park11innyc-lgtm/agent-ops-kit/blob/main/case-study/LEDGER.md) (15 failures and the rule each one produced) or the [operating method](https://github.com/park11innyc-lgtm/agent-ops-kit/blob/main/docs/OPERATING_METHOD.md) (measured results, nulls included).
- [**ai-puzzle-calibration**](https://github.com/park11innyc-lgtm/ai-puzzle-calibration): a pre-registered study of when an AI is confidently wrong on Jane Street's puzzles, and which check catches it.
- [**trading-strategy-replication**](https://github.com/park11innyc-lgtm/trading-strategy-replication): a working paper (not peer reviewed) that tests 16 published trading strategies under rules set in advance. None passed after costs and statistical corrections, and neither did 9 planned combinations.
- [**model-wringer**](https://github.com/park11innyc-lgtm/model-wringer): a walk-forward test battery for "AI price models". It scores them against a no-skill null and a free reversal baseline. It came out of testing a published candlestick model: 3,767 out-of-sample forecasts, no detectable edge.
- [**security-audit-plus**](https://github.com/park11innyc-lgtm/security-audit-plus): matches your pinned dependencies against OSV, CISA's known-exploited list and security news, then turns each hit into a focused review of your own code. Stdlib Python.
- [**tool-vetting**](https://github.com/park11innyc-lgtm/tool-vetting): a Claude skill that checks an AI tool's claims, package and data egress before you install it.

**Write-ups** (private code)
- **Skybox**: a stdlib-only Python LLM router with data tiers, spend caps, a halt switch, an MCP server and an offline red-team suite.
- **Agent arena + push gate**: blind AI testers, a judge council, and CI and pre-push scans for secrets.
- **Launchpad**: a Solana devnet program (Anchor) with a Next.js 15 front end, cross-checked by a BigInt model and fuzzing.

`Python` · `SQL / Postgres` · `TypeScript` · `Next.js` · `MCP` · `Claude Code`

[LinkedIn](https://www.linkedin.com/in/parkerlevin28)
