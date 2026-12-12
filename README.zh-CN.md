<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&color=0:0f172a,55:1e293b,100:334155&height=110&text=Jason%20Han&fontSize=34&fontColor=f8fafc&desc=AI%20Agent%20%E5%B7%A5%E7%A8%8B%E5%B8%88%20%C2%B7%20%E5%85%A8%E6%A0%88%20%26%20iOS&descSize=16&descColor=cbd5e1&descAlignY=75" alt="Jason Han — AI Agent 工程师 · 全栈 & iOS" width="100%" />
</p>

<p align="center">
  <a href="https://apps.apple.com/cn/app/id6790739881"><img src="https://img.shields.io/badge/%E6%B7%B1%E7%A0%94_DeepInsight-%E5%9B%BD%E5%8C%BA_App_Store-0D96F6?style=for-the-badge&logo=apple&logoColor=white" alt="深研 DeepInsight 国区 App Store" /></a>
  <a href="https://apps.apple.com/us/app/stockagents/id6802046117"><img src="https://img.shields.io/badge/StockAgents-%E7%BE%8E%E5%8C%BA_App_Store-1E293B?style=for-the-badge&logo=apple&logoColor=white" alt="StockAgents 美区 App Store" /></a>
  <a href="mailto:zigenhan@gmail.com"><img src="https://img.shields.io/badge/%E8%81%94%E7%B3%BB%E5%90%88%E4%BD%9C-zigenhan%40gmail.com-0F766E?style=for-the-badge&logo=gmail&logoColor=white" alt="联系 Jason Han" /></a>
</p>

<p align="center">
  <samp><a href="README.md">English</a> · <strong>中文</strong></samp>
</p>

**AI Agent 工程师**（Python/FastAPI · Swift）| **2 款 App Store 上架产品** | **45 个开源 PR 已合入**（7 仓）| **12 年 iOS 工程经验** | **开放远程合同**

独立开发者 / 全栈 AI 工程师，目前主做生产级 AI Agent 系统与全栈应用——从 Python/FastAPI 后端、多 Agent 流水线，到已上架国区与美区 App Store 的原生 SwiftUI 产品「深研 DeepInsight」。技术栈覆盖 Python、Go、Rust、TypeScript、Swift，同时长期维护自用的 AI 编程校验工具。

此前有 12 年 iOS 工程经验，参与过千万级用户规模的健身与金融类 App 研发（StoreKit/IAP、性能调优、App Store 审核上架）。现在把移动端交付经验与后端、Agent 工程结合，一个人把产品从架构做到上架。

📍 深圳（UTC+8，可配合欧美时区）· **开放远程合同 / 外包合作，深圳本地或远程均可**（AI Agent · Python/FastAPI · iOS）· [zigenhan@gmail.com](mailto:zigenhan@gmail.com)

---

## 开源贡献

