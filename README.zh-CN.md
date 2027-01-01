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

**AI Agent 工程师**（Python/FastAPI · Swift）| **12 年 iOS**（参与交付 1000 万+用户产品）| **13-Agent 生产管线** | **2 款独立上架 App Store 产品** | **开源贡献者** | **开放远程合同**

独立开发者 / 全栈 AI 工程师，目前主做生产级 AI Agent 系统与全栈应用——从 Python/FastAPI 后端、多 Agent 流水线，到已上架国区与美区 App Store 的原生 SwiftUI 产品「深研 DeepInsight」。技术栈覆盖 Python、Go、Rust、TypeScript、Swift，同时长期维护自用的 AI 编程校验工具。

此前有 12 年 iOS 工程经验，参与过千万级用户规模的健身与金融类 App 研发（StoreKit/IAP、性能调优、App Store 审核上架）。现在把移动端交付经验与后端、Agent 工程结合，一个人把产品从架构做到上架。

📍 深圳（UTC+8，可配合欧美时区）· **开放远程合同 / 外包合作，深圳本地或远程均可**（AI Agent · Python/FastAPI · iOS）· [zigenhan@gmail.com](mailto:zigenhan@gmail.com)

---

## 开源贡献

<!-- merged-bullet:begin -->
- **开源贡献：** 持续参与 **openidea**、**orca**，曾在 **Vibe-Trading** 连续深耕两个月，并为 **rust-anything**、**cc-switch**、**safe-anything**、**FreeHand**、**rea** 提交过定向修复及其他多个仓库——目前累计合入 190 个 PR，明细都在下方索引。
<!-- merged-bullet:end -->

我主要向自己正在深耕的领域代码库以及日常依赖的工具提交贡献。因为我本身在构建股票研究 Agent，曾在 `Vibe-Trading`（HKUDS）里连续投入两个月，围绕其数据管道、回测引擎与 Agent 运行时排查并解决问题，并与维护者紧密迭代。其余大多数补丁也遵循同样的原则：要么是日常开发工具里遇到的卡点，要么是绕不过去的 iOS 缺陷。

