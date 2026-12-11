# Jason Han
[English](README.md) · [中文](README.zh-CN.md)

独立开发者 / 全栈 AI 工程师，目前主做生产级 AI Agent 系统与全栈应用——从 Python/FastAPI 后端、多 Agent 流水线，到已上架国区与美区 App Store 的原生 SwiftUI 产品「深研 DeepInsight」。技术栈覆盖 Python、Go、Rust、TypeScript、Swift，开源社区已合入 45+ 个 PR。

此前有 12 年 iOS 工程经验，参与过千万级用户规模的健身与金融类 App 研发（StoreKit/IAP、性能调优、App Store 审核上架）。现在把移动端交付经验与后端、Agent 工程结合，一个人把产品从架构做到上架。

📍 深圳（UTC+8，可配合欧美时区）· **开放远程合同 / 外包合作，深圳本地或远程均可**（AI Agent · Python/FastAPI · iOS）· [zigenhan@gmail.com](mailto:zigenhan@gmail.com)

## 开源贡献

主要参与自己熟悉领域或每天在用的开源项目。因为本身在做投研 Agent，在 `Vibe-Trading`（HKUDS）持续参与了两个月，从数据管道、回测引擎到 Agent 运行时，和 maintainer 迭代合入了 24 个 PR；其余贡献大多来自日常使用的开发工具或遇到的 iOS 底层 Bug。

| 仓库 | 进度 | 主要改动 |
|---|---|---|
| [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)（HKUDS） | 已合入 24 个 · 2 个月 | 数据加载器、回测引擎、Agent 运行时、引用溯源与评估修复 |
| [openidea](https://github.com/l0ng-ai/openidea)（l0ng-ai） | 已合入 11 个 · 持续参与 | Rust/Tauri IDE：Maven 平台配置、Vue/C#/Java 支持修复、GitHub PR 树、终端、VCS、剪贴板 |
| [orca](https://github.com/stablyai/orca)（stablyai） | 已合入 5 个 · 持续参与 | Agent Hooks、UTF-16 格式化安全、opencode 中继报错、Linear 代理路由、codex 软链处理 |
| [pinky](https://github.com/DIYgod/pinky)（DIYgod） | 已合入 1 个 | 修复 iOS 无障碍会话泄漏导致主屏 CPU 飙到 90% 的问题 |
| [gemini-cli](https://github.com/google-gemini/gemini-cli)（Google） | Review 中（#30726） | 初始化时清理残留的 `projects.json` 临时文件 |

此外在 `safe-anything`（2）、`bla`（1）、`linger`（1）有零星修复合入；另有一些停留在根因排查或暂缓中的协作（`magpie`、`rea`、`OpenMontage`）。以上合计已在 7 个开源仓库合入 45 个 PR。


## 上架产品（独立全栈）

| 产品 | 商店 | 简介 |
|---|---|---|
| [深研 DeepInsight](https://apps.apple.com/cn/app/id6790739881) | 国区 App Store | 多 Agent 股票研究 App：SwiftUI 原生客户端 + FastAPI 后端 + 13-Agent 研究流水线 + StoreKit/IAP 订阅 |
| [StockAgents](https://apps.apple.com/us/app/stockagents/id6802046117) | 美区 App Store | 同一套双 target 代码库构建的海外版，独立上架 |


## 开源工具（MIT）

重度用 AI 写代码之后，最烦的是产出表面干净、底下藏坑：后台会话静默卡死却报 `SUCCESS`、号称修好了 Bug 却从未复现过失败、测试跑不过就偷偷弱化断言或加 `skip`。下面 6 个工具都是给自己日常兜底写的，直接装上就能用。

### PR 质量校验与 LLM 运行时

| 工具 | 做什么 / 为什么值得用 | 技术栈 |
|---|---|---|
| [`redgreen`](https://github.com/Jackzigen/redgreen) | 专治“假修复”：在临时 Git worktree 里跑三段验证，确认补丁前必红、补丁后变绿、原有测试未损坏（离线无 LLM，带 CI Action） | Go |
| [`assertguard`](https://github.com/Jackzigen/assertguard) | 抓 AI 改测试作弊：AST 级检测 6 类常见偷懒手段（删/弱化断言、吞异常、`skip`、降覆盖率阈值），支持 CLI / Claude Code Hook / CI Action | Rust |
| [`keypool-guard`](https://github.com/Jackzigen/keypool-guard) | LLM API Key 池主动巡检 Sidecar：定时探测 Key 健康度、自动隔离故障 Key、恢复后重新放回，不接管业务流量 | Python |

```bash
# redgreen（Releases 也提供预编译二进制）
go install github.com/Jackzigen/redgreen/cmd/redgreen@latest

# assertguard（Releases 也提供预编译二进制）
git clone https://github.com/Jackzigen/assertguard && cd assertguard && cargo install --path .

# keypool-guard
git clone https://github.com/Jackzigen/keypool-guard && cd keypool-guard && pip install .
```

### Antigravity 工具箱

| 工具 | 做什么 / 为什么值得用 | 技术栈 |
|---|---|---|
| [`agy-guard`](https://github.com/Jackzigen/agy-guard) | 盯死 `agy -p` 假成功：不信 exit 0，直接读本地会话记录抓静默卡死与悬空工具调用（零第三方依赖） | Python |
| [`agy-relay`](https://github.com/Jackzigen/agy-relay) | 撞 429 / 配额用尽时 30 秒无损交接：把当前会话与 Git 现场打成脱敏交接包，合规切到订阅自带的三个官方备用引擎（agy BYOK / Jules / Gemini API），首轮 token 省 80%+ | Python |
| [`agy-doctor`](https://github.com/Jackzigen/agy-doctor) | 30 秒只读排查国内访问故障：按 Google 官方视角分清 F1–F8（节点受限 / IP 送中 / 代理漏进程 / 账号锁区 / 限流），花钱买新号前先跑一遍（纯标准库） | Python |

```bash
# agy-guard
pipx install git+https://github.com/Jackzigen/agy-guard.git

# agy-relay（也支持 pipx）
uv tool install git+https://github.com/Jackzigen/agy-relay.git

# agy-doctor（纯标准库，无需安装）
git clone https://github.com/Jackzigen/agy-doctor && cd agy-doctor && python3 scripts/probe.py
```

## 远程合同 / 外包合作

目前开放**远程合同与外包合作**，**深圳本地 / 远程均可**（项目制外包、MVP 落地、技术顾问均可沟通）。联系邮箱：**[zigenhan@gmail.com](mailto:zigenhan@gmail.com)**（Jason Han）。

- **AI Agent 与质量护栏**：多 Agent 流水线、Tool Use、确定性评估与测试校验体系
- **Python 后端（FastAPI）**：异步 API、数据管道、SQLite/Postgres、生产环境部署
- **iOS（SwiftUI / UIKit）**：从 MVP 到 App Store 审核上架、StoreKit/IAP 订阅体系、性能与无障碍问题排查

<a href="https://github.com/Jackzigen">
  <img height="160" src="https://github-readme-stats.vercel.app/api?username=Jackzigen&show_icons=true&theme=default&count_private=true&include_all_commits=true" />
  <img height="160" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Jackzigen&layout=compact&langs_count=8&exclude_repo=LeetCode,Algorithms-and-data-structures" />
</a>

<!-- agy-stats:begin -->
> 📊 **Live stats** (2026-12-11 12:00 UTC): **119** commits · **113** PRs · **14** reviews · **3** issues · 60 repos · 14★ on own repos · 6 followers
<!-- agy-stats:end -->
