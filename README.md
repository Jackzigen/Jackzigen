<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&color=0:0f172a,55:1e293b,100:334155&height=110&text=Jason%20Han&fontSize=34&fontColor=f8fafc&desc=AI-Agent%20Engineer%20%C2%B7%20Full-Stack%20%26%20iOS&descSize=16&descColor=cbd5e1&descAlignY=75" alt="Jason Han — AI-Agent Engineer · Full-Stack & iOS" width="100%" />
</p>

<p align="center">
  <a href="https://apps.apple.com/cn/app/id6790739881"><img src="https://img.shields.io/badge/DeepInsight-CN_App_Store-0D96F6?style=for-the-badge&logo=apple&logoColor=white" alt="DeepInsight on CN App Store" /></a>
  <a href="https://apps.apple.com/us/app/stockagents/id6802046117"><img src="https://img.shields.io/badge/StockAgents-US_App_Store-1E293B?style=for-the-badge&logo=apple&logoColor=white" alt="StockAgents on US App Store" /></a>
  <a href="mailto:zigenhan@gmail.com"><img src="https://img.shields.io/badge/Contact-zigenhan%40gmail.com-0F766E?style=for-the-badge&logo=gmail&logoColor=white" alt="Email Jason Han" /></a>
</p>

<p align="center">
  <samp><strong>English</strong> · <a href="README.zh-CN.md">中文</a></samp>
</p>

**AI-Agent Engineer** (Python/FastAPI · Swift) | **2 Live App Store Apps** | **45 Merged OSS PRs** (7 repos) | **12 Yrs iOS** | **Open to Remote Contracts**

I build production AI-agent systems and full-stack AI apps — from Python/FastAPI backends and multi-agent pipelines to native SwiftUI apps live on both the CN and US App Stores. Alongside solo products, I write open-source verification tools for AI-assisted coding and contribute fixes across Python, Go, Rust, TypeScript, and Swift.

Before AI agents, I spent 12 years shipping production iOS apps — including teams behind fitness and fintech products with tens of millions of users. Now I combine that mobile shipping discipline (StoreKit/IAP, performance, App Store review) with Python backends and agent pipelines to ship solo products end to end.

📍 Shenzhen, China (UTC+8, flexible US/EU overlap) · **Available for remote contracts** (AI agents · Python/FastAPI · iOS) · [zigenhan@gmail.com](mailto:zigenhan@gmail.com)

---

## Open-source contributions