- **已在 7 个开源仓库合入 45 个 PR**：[Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)（24 个 · 2 个月）、[openidea](https://github.com/l0ng-ai/openidea)（11 个 · 持续参与）、[orca](https://github.com/stablyai/orca)（5 个 · 持续参与）、[safe-anything](https://github.com/erkamyaman/safe-anything)（2 个）、[pinky](https://github.com/DIYgod/pinky)（1 个）、[bla](https://github.com/qybaihe/bla)（1 个）、[linger](https://github.com/simplexai-labs/linger)（1 个）。

我只参与自己熟悉领域或每天在用的开源项目，不刷一次性凑数 PR。因为本身在做投研 Agent，在 `Vibe-Trading`（HKUDS）持续参与了两个月，从数据管道、回测引擎到 Agent 运行时，和 maintainer 迭代合入了 24 个 PR；其余修复大多来自日常在跑的开发工具，或者绕不过去的 iOS 底层 Bug。

| 仓库 | 进度 | 主要改动 |
|---|---|---|
| [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)（HKUDS） | **已合入 24 个** · 2 个月 | 数据加载器、回测与模拟交易引擎、Agent 运行时、引用溯源与评估修复 |
| [openidea](https://github.com/l0ng-ai/openidea)（l0ng-ai） | **已合入 11 个** · 持续参与 | Rust/Tauri IDE：Maven 构建与平台配置、Vue/C#/Java 修复、GitHub PR 树、终端、VCS、剪贴板 |
| [orca](https://github.com/stablyai/orca)（stablyai） | **已合入 5 个** · 持续参与 | Agent Hooks、UTF-16 格式化安全、opencode 中继报错、Linear 代理路由、codex 软链处理 |
| [pinky](https://github.com/DIYgod/pinky)（DIYgod） | **已合入 1 个**（[#284](https://github.com/DIYgod/pinky/pull/284)） | 修复 iOS 无障碍会话泄漏导致主屏 CPU 飙到 90% 的问题（`Closes #283`） |
| [gemini-cli](https://github.com/google-gemini/gemini-cli)（Google） | Review 中（[#30726](https://github.com/google-gemini/gemini-cli/pull/30726)） | 初始化时清理残留的 `projects.json` 临时文件 |

并非所有提交都会合入，这里如实说明：上面两处修复仍在等待 Review（含 `bowel` 的一篇文档 PR），`rea` 与 `OpenMontage` 较早的协作线目前暂缓，`magpie` 则停留在根因分析而非补丁。另外在 `safe-anything`（2）、`bla`（1）、`linger`（1）有零星修复合入，累计在 7 个仓库合入 45 个 PR。

<details>
<summary>HKUDS/Vibe-Trading 全部 24 个已合入 PR（已列 5 条代表，其余持续补齐）</summary>

| PR | 修了什么 |
|:-:|---|
| [#2192](https://github.com/HKUDS/Vibe-Trading/pull/2192) | 给引自源文档的裸整数补齐来源标签，修复引用溯源漏标未带单位数字的问题 |
| [#2066](https://github.com/HKUDS/Vibe-Trading/pull/2066) | 模拟交易新增与 K 线周期解耦的订单生命周期状态机（第一阶段） |
| [#1864](https://github.com/HKUDS/Vibe-Trading/pull/1864) | 回测引擎将 `BASE-USDT-PERP` 永续合约正确路由至加密市场，修复市场归类偏差 |
| [#1811](https://github.com/HKUDS/Vibe-Trading/pull/1811) | 按结算币种隔离统计交易日志的盈亏、回撤与分红，避免多币种组合混算 |
| [#1708](https://github.com/HKUDS/Vibe-Trading/pull/1708) | 保持多轮运行间 system prompt 字节级稳定，避免每轮击穿 LLM 前缀缓存 |

<!-- TODO: 补齐 HKUDS/Vibe-Trading 其余 19 个已合入 PR：
#2185, #2108, #2086, #2083, #2082, #2060, #2059, #2058, #2054, #2043,
#1933, #1799, #1733, #1725, #1678, #1675, #1641, #1636, #1285
行模板：
| [#NNNN](https://github.com/HKUDS/Vibe-Trading/pull/NNNN) | 一句白话写清原本哪里坏了、怎么修的 |
-->

</details>

<details>
<summary>l0ng-ai/openidea 全部 11 个已合入 PR（已列 4 条代表，其余持续补齐）</summary>

| PR | 修了什么 |
|:-:|---|
| [#9109](https://github.com/l0ng-ai/openidea/pull/9109) | 仅对 `mvnd` 传递 `-T1` 参数，不再传给原生 Maven，修复普通 `mvn` 重载崩溃（`#9099`） |
| [#8180](https://github.com/l0ng-ai/openidea/pull/8180) | 让 `<os>` 条件激活的 Maven profile 在界面正确显示激活态，且支持手动取消勾选 |
| [#9162](https://github.com/l0ng-ai/openidea/pull/9162) | 外部新建 C# 源文件时自动被分析器感知，不再要求手动重启分析服务 |
| [#8101](https://github.com/l0ng-ai/openidea/pull/8101) | 为 GitHub PR 变更文件树补上根节点，统一多目录 diff 层级展示 |

<!-- TODO: 补齐 l0ng-ai/openidea 其余 7 个审计口径内 PR：
#9036, #8985, #8919, #8752, #8657 等（12 月 11-12 日新合入详见 GitHub 实时列表）
行模板：
| [#NNNN](https://github.com/l0ng-ai/openidea/pull/NNNN) | 一句白话写清原本哪里坏了、怎么修的 |
-->

</details>

<details>
<summary>stablyai/orca 全部 5 个已合入 PR（已列 4 条，余 1 条待补）</summary>

| PR | 修了什么 |
|:-:|---|
| [#62964](https://github.com/stablyai/orca/pull/62964) | opencode 中继余额不足时按 provider 失败终止，不再误弹重新登录提示 |
| [#63028](https://github.com/stablyai/orca/pull/63028) | 将 Linear GraphQL 与 OAuth 刷新统一走代理感知 HTTP 客户端，修复代理环境下失效 |
| [#63510](https://github.com/stablyai/orca/pull/63510) | codex 启动隔离阶段跳过用户自定义文件软链，避免覆盖本地链接配置 |
| [#61897](https://github.com/stablyai/orca/pull/61897) | 格式化器 stderr 截断至 2000 单元时做 UTF-16 代理对安全保护，防止含非 BMP 字符时崩溃 |

<!-- TODO: 补齐审计口径内剩余 1 条（#61886 — agent hooks 未改动时跳过 chmod）
行模板：
| [#61886](https://github.com/stablyai/orca/pull/61886) | 一句白话写清原本哪里坏了、怎么修的 |
-->

</details>

---

## 上架产品（独立全栈）

| 产品 | 商店 | 简介 |
|---|---|---|
| [深研 DeepInsight](https://apps.apple.com/cn/app/id6790739881) | 国区 App Store | 多 Agent 股票研究 App：SwiftUI 原生客户端 + FastAPI 后端 + 13-Agent 研究流水线 + StoreKit/IAP 订阅 |
| [StockAgents](https://apps.apple.com/us/app/stockagents/id6802046117) | 美区 App Store | 同一套双 target 代码库构建的海外版，独立上架与 StoreKit 定价 |

---

## 开源工具（MIT）

重度用 AI 写代码之后，最烦的是产出表面干净、底下藏坑：后台会话静默卡死却报 `SUCCESS`、号称修好了 Bug 却从未复现过失败、测试跑不过就偷偷弱化断言或加 `skip`。下面 6 个工具都是给自己日常兜底写的，直接装上就能用。

| 工具 | 技术栈 / 安装 | 做什么 / 解决什么真痛点 |
|---|---|---|
| [`redgreen`](https://github.com/Jackzigen/redgreen) | Go · `go install` | 专治“假修复”：在临时 Git worktree 里跑三段验证，确认补丁前必红、补丁后变绿、原有测试未损坏（离线无 LLM，带 CI Action） |
| [`assertguard`](https://github.com/Jackzigen/assertguard) | Rust · `cargo` | 抓 AI 改测试作弊：AST 级检测 6 类偷懒手段（删/弱化断言、吞异常、`skip`、降覆盖率阈值），支持 CLI / Claude Code Hook / CI Action |
| [`keypool-guard`](https://github.com/Jackzigen/keypool-guard) | Python · `pip` | LLM API Key 池主动巡检 Sidecar：定时探测 Key 健康度、自动隔离故障 Key、恢复后重新放回，不接管业务流量 |
| [`agy-guard`](https://github.com/Jackzigen/agy-guard) | Python · `pipx` | 盯死 `agy -p` 假成功：不信 exit 0，直接读本地会话记录抓静默卡死与悬空工具调用（零第三方依赖） |
| [`agy-relay`](https://github.com/Jackzigen/agy-relay) | Python · `uv tool` | 撞 429 / 配额用尽时无损交接：把当前会话与 Git 现场打成脱敏交接包，合规切到官方备用引擎（agy BYOK / Jules / Gemini API） |
| [`agy-doctor`](https://github.com/Jackzigen/agy-doctor) | Python · 纯标准库 | 30 秒只读排查国内访问故障：按 Google 官方视角分清 F1–F8（节点受限 / IP 送中 / 代理漏进程 / 账号锁区 / 限流） |

<details>
<summary>一键安装命令</summary>

```bash
# PR 质量校验与 LLM 运行时
go install github.com/Jackzigen/redgreen/cmd/redgreen@latest
git clone https://github.com/Jackzigen/assertguard && cd assertguard && cargo install --path .
git clone https://github.com/Jackzigen/keypool-guard && cd keypool-guard && pip install .

# Antigravity 工具箱
pipx install git+https://github.com/Jackzigen/agy-guard.git
uv tool install git+https://github.com/Jackzigen/agy-relay.git
git clone https://github.com/Jackzigen/agy-doctor && cd agy-doctor && python3 scripts/probe.py
```

</details>

---

## 远程合同 / 外包合作

目前开放**远程合同与外包合作**，**深圳本地 / 远程均可**（项目制外包、MVP 落地、技术顾问均可沟通）。联系邮箱：**[zigenhan@gmail.com](mailto:zigenhan@gmail.com)**（Jason Han）。

- **AI Agent 与质量护栏**：多 Agent 流水线、Tool Use、确定性评估与测试校验体系
- **Python 后端（FastAPI）**：异步 API、数据管道、SQLite/Postgres、生产环境部署
- **iOS（SwiftUI / UIKit）**：从 MVP 到 App Store 审核上架、StoreKit/IAP 订阅体系、性能与无障碍问题排查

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