| 仓库 | 进度 | 主要改动 |
|---|---|---|
| [openidea](https://github.com/l0ng-ai/openidea)（l0ng-ai） | 持续参与 · 见下方索引 | Rust/Tauri IDE：Maven 与 Gradle 构建、Java/Kotlin/Vue/Svelte/C#/.NET 修复、插件市场、ACP 会话发现、VCS、编辑器与控制台、剪贴板、CI |
| [orca](https://github.com/stablyai/orca)（stablyai） | 持续参与 · 见下方索引 | CLI 空参数校验族（恢复命令/wait-submit/direction）、NFC/NFD 收件箱搜索、worktree 跨主机谱系、Gitea 分页、GitLab 编码、Agent Hooks、UTF-16 截断安全、Claude/Codex 机器人与编辑器修复 |
| [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)（HKUDS） | 已合并（2 个月）· 见下方索引 | 数据加载器、回测与模拟交易引擎、Agent 运行时、引用溯源与评估修复 |
| [cc-switch](https://github.com/farion1231/cc-switch)（farion1231） | 已合并（[#10699](https://github.com/farion1231/cc-switch/pull/10699)、[#10650](https://github.com/farion1231/cc-switch/pull/10650)、[#10866](https://github.com/farion1231/cc-switch/pull/10866)） | 避免将 Codex 时间提醒写入 system prompt；兼容 `omp` 全新安装时的空 flow providers 头；从 per-agent SQLite 读取 openclaw 活跃会话 |
| [rea](https://github.com/morluto/rea)（morluto） | 已合并（[#3023](https://github.com/morluto/rea/pull/3023)、[#15422](https://github.com/morluto/rea/pull/15422)、[#21409](https://github.com/morluto/rea/pull/21409)） | 新增 `~/.config/rea/rea.json` 持久化 Provider 配置；managed 边界校验接受 `inspect_native_exports` 证据；`--update` 拒绝应答中对 csv/tsv 降级为 json 建议 |
| [iDroid](https://github.com/tiann/iDroid)（tiann） | 已合并（[#3874](https://github.com/tiann/iDroid/pull/3874)、[#1138](https://github.com/tiann/iDroid/pull/1138)） | 保持数位板走手写笔（stylus）输入路径；内核支持响应 `thread_get_state` flavor 17（`ARM_NEON_STATE64`） |
| [FreeHand](https://github.com/microsoft/FreeHand)（Microsoft） | 已合并（[#825](https://github.com/microsoft/FreeHand/pull/825)） | 遇到 `invalid_prompt` 流式失败时不再重试 |
| [sleepytoken](https://github.com/erkamyaman/sleepytoken)（erkamyaman） | 已合并（[#534](https://github.com/erkamyaman/sleepytoken/pull/534)） | 输出目录缺失时明确提示尚未运行过夜间任务 |
| [pinky](https://github.com/DIYgod/pinky)（DIYgod） | 已合并（[#284](https://github.com/DIYgod/pinky/pull/284)） | 修复 iOS 无障碍会话泄漏导致主屏 CPU 飙到 90% 的问题（`Closes #283`） |
| [bowel](https://github.com/21stware/bowel)（21stware） | 已合并（[#461](https://github.com/21stware/bowel/pull/461)） | 修正 Linux 系统代理文档，按 `gsettings` 后端可用性而非桌面名判断（`Closes #458`） |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage)（OpenMontageInc） | 已合并（[#592](https://github.com/OpenMontageInc/OpenMontage/pull/592)） | 去掉 `videoSrc` 多余的 `public/` 前缀，修复 Remotion 字幕烧录报错（`Fixes #570`） |
| [gemini-cli](https://github.com/google-gemini/gemini-cli)（Google） | Review 中（[#30726](https://github.com/google-gemini/gemini-cli/pull/30726)） | 初始化时清理残留的 `projects.json` 临时文件 |

并非每一次贡献都会被合并：上表中的 `gemini-cli` 修复与 `freefall` 的补丁仍在等待评审，而在 `magpie` 中的工作则止步于根因分析记录，并未提交代码补丁。<!-- merged-elsewhere:begin -->
其余仓库的已合并修复——包括 `rust-anything`、`safe-anything`、`langcore-live2d-studio`、`tear`以及几处单次修复——均收录在文末的最后一个折叠列表中。
<!-- merged-elsewhere:end -->

<!-- merged-blocks:begin -->
<details>
<summary>已合并 PR 索引 — stablyai/orca（76）</summary>

| PR | 修了什么 |
|:-:|---|
| [#99560](https://github.com/stablyai/orca/pull/99560) | fix(sidebar): match the working spinner to the agent row on workspace cards |
| [#95253](https://github.com/stablyai/orca/pull/95253) | i18n: translate customCliUnavailable + usage status bar keys in all 10 locales |
| [#90423](https://github.com/stablyai/orca/pull/90423) | fix(muse): load the model list when an effort entry uses tier |
| [#90118](https://github.com/stablyai/orca/pull/90118) | fix(sidebar): keep options menu open when picking a card style |
| [#89232](https://github.com/stablyai/orca/pull/89232) | fix(cursor): show the dashboard's current monthly usage on team-limited accounts |
| [#87719](https://github.com/stablyai/orca/pull/87719) | fix(bitbucket): resolve the public www.bitbucket.org remote alias in parseBitbucketRepoRef |
| [#87270](https://github.com/stablyai/orca/pull/87270) | fix(antigravity): let a resumed process re-announce its conversation over a retained ended row |
| [#87230](https://github.com/stablyai/orca/pull/87230) | fix(shell): allow = in the mailto recipient local part |
| [#87128](https://github.com/stablyai/orca/pull/87128) | fix(bots): treat blank lines holding spaces as blank in a starter SOUL.md |
| [#86565](https://github.com/stablyai/orca/pull/86565) | fix(chat): fill the bolt on Fast chips when Fast is on |
| [#86144](https://github.com/stablyai/orca/pull/86144) | fix(file-search): match Greek names whose sigma ends a word in the files sidebar |
| [#85928](https://github.com/stablyai/orca/pull/85928) | fix(csv): sort adjacent negative int64 values correctly in the table view |
| [#85432](https://github.com/stablyai/orca/pull/85432) | fix(agents): open the chat, not another session, from dashboard cards and worker rows |
| [#84064](https://github.com/stablyai/orca/pull/84064) | fix(agent-status): keep a Claude turn working while its Stop hooks still run |
| [#83502](https://github.com/stablyai/orca/pull/83502) | fix(mobile): list only agents the bot's computer can run in bot Settings |
| [#83396](https://github.com/stablyai/orca/pull/83396) | fix(orchestration): hold mail when a narrow pane wraps the Claude question footer |
| [#82917](https://github.com/stablyai/orca/pull/82917) | fix(mobile): follow each computer's manual project order in Sessions > Workspaces |
| [#82892](https://github.com/stablyai/orca/pull/82892) | fix(windows): start the console process list helper in the packaged runtime |
| [#82642](https://github.com/stablyai/orca/pull/82642) | fix(computer): report missing python3 as an unsupported capability on Linux |
| [#82496](https://github.com/stablyai/orca/pull/82496) | fix(usage): skip the forced rescan for stale-chat automation runs |
| [#82336](https://github.com/stablyai/orca/pull/82336) | fix(native-chat): hide Codex automation cards keyed by id as well as automation_id |
| [#81898](https://github.com/stablyai/orca/pull/81898) | fix(acp): settle idle OpenCode background shells when their process exits |
| [#81843](https://github.com/stablyai/orca/pull/81843) | fix(native-chat): show a background command from its launching tool call when the exact read has none |
| [#81502](https://github.com/stablyai/orca/pull/81502) | fix(antigravity): drop a remembered bare model once it lists as one grouped selector |
| [#80869](https://github.com/stablyai/orca/pull/80869) | fix(terminal): start a pane once its sleeping recipe VM is awake |
| [#80487](https://github.com/stablyai/orca/pull/80487) | fix(bots): read a connected host's bot list again when its read fails |
| [#80165](https://github.com/stablyai/orca/pull/80165) | 修复 Antigravity 菜单在按 Gemini API key 计费时隐藏已存 Google 账户的问题 |
| [#79795](https://github.com/stablyai/orca/pull/79795) | 修复机器人群聊打开时停在历史中间的问题，现在直达最新消息并跟随到底 |
| [#79761](https://github.com/stablyai/orca/pull/79761) | 在弹出窗口设置菜单恢复 Open-as 选项，Agent 仪表盘可切回窗口内显示 |
| [#79647](https://github.com/stablyai/orca/pull/79647) | 修复 checkpoint 提交误用他人邮箱、导致 GitHub 归错作者的问题 |
| [#79546](https://github.com/stablyai/orca/pull/79546) | fix(repos): move saved chats to a project re-added after a rename |
| [#79528](https://github.com/stablyai/orca/pull/79528) | 修复 Windows 下删除工作区半途而废留下幽灵目录的问题，输出截断时重新查询 Git |
| [#79437](https://github.com/stablyai/orca/pull/79437) | 在 orcad 启动时注册 Gitea 地址解析器，WSL/SSH 主机现在会使用已保存的服务器地址 |
| [#79425](https://github.com/stablyai/orca/pull/79425) | 修复主线程卡顿超 3 秒时丢弃已返回的钥匙串结果、导致登录误报失败 |
| [#79382](https://github.com/stablyai/orca/pull/79382) | fix(terminal): send a worker brief after a permission signal has settled |
| [#77754](https://github.com/stablyai/orca/pull/77754) | 「anyway」与窗口提示语改为自然的日语表达 |
| [#77620](https://github.com/stablyai/orca/pull/77620) | worker-release 可清理进程已退出的 kept-open worker |
| [#77450](https://github.com/stablyai/orca/pull/77450) | Antigravity 工作区用量提示按用量上限解读 |
| [#77445](https://github.com/stablyai/orca/pull/77445) | 混合触发自动化中被取代的限量运行自动关闭 |
| [#76914](https://github.com/stablyai/orca/pull/76914) | launchd 未运行的 macOS 终端服务启动或清理 |
| [#76855](https://github.com/stablyai/orca/pull/76855) | 关闭流式浏览器标签页不再连带退出应用 |
| [#76507](https://github.com/stablyai/orca/pull/76507) | gh 无法刷新时说明 Copilot 用量为何是缓存值 |
| [#76352](https://github.com/stablyai/orca/pull/76352) | `<div />` 等自闭合 HTML 标签按文本显示，不再被吞掉 |
| [#76338](https://github.com/stablyai/orca/pull/76338) | OMP write 工具写入的文件列入 diff 与 Changed files 面板 |
| [#76129](https://github.com/stablyai/orca/pull/76129) | 手动专用链接 skill 在回退索引中排在自动 skill 之后 |
| [#75587](https://github.com/stablyai/orca/pull/75587) | `--effort` 启动预检前先等待 agent 就绪 |
| [#75260](https://github.com/stablyai/orca/pull/75260) | 本机关闭 bots 时隐藏 Linked accounts |
| [#74866](https://github.com/stablyai/orca/pull/74866) | 已删除的图片查看行明确显示「Preview unavailable」，不再和加载中状态混淆 |
| [#74518](https://github.com/stablyai/orca/pull/74518) | 侧聊交接通知列出未回应的机器人提问，Home Chat 不再遗漏待办 |
| [#74380](https://github.com/stablyai/orca/pull/74380) | 调用 `claude auth login` 时不再附带 `--plugin-dir` 参数 |
| [#74166](https://github.com/stablyai/orca/pull/74166) | fix(project-setup): stop imported folders from showing as forks of themselves |
| [#73420](https://github.com/stablyai/orca/pull/73420) | 房间机器人回合的 prompt 改用所属话题标题命名 |
| [#73289](https://github.com/stablyai/orca/pull/73289) | 向 Codex 机器人自建的 stdio 服务透传调用方会话 ID |
| [#71852](https://github.com/stablyai/orca/pull/71852) | 固定账号启动时剔除继承下来的 OAuth token |
| [#70422](https://github.com/stablyai/orca/pull/70422) | Cursor 以扩展方式安装时保留按行号打开文件能力 |
| [#70102](https://github.com/stablyai/orca/pull/70102) | fix(gitea): keep scanning PR pages past a server-capped page size |
| [#69936](https://github.com/stablyai/orca/pull/69936) | 无论应用语言如何，在 Agents 设置中正确翻译已知推理强度选项 |
| [#69542](https://github.com/stablyai/orca/pull/69542) | fix(cli): reject --setup when automations create targets a --bot |
| [#69473](https://github.com/stablyai/orca/pull/69473) | 在触发编辑器 50 MB 文本阈值前先识别本地二进制文件 |
| [#69211](https://github.com/stablyai/orca/pull/69211) | 标题不含 ASCII 字符时改按身份标识为工作项命名 |
| [#69187](https://github.com/stablyai/orca/pull/69187) | 在 Go to Symbol 中列出 Ruby 运算符与 setter 方法 |
| [#68761](https://github.com/stablyai/orca/pull/68761) | 让 ipynb 编辑器遵守单元格禁编辑/禁删除元数据，锁定项仍可查看 |
| [#68678](https://github.com/stablyai/orca/pull/68678) | 将多行纯标记输出识别为静默结果 |
| [#68297](https://github.com/stablyai/orca/pull/68297) | fix(jira): match attachment names across Unicode spellings (NFC/NFD) |
| [#67961](https://github.com/stablyai/orca/pull/67961) | fix(orchestration): reject a blank --retry-of instead of silently starting a new task |
| [#67295](https://github.com/stablyai/orca/pull/67295) | 从 provider 记录读取 Tidy-up 回合的提问者，记忆更新不再只看到单边 |
| [#65774](https://github.com/stablyai/orca/pull/65774) | Run 目标选择器统一 macOS NFC/NFD 字节拼写，带重音路径不再消失 |
| [#65715](https://github.com/stablyai/orca/pull/65715) | Claude Code 面板中 Ctrl+Delete 改发 `ESC d`，恢复「删除后一个词」而非单字符 |
| [#64703](https://github.com/stablyai/orca/pull/64703) | 收件箱搜索统一NFC/NFD，修复Mac目录搜不到 |
| [#64300](https://github.com/stablyai/orca/pull/64300) | 拒绝send命令空目标参数，防空变量静默发错会话 |
| [#64250](https://github.com/stablyai/orca/pull/64250) | 拒绝launch空白prompt，防拉起空转Agent |
| [#63510](https://github.com/stablyai/orca/pull/63510) | codex 启动隔离阶段跳过用户自定义文件软链，避免覆盖本地链接配置 |
| [#63028](https://github.com/stablyai/orca/pull/63028) | 将 Linear GraphQL 与 OAuth 刷新统一走代理感知 HTTP 客户端，修复代理环境下失效 |
| [#62964](https://github.com/stablyai/orca/pull/62964) | opencode 中继余额不足时按 provider 失败终止，不再误弹重新登录提示 |
| [#61897](https://github.com/stablyai/orca/pull/61897) | 格式化器 stderr 截断至 2000 单元时做 UTF-16 代理对安全保护，防止含非 BMP 字符时崩溃 |
| [#61886](https://github.com/stablyai/orca/pull/61886) | 未变hook脚本跳过chmod，避免重装改时间戳触发误报 |

</details>

<details>
<summary>已合并 PR 索引 — l0ng-ai/openidea（50）</summary>

| PR | 修了什么 |
|:-:|---|
| [#15909](https://github.com/l0ng-ai/openidea/pull/15909) | fix(agents): keep subagent chip dividers inside their rows on phones |
| [#13820](https://github.com/l0ng-ai/openidea/pull/13820) | fix(spell): check only the contents of string literals, not prefix or quotes |
| [#13259](https://github.com/l0ng-ai/openidea/pull/13259) | 让渲染后的 {@link} 可点击跳转到对应声明 |
| [#12682](https://github.com/l0ng-ai/openidea/pull/12682) | 修复等长  覆写不重绘导致控制台进度行卡住不刷新 |
| [#12223](https://github.com/l0ng-ai/openidea/pull/12223) | 分类依赖声明不再拉动整个 reactor 类目录 |
| [#12107](https://github.com/l0ng-ai/openidea/pull/12107) | 行尾注解定位跳过折叠保留的文本 |
| [#12088](https://github.com/l0ng-ai/openidea/pull/12088) | 单文件 C/C++ 构建命令按原样调试 |
| [#12052](https://github.com/l0ng-ai/openidea/pull/12052) | 拒绝隐藏任务卡住的权限请求 |
| [#12047](https://github.com/l0ng-ai/openidea/pull/12047) | 不支持的文件传输错误中点名项目类型 |
| [#12034](https://github.com/l0ng-ai/openidea/pull/12034) | 在 schema 节点选中的脚本于该 schema 内执行 |
| [#11990](https://github.com/l0ng-ai/openidea/pull/11990) | 通知组静音时错误气泡继续弹出（`#11984`） |
| [#11804](https://github.com/l0ng-ai/openidea/pull/11804) | Branches 面板横向滚动，不再裁切仓库名 |
| [#11749](https://github.com/l0ng-ai/openidea/pull/11749) | 大小写不匹配的 direnv unset 不再丢变量 |
| [#11738](https://github.com/l0ng-ai/openidea/pull/11738) | Surefire argLine 中解析 `${settings.localRepository}` |
| [#11515](https://github.com/l0ng-ai/openidea/pull/11515) | 程序已自带样式的运行输出行不再被日志级别配色覆盖 |
| [#11398](https://github.com/l0ng-ai/openidea/pull/11398) | 自定义标签着色器保留 Svelte 组件标签的完整名称 |
| [#11386](https://github.com/l0ng-ai/openidea/pull/11386) | `jdtls` 未服务当前项目时让 Kotlin 桥接保持静默 |
| [#11368](https://github.com/l0ng-ai/openidea/pull/11368) | 为 Git Log 变更文件列表包裹带总数的根节点 |
| [#11361](https://github.com/l0ng-ai/openidea/pull/11361) | 支持在预览标签页中连续步进查看多文件 Show Diff 链 |
| [#11255](https://github.com/l0ng-ai/openidea/pull/11255) | provided 依赖探测失败时保留已解析的运行时 classpath |
| [#11222](https://github.com/l0ng-ai/openidea/pull/11222) | 对旧版 .NET Framework 项目返回明确可操作的错误提示 |
| [#11196](https://github.com/l0ng-ai/openidea/pull/11196) | 暂停态的运行控制台执行 Clear All 后保持暂停 |
| [#11165](https://github.com/l0ng-ai/openidea/pull/11165) | 兼容 JDBC 表清单中 `TABLE_TYPE` 为 null 的情况 |
| [#11003](https://github.com/l0ng-ai/openidea/pull/11003) | 顶部插入新提交时保持 Git Log 滚动位置停留在顶部 |
| [#10712](https://github.com/l0ng-ai/openidea/pull/10712) | 支持解析本地化语言格式的 Tomcat 部署生命周期日志行 |
| [#10609](https://github.com/l0ng-ai/openidea/pull/10609) | 允许 ESLint 对其配置目录下的 HTML 文件执行检查与自动修复 |
| [#10569](https://github.com/l0ng-ai/openidea/pull/10569) | 并列关联的多个 Gradle 构建改由同一 `java-analyzer` 实例统一服务 |
| [#10529](https://github.com/l0ng-ai/openidea/pull/10529) | 当前聚焦输入关闭时将焦点自动移交至下一个标签页 |
| [#10271](https://github.com/l0ng-ai/openidea/pull/10271) | 滚动时将视口渲染覆盖范围扩展至最大滚轮步长之外 |
| [#10153](https://github.com/l0ng-ai/openidea/pull/10153) | 模型发现探测恢复会话被拒时回退到 `session/new` |
| [#10061](https://github.com/l0ng-ai/openidea/pull/10061) | 预留的发现会话失效消失时回退到 `session/new` |
| [#10029](https://github.com/l0ng-ai/openidea/pull/10029) | 跨 Windows 路径分隔符对已打开与最近项目列表去重 |
| [#9696](https://github.com/l0ng-ai/openidea/pull/9696) | Linux桌面模板移出oxfmt校验，免前端CI误挂 |
| [#9695](https://github.com/l0ng-ai/openidea/pull/9695) | 解除编辑器API加载期IPC调用，修复mock单测 |
| [#9686](https://github.com/l0ng-ai/openidea/pull/9686) | External Libraries 补齐 BOM 托管、传递与动态版本依赖的 Gradle 依赖展示（`#9684`） |
| [#9657](https://github.com/l0ng-ai/openidea/pull/9657) | 关闭模型发现ACP会话并标临时态，防止孤儿会话无限累积 |
| [#9644](https://github.com/l0ng-ai/openidea/pull/9644) | 复用Maven配置时同步勾选profile，避免打错包 |
| [#9627](https://github.com/l0ng-ai/openidea/pull/9627) | 插件资产被清理报404时自动刷新缓存索引，修复安装失败 |
| [#9554](https://github.com/l0ng-ai/openidea/pull/9554) | 补充剪贴板注释，明确DROPFILES仅Windows用 |
| [#9542](https://github.com/l0ng-ai/openidea/pull/9542) | Win剪贴板CF_HDROP转反斜杠，修复Xftp粘贴 |
| [#9527](https://github.com/l0ng-ai/openidea/pull/9527) | 远端分支删除后忽略旧跟踪配置，改名分支不再推向旧名 |
| [#9162](https://github.com/l0ng-ai/openidea/pull/9162) | 外部新建 C# 源文件时自动被分析器感知，不再要求手动重启分析服务 |
| [#9109](https://github.com/l0ng-ai/openidea/pull/9109) | 仅对 `mvnd` 传递 `-T1` 参数，不再传给原生 Maven，修复普通 `mvn` 重载崩溃（`#9099`） |
| [#9036](https://github.com/l0ng-ai/openidea/pull/9036) | Vue目录导入解析至index.vue，修复跳转定义 |
| [#8985](https://github.com/l0ng-ai/openidea/pull/8985) | 导航栏面包屑复用JVM元素图标，与项目树和标签页一致 |
| [#8919](https://github.com/l0ng-ai/openidea/pull/8919) | 快捷切换方案中Theme置顶，对齐IDEA按键习惯 |
| [#8752](https://github.com/l0ng-ai/openidea/pull/8752) | 修复GitHub胶囊永不过期缓存，PR状态实时刷新 |
| [#8657](https://github.com/l0ng-ai/openidea/pull/8657) | 防止全局快捷键劫持终端透传热键，保住新建终端标签 |
| [#8180](https://github.com/l0ng-ai/openidea/pull/8180) | 让 `<os>` 条件激活的 Maven profile 在界面正确显示激活态，且支持手动取消勾选 |
| [#8101](https://github.com/l0ng-ai/openidea/pull/8101) | 为 GitHub PR 变更文件树补上根节点，统一多目录 diff 层级展示 |

</details>

<details>
<summary>已合并 PR 索引 — HKUDS/Vibe-Trading（25）</summary>

| PR | 修了什么 |
|:-:|---|
| [#2632](https://github.com/HKUDS/Vibe-Trading/pull/2632) | fix(channels): keep allow_loopback literal-only and fail closed on empty resolution |
| [#2192](https://github.com/HKUDS/Vibe-Trading/pull/2192) | 给引自源文档的裸整数补齐来源标签，修复引用溯源漏标未带单位数字的问题 |
| [#2185](https://github.com/HKUDS/Vibe-Trading/pull/2185) | 放行折行表头下的百分比单元格，避免合法占比被误拦截 |
| [#2108](https://github.com/HKUDS/Vibe-Trading/pull/2108) | 百分点数值匹配裸声明，修复财报ROE与利润率变动被误删 |
| [#2086](https://github.com/HKUDS/Vibe-Trading/pull/2086) | 无后缀美股ETF与基金归入美股，修复行情查询口径错位 |
| [#2083](https://github.com/HKUDS/Vibe-Trading/pull/2083) | 适配AKShare外汇模块迁移，防外汇误走A股通道 |
| [#2082](https://github.com/HKUDS/Vibe-Trading/pull/2082) | 解码东财JSONP新闻并暴露降级索引，不再静默返回空列表 |
| [#2066](https://github.com/HKUDS/Vibe-Trading/pull/2066) | 模拟交易新增与 K 线周期解耦的订单生命周期状态机（第一阶段） |
| [#2060](https://github.com/HKUDS/Vibe-Trading/pull/2060) | 停止按钮联动取消Swarm任务并冻结卡片，不再继续转圈 |
| [#2059](https://github.com/HKUDS/Vibe-Trading/pull/2059) | 打通会话到Swarm取消链，点停后不再空烧Token |
| [#2058](https://github.com/HKUDS/Vibe-Trading/pull/2058) | 将文档正文数字纳入证据台账，避免PDF财报数据全被误删 |
| [#2054](https://github.com/HKUDS/Vibe-Trading/pull/2054) | 支持Robinhood MCP持仓读取与账户选择 |
| [#2043](https://github.com/HKUDS/Vibe-Trading/pull/2043) | 推理强度仅对官方kimi-k3.1生效并拦截非法值 |
| [#1933](https://github.com/HKUDS/Vibe-Trading/pull/1933) | 零方差相关性输出null而非0.0，避免误报组合分散效果 |
| [#1864](https://github.com/HKUDS/Vibe-Trading/pull/1864) | 回测引擎将 `BASE-USDT-PERP` 永续合约正确路由至加密市场，修复市场归类偏差 |
| [#1811](https://github.com/HKUDS/Vibe-Trading/pull/1811) | 按结算币种隔离统计交易日志的盈亏、回撤与分红，避免多币种组合混算 |
| [#1799](https://github.com/HKUDS/Vibe-Trading/pull/1799) | 无Tushare时估值回退免费Baostock防NaN |
| [#1733](https://github.com/HKUDS/Vibe-Trading/pull/1733) | 合并README中quantlib契约表四组重复行 |
| [#1725](https://github.com/HKUDS/Vibe-Trading/pull/1725) | 公共OHLCV契约校验接入各加载器测试，提前拦住字段漂移 |
| [#1708](https://github.com/HKUDS/Vibe-Trading/pull/1708) | 保持多轮运行间 system prompt 字节级稳定，避免每轮击穿 LLM 前缀缓存 |
| [#1678](https://github.com/HKUDS/Vibe-Trading/pull/1678) | 从loop.py抽离11个调优函数至独立tuning模块 |
| [#1675](https://github.com/HKUDS/Vibe-Trading/pull/1675) | 新增mStock只读券商注册配置，为账户与持仓读取打底 |
| [#1641](https://github.com/HKUDS/Vibe-Trading/pull/1641) | 抽离AgentLoop终态判定至run_outcome |
| [#1636](https://github.com/HKUDS/Vibe-Trading/pull/1636) | 从loop.py抽离220行工具结果逻辑至独立模块 |
| [#1285](https://github.com/HKUDS/Vibe-Trading/pull/1285) | 堵住类型、布尔与白名单绕过，确保实盘限额只收紧不放宽 |

</details>

<details>
<summary>已合并 PR 索引 — 其他仓库（39）</summary>

| 仓库 | PR | 修了什么 |
|---|:-:|---|
| [rust-anything](https://github.com/erkamyaman/rust-anything) | [#2859](https://github.com/erkamyaman/rust-anything/pull/2859) | include 文件明示的原值豁免运行时校验 |
| [rust-anything](https://github.com/erkamyaman/rust-anything) | [#2593](https://github.com/erkamyaman/rust-anything/pull/2593) | 拒绝生成列号倒退的 source map 映射 |
| [rust-anything](https://github.com/erkamyaman/rust-anything) | [#2592](https://github.com/erkamyaman/rust-anything/pull/2592) | 防止最大尺寸的引擎组件溢出缓冲区 |
| [rust-anything](https://github.com/erkamyaman/rust-anything) | [#2591](https://github.com/erkamyaman/rust-anything/pull/2591) | 拒绝畸形 chunked 响应体，不再录成脏数据 |
| [rust-anything](https://github.com/erkamyaman/rust-anything) | [#2404](https://github.com/erkamyaman/rust-anything/pull/2404) | 代码生成阶段保持仅打印 effects 绑定的 `after` 映射不可变 |
| [rust-anything](https://github.com/erkamyaman/rust-anything) | [#2267](https://github.com/erkamyaman/rust-anything/pull/2267) | doctor 输出点名过期的 `ANDROID_NDK_HOME` 路径，不再只报一句「不可用的 NDK」 |
| [rust-anything](https://github.com/erkamyaman/rust-anything) | [#2266](https://github.com/erkamyaman/rust-anything/pull/2266) | Codex TOML 多行解析错误压成单行，终端表格行恢复可读 |
| [cc-switch](https://github.com/farion1231/cc-switch) | [#11006](https://github.com/farion1231/cc-switch/pull/11006) | fix(codex): sync last configuration_update effort into top-level reasoning before stripping |
| [cc-switch](https://github.com/farion1231/cc-switch) | [#10933](https://github.com/farion1231/cc-switch/pull/10933) | 修复代理在带 encrypted_content 时丢弃明文推理内容的问题 |
| [cc-switch](https://github.com/farion1231/cc-switch) | [#10866](https://github.com/farion1231/cc-switch/pull/10866) | 从 per-agent SQLite 存储读取 openclaw 活跃会话 |
| [cc-switch](https://github.com/farion1231/cc-switch) | [#10699](https://github.com/farion1231/cc-switch/pull/10699) | 兼容 `omp` 全新安装时的空 flow providers 请求头 |
| [cc-switch](https://github.com/farion1231/cc-switch) | [#10650](https://github.com/farion1231/cc-switch/pull/10650) | 代理转发时避免将 Codex 时间提醒混入 system prompt |
| [safe-anything](https://github.com/erkamyaman/safe-anything) | [#619](https://github.com/erkamyaman/safe-anything/pull/619) | `--list-rules` 搭配未知 `--fail-on` 值直接报错，CI 手误不再静默通过 |
| [safe-anything](https://github.com/erkamyaman/safe-anything) | [#525](https://github.com/erkamyaman/safe-anything/pull/525) | `FastAPI(debug=True)` 与 `Starlette(debug=True)` 构造参数纳入 `code.debug-enabled` 检出 |
| [safe-anything](https://github.com/erkamyaman/safe-anything) | [#349](https://github.com/erkamyaman/safe-anything/pull/349) | 补全Flask两种DEBUG开关检测，不再漏报漏洞 |
| [safe-anything](https://github.com/erkamyaman/safe-anything) | [#348](https://github.com/erkamyaman/safe-anything/pull/348) | 未知MCP工具返JSON-RPC错误，不伪装工具输出 |
| [FreeHand](https://github.com/microsoft/FreeHand) | [#825](https://github.com/microsoft/FreeHand/pull/825) | 遇到 `invalid_prompt` 流式失败时不再重试 |
| [FreeHand](https://github.com/microsoft/FreeHand) | [#549](https://github.com/microsoft/FreeHand/pull/549) | Retry errors reported inside an Anthropic stream |
| [FreeHand](https://github.com/microsoft/FreeHand) | [#542](https://github.com/microsoft/FreeHand/pull/542) | fix(providers): retry an Anthropic stream that ends with zero events |
| [rea](https://github.com/morluto/rea) | [#21409](https://github.com/morluto/rea/pull/21409) | `--update` 拒绝应答中对 csv/tsv 降级为 json 建议 |
| [rea](https://github.com/morluto/rea) | [#15422](https://github.com/morluto/rea/pull/15422) | managed 边界校验接受 `inspect_native_exports` 证据，PE/ELF 覆盖不再误降级为不支持 |
| [rea](https://github.com/morluto/rea) | [#3023](https://github.com/morluto/rea/pull/3023) | 新增配置持久化Provider设置，CLI与MCP生效 |
| [langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | [#356](https://github.com/Misakago/langcore-live2d-studio/pull/356) | 解析 web 根相对资源路径，恢复哈希 webp 文件名 |
| [langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | [#247](https://github.com/Misakago/langcore-live2d-studio/pull/247) | agent driver 桥接对卡死与畸形输入容错 |
| [tear](https://github.com/anomalyco/tear) | [#350](https://github.com/anomalyco/tear/pull/350) | 错误失败中保留主机堆栈便于诊断 |
| [tear](https://github.com/anomalyco/tear) | [#184](https://github.com/anomalyco/tear/pull/184) | 属性测试失败库每次保存只做一次 store 层读写，并行运行不再互相覆盖 |
| [linger](https://github.com/simplexai-labs/linger) | [#1926](https://github.com/simplexai-labs/linger/pull/1926) | fix(composio): accept padded base64url when uploading large Gmail drafts |
| [linger](https://github.com/simplexai-labs/linger) | [#848](https://github.com/simplexai-labs/linger/pull/848) | 启动前校验所选Pi模型凭证，缺密钥时立即报错不再中途崩 |
| [iDroid](https://github.com/tiann/iDroid) | [#3874](https://github.com/tiann/iDroid/pull/3874) | 保持数位板设备走手写笔（stylus）输入路径 |
| [iDroid](https://github.com/tiann/iDroid) | [#1138](https://github.com/tiann/iDroid/pull/1138) | 内核支持响应 `thread_get_state` flavor 17（`ARM_NEON_STATE64`） |
| [bowel](https://github.com/21stware/bowel) | [#461](https://github.com/21stware/bowel/pull/461) | 修正Linux代理文档，改按gsettings后端判断 |
| [bob](https://github.com/Bndrwe/bob) | [#346](https://github.com/Bndrwe/bob/pull/346) | glb_shapes: match parts by name when glb_uv split one differently |
| [pinky](https://github.com/DIYgod/pinky) | [#284](https://github.com/DIYgod/pinky/pull/284) | 断链前先关无障碍，修复iPhone息屏CPU飙90% |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | [#592](https://github.com/OpenMontageInc/OpenMontage/pull/592) | 去掉videoSrc前缀，修复Remotion渲染报错 |
| [humanoit](https://github.com/azakhary/humanoit) | [#75](https://github.com/azakhary/humanoit/pull/75) | 服装烘焙失败时向助手报告求解器原因 |
| [sleepytoken](https://github.com/erkamyaman/sleepytoken) | [#534](https://github.com/erkamyaman/sleepytoken/pull/534) | 输出目录缺失时明确提示尚未运行过夜间任务 |
| [phonebox](https://github.com/ersinkoc/phonebox) | [#2252](https://github.com/ersinkoc/phonebox/pull/2252) | 企业账户月消费上限按配额展示 |
| [java-analyzer](https://github.com/l0ng-ai/java-analyzer) | [#835](https://github.com/l0ng-ai/java-analyzer/pull/835) | 生成访问器时遵循 JavaBeans 命名 |
| [bla](https://github.com/qybaihe/bla) | [#532](https://github.com/qybaihe/bla/pull/532) | 插件skill路径改./开头，修复Claude安装校验 |

</details>
<!-- merged-blocks:end --><details>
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
      <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Jackzigen&theme=github_dark" />
      <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Jackzigen&theme=default" alt="提交语言分布" />
    </picture>
  </a>
  <a href="https://github.com/Jackzigen">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=Jackzigen&theme=github-dark-blue&hide_border=true" />
      <img height="165" src="https://streak-stats.demolab.com/?user=Jackzigen&theme=default&hide_border=true" alt="连续贡献记录" />
    </picture>
  </a>
</p>