- **45 merged PRs across 7 repos:** [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) (`24 merged · 2 months`), [openidea](https://github.com/l0ng-ai/openidea) (`11 merged · ongoing`), [orca](https://github.com/stablyai/orca) (`5 merged · ongoing`), [safe-anything](https://github.com/erkamyaman/safe-anything) (`2 merged`), [pinky](https://github.com/DIYgod/pinky) (`1 merged`), [bla](https://github.com/qybaihe/bla) (`1 merged`), and [linger](https://github.com/simplexai-labs/linger) (`1 merged`).

I focus on repos in domains I already work in or tools I use daily — not drive-by volume. Since I build stock-research agents myself, I spent two months inside `Vibe-Trading` (HKUDS), picking up issues across its data pipeline, backtest engine, and agent runtime and iterating with the maintainers across 24 merged PRs. Most other fixes follow the same rule: dev tools I run every day, or an iOS bug I can't walk past.

| Repo | Status | What the PRs cover |
|---|---|---|
| [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) (HKUDS) | **24 merged** · 2 months | Data loaders, backtest & paper-trade engine, agent runtime, grounding & eval fixes |
| [openidea](https://github.com/l0ng-ai/openidea) (l0ng-ai) | **11 merged** · ongoing | Rust/Tauri IDE: Maven builds & OS profiles, Vue/C#/Java fixes, GitHub PR tree, terminal, VCS, clipboard |
| [orca](https://github.com/stablyai/orca) (stablyai) | **5 merged** · ongoing | Agent hooks, UTF-16 formatter safety, opencode relay errors, Linear proxy routing, codex symlinks |
| [pinky](https://github.com/DIYgod/pinky) (DIYgod) | **1 merged** ([#284](https://github.com/DIYgod/pinky/pull/284)) | Fixed an iOS accessibility session leak pegging home-screen CPU at 90% (`Closes #283`) |
| [gemini-cli](https://github.com/google-gemini/gemini-cli) (Google) | In review ([#30726](https://github.com/google-gemini/gemini-cli/pull/30726)) | Sweep orphaned `projects.json` tmp files on init |

Not everything lands, and I'd rather be explicit about it: two fixes above are still waiting on review (including a docs PR in `bowel`), earlier threads in `rea` and `OpenMontage` are on pause, and my work in `magpie` stopped at root-cause writeups rather than patches. Elsewhere: smaller merged fixes in `safe-anything` (2), `bla` (1), and `linger` (1) — 45 merged PRs across 7 repos so far.

<details>
<summary>All 24 merged PRs in HKUDS/Vibe-Trading (showing 5 highlights — archive in progress)</summary>

| PR | What I fixed |
|:-:|---|
| [#2192](https://github.com/HKUDS/Vibe-Trading/pull/2192) | Quoted bare integers pulled from read documents with source labels so grounding stops dropping unlabelled numbers |
| [#2066](https://github.com/HKUDS/Vibe-Trading/pull/2066) | Built phase 1 of a bar-agnostic order lifecycle state machine for paper trading |
| [#1864](https://github.com/HKUDS/Vibe-Trading/pull/1864) | Routed `BASE-USDT-PERP` perpetual contracts to the crypto market in backtests instead of misclassifying the venue |
| [#1811](https://github.com/HKUDS/Vibe-Trading/pull/1811) | Pooled journal PnL, drawdown, and dividends per settlement currency so multi-currency accounts stop mixing currencies |
| [#1708](https://github.com/HKUDS/Vibe-Trading/pull/1708) | Kept the system prompt byte-stable across runs so LLM prefix caching stops busting every turn |

<!-- TODO: append remaining 19 merged PR rows in HKUDS/Vibe-Trading:
#2185, #2108, #2086, #2083, #2082, #2060, #2059, #2058, #2054, #2043,
#1933, #1799, #1733, #1725, #1678, #1675, #1641, #1636, #1285
Template:
| [#NNNN](https://github.com/HKUDS/Vibe-Trading/pull/NNNN) | One-line plain-language summary of what broke and what changed |
-->

</details>

<details>
<summary>All 11 merged PRs in l0ng-ai/openidea (showing 4 highlights — archive in progress)</summary>

| PR | What I fixed |
|:-:|---|
| [#9109](https://github.com/l0ng-ai/openidea/pull/9109) | Stopped passing `mvnd`-only `-T1` to plain Maven builds so standard `mvn` reloads stop crashing (`#9099`) |
| [#8180](https://github.com/l0ng-ai/openidea/pull/8180) | Made `<os>`-activated Maven profiles show as active in the UI and actually toggle off when disabled |
| [#9162](https://github.com/l0ng-ai/openidea/pull/9162) | Picked up externally created C# source files in the analyzer without requiring a restart |
| [#8101](https://github.com/l0ng-ai/openidea/pull/8101) | Added a root node to the GitHub pull request changes tree so multi-directory diffs group cleanly |

<!-- TODO: append remaining 7 audited PR rows in l0ng-ai/openidea:
#9036, #8985, #8919, #8752, #8657, ... (see live GitHub list for Dec 11-12 merges)
Template:
| [#NNNN](https://github.com/l0ng-ai/openidea/pull/NNNN) | One-line plain-language summary of what broke and what changed |
-->

</details>

<details>
<summary>All 5 merged PRs in stablyai/orca (showing 4 highlights — 1 row left)</summary>

| PR | What I fixed |
|:-:|---|
| [#62964](https://github.com/stablyai/orca/pull/62964) | Surfaced opencode relay credit exhaustion as a provider failure instead of falsely prompting the user to sign in |
| [#63028](https://github.com/stablyai/orca/pull/63028) | Routed Linear GraphQL and OAuth refresh through the proxy-aware HTTP client |
| [#63510](https://github.com/stablyai/orca/pull/63510) | Kept user file symlinks out of the codex startup unshare pass so linked configs aren't clobbered |
| [#61897](https://github.com/stablyai/orca/pull/61897) | Made the 2000-unit formatter stderr cap UTF-16 surrogate-safe so emoji/CJK output stops crashing truncation |

<!-- TODO: append remaining audited PR row (#61886 — agent hooks skip chmod on unchanged scripts)
Template:
| [#61886](https://github.com/stablyai/orca/pull/61886) | One-line plain-language summary of what broke and what changed |
-->

</details>

---

## Shipped apps (solo, full-stack)

| App | Store | What it is |
|---|---|---|
| [深研 DeepInsight](https://apps.apple.com/cn/app/id6790739881) | CN App Store | Multi-agent stock research app built end to end: native SwiftUI client, FastAPI backend, 13-agent research pipeline, StoreKit/IAP subscriptions |
| [StockAgents](https://apps.apple.com/us/app/stockagents/id6802046117) | US App Store | Global edition shipped from the same dual-target codebase with an independent App Store listing and StoreKit pricing |

---

## Open-source tools (MIT)

I use AI coding agents heavily, and I got tired of agent-written code looking clean while hiding bad assumptions: runs stall silently, patches skip reproducing the bug, and tests weaken assertions just to turn green. I built these tools for my own workflow first — each covers a failure mode I kept hitting.

| Project | Stack / Install | What it does |
|---|---|---|
| [`redgreen`](https://github.com/Jackzigen/redgreen) | Go · `go install` | Proves a bugfix actually reproduces before the patch and passes after in throwaway git worktrees — offline, no LLM, CI Action ready |
| [`assertguard`](https://github.com/Jackzigen/assertguard) | Rust · `cargo` | AST detector for AI test cheating: catches 6 evasion patterns (dropped/weakened assertions, swallowed errors, added skips, lowered thresholds) via CLI, Claude Code hook, or CI Action |
| [`keypool-guard`](https://github.com/Jackzigen/keypool-guard) | Python · `pip` | Active health sidecar for LLM API key pools: probes keys on a schedule, quarantines bad ones, re-admits on recovery without sitting in the data path |
| [`agy-guard`](https://github.com/Jackzigen/agy-guard) | Python · `pipx` | Watches Antigravity transcripts to catch silently wedged runs and dangling tool calls even when the process reports exit 0 (zero third-party deps) |
| [`agy-relay`](https://github.com/Jackzigen/agy-relay) | Python · `uv tool` | Packs sanitized session + git state and hands off on quota/429 limits to official backup engines (agy BYOK, Jules, Gemini API) |
| [`agy-doctor`](https://github.com/Jackzigen/agy-doctor) | Python · stdlib | 30-second read-only Antigravity/Gemini access diagnostic separating F1–F8 causes (exit region, GeoIP mismatch, proxy/TUN leak, account lock, rate limits) |

<details>
<summary>Quick install commands</summary>

```bash
# PR quality & LLM runtime
go install github.com/Jackzigen/redgreen/cmd/redgreen@latest
git clone https://github.com/Jackzigen/assertguard && cd assertguard && cargo install --path .
git clone https://github.com/Jackzigen/keypool-guard && cd keypool-guard && pip install .

# Antigravity toolkit
pipx install git+https://github.com/Jackzigen/agy-guard.git
uv tool install git+https://github.com/Jackzigen/agy-relay.git
git clone https://github.com/Jackzigen/agy-doctor && cd agy-doctor && python3 scripts/probe.py
```

</details>

---

## Work with me

I'm available for remote contract work. Reach me at **[zigenhan@gmail.com](mailto:zigenhan@gmail.com)** (Jason Han).

- **AI agents & verification:** multi-agent pipelines, tool use, deterministic evals and guardrails
- **Python backend (FastAPI):** async APIs, data pipelines, SQLite/Postgres, production deploys
- **iOS (SwiftUI / UIKit):** MVP to App Store release, StoreKit/IAP, performance and accessibility debugging

<p align="center">
  <a href="https://github.com/Jackzigen">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Jackzigen&theme=github_dark" />
      <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Jackzigen&theme=default" alt="GitHub stats" />
    </picture>
  </a>
  <a href="https://github.com/Jackzigen">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=Jackzigen&theme=github-dark-blue&hide_border=true" />
      <img height="165" src="https://streak-stats.demolab.com/?user=Jackzigen&theme=default&hide_border=true" alt="Contribution streak" />
    </picture>
  </a>
</p>

<!-- agy-stats:begin -->
> 📊 **Live stats** (2026-12-11 12:00 UTC): **119** commits · **113** PRs · **14** reviews · **3** issues · 60 repos · 14★ on own repos · 6 followers
<!-- agy-stats:end -->