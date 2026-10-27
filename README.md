### Hi, I'm Parker 👋

I build with AI agents: evaluation harnesses, LLM routing with hard data rules, security tooling, Solana programs, and the tooling that keeps a fleet of Claude and Codex sessions honest. Every project names the outside check that proves it worked.

**Public**
- [**security-audit-plus**](https://github.com/park11innyc-lgtm/security-audit-plus): a security audit skill for coding agents with a daily threat-intel loop. It matches OSV advisories, CISA's known-exploited list and security news against your pinned dependencies, then turns each hit into a focused review of your own code. Stdlib Python.
- [**model-wringer**](https://github.com/park11innyc-lgtm/model-wringer): a walk-forward test battery for "AI price models". It scores them against a no-skill null and a free reversal baseline and returns FAIL / ATTRIBUTED / PASS. It came out of an audit of a published candlestick foundation model: 3,767 out-of-sample forecasts, no detectable edge.

**Write-ups** (private code)
- **Skybox**: a stdlib-only Python LLM router. Data tiers, spend caps, HALT, an MCP server, an offline red-team suite.
- **Agent arena + push gate**: blind AI testers, a judge council, and CI and pre-push scans for secrets.
- **Launchpad**: Solana devnet (Anchor) with Next.js 15, an indexer and LiveKit streams, cross-checked by a BigInt model and fuzzing.
- **Agent ops kit**: cross-model code review, a fleet board, a WIP gate, model routing and secret-safe key entry.
- **OperatorSheets** (post-mortem): an agent-run digital-products shop. It shipped seven products, made no sales, and was killed on the data.

`Python` · `TypeScript` · `Rust/Anchor` · `Next.js` · `Postgres` · `Cloudflare Workers` · `MCP` · `Claude Code`
