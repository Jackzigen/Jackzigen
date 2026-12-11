# Jason Han

[English](README.md) · [中文](README.zh-CN.md)

I build production AI-agent systems and full-stack AI apps — from Python/FastAPI backends and multi-agent pipelines to native SwiftUI apps live on both the CN and US App Stores. Alongside solo products, I build open-source verification tools for AI-assisted coding and have 45+ merged PRs across open-source AI-agent and dev-tool repos, working across Python, Go, Rust, TypeScript, and Swift.

Before AI agents, I spent 12 years shipping production iOS apps — including teams behind fitness and fintech products with tens of millions of users. Now I combine that mobile shipping experience (StoreKit/IAP, performance, App Store release) with Python backends and agent pipelines to ship solo products end to end.

📍 Shenzhen, China (UTC+8, flexible US/EU overlap) · **Available for remote contracts** (AI agents · Python/FastAPI · iOS) · [zigenhan@gmail.com](mailto:zigenhan@gmail.com)

## Open-source contributions

I focus on repos in domains I already work in or tools I use daily. Since I build stock-research agents myself, I spent two months inside `Vibe-Trading` (HKUDS) — picking up issues across its data pipeline, backtest engine, and agent runtime, and working iteratively with the maintainers across 24 merged PRs. Most of my other contributions follow the same pattern: dev tools I run every day, or an iOS bug I can't walk past.

### Where I've been lately

| Repo | Status | Work |
|---|---|---|
| [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) (HKUDS) | 24 merged · 2 months | Data loaders, backtest engine, agent runtime, grounding & eval fixes |
| [orca](https://github.com/stablyai/orca) (stablyai) | 5 merged, ongoing | Agent hooks, UTF-16 formatter safety, opencode relay errors, Linear proxy routing, codex symlinks |
| [openidea](https://github.com/l0ng-ai/openidea) (l0ng-ai) | 11 merged, ongoing | Rust/Tauri IDE: Maven OS profiles, Vue/C#/Java fixes, GitHub PR tree, terminal, VCS, clipboard |
| [pinky](https://github.com/DIYgod/pinky) (DIYgod) | 1 merged | Fixed an iOS accessibility session leak pegging home-screen CPU at 90% |
| [gemini-cli](https://github.com/google-gemini/gemini-cli) (Google) | In review (#30726) | Sweep orphaned `projects.json` tmp files on init |

Two fixes above are still waiting on review, earlier threads in `rea` and `OpenMontage` are on pause, and my work in `magpie` stopped at root-cause writeups rather than patches. Elsewhere: a docs PR in `bowel` still in review, smaller merged fixes in `safe-anything` (2), `bla` (1), and `linger` (1). In total, that's 45 merged PRs across 7 repos so far.


## Shipped apps (solo, full-stack)

| App | Store | What it is |
|---|---|---|
| [深研 DeepInsight](https://apps.apple.com/cn/app/id6790739881) | CN App Store | Multi-agent stock research app (SwiftUI, FastAPI, 13-agent pipeline, IAP subscriptions) |
| [StockAgents](https://apps.apple.com/us/app/stockagents/id6802046117) | US App Store | Global edition from the same dual-target codebase, independent listing |


## Open-source tools (MIT)

I use AI coding agents heavily, and I got tired of agent-written code looking clean while hiding bad assumptions. Runs stall silently, patches skip reproducing the bug, and tests weaken assertions to turn green. I built these tools for my own workflow first — each covers a failure mode I kept hitting.

### PR quality & LLM runtime

| Tool | What it does | Stack |
|---|---|---|
| `redgreen` | Checks that a bugfix fails before the patch and passes after in throwaway worktrees (offline, no LLM, CI Action) | Go · `go install` |
| `assertguard` | AST detector for AI test cheating: 6 rules checked against real PRs (CLI, Claude Code hook, CI Action) | Rust · `cargo install` |
| `keypool-guard` | Active LLM API key pool sidecar: probes keys, quarantines failures, re-admits on recovery | Python · `pip` |

### Antigravity toolkit

| Tool | What it does | Stack |
|---|---|---|
| `agy-guard` | Watches Antigravity transcripts for silently wedged or dangling runs (zero deps) | Python · `pipx` |
| `agy-relay` | Packs session context and hands off on quota limits to official backup engines (agy BYOK, Jules, Gemini API) | Python · `uv tool` |
| `agy-doctor` | 30-second read-only Antigravity/Gemini region-access diagnostic (exit region, GeoIP mismatch, proxy/TUN leak, account lock) | Python · `git clone` |

## Work with me

I'm available for remote contract work. Reach me at **zigenhan@gmail.com** (Jason Han).

- **AI agents & verification:** multi-agent pipelines, tool use, deterministic evals and guardrails
- **Python backend (FastAPI):** async APIs, data pipelines, SQLite/Postgres, production deploys
- **iOS (SwiftUI / UIKit):** MVP to App Store release, StoreKit/IAP, performance and accessibility debugging

<a href="https://github.com/Jackzigen">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=Jackzigen&show_icons=true&theme=default&count_private=true&include_all_commits=true" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jackzigen&layout=compact&langs_count=8&exclude_repo=LeetCode,Algorithms-and-data-structures" />
</a>

<!-- agy-stats:begin -->
> 📊 **Live stats** (2026-12-11 12:00 UTC): **119** commits · **113** PRs · **14** reviews · **3** issues · 60 repos · 14★ on own repos · 6 followers
<!-- agy-stats:end -->