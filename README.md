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

**AI-Agent Engineer** (Python/FastAPI · Swift) | **12 Yrs iOS** (helped ship 10M+ user apps) | **13-Agent Prod Pipeline** | **2 Solo App Store Apps** | **OSS Contributor** | **Open to Remote Contracts**

I build production AI-agent systems and full-stack AI apps — from Python/FastAPI backends and multi-agent pipelines to native SwiftUI apps live on both the CN and US App Stores. Alongside solo products, I write open-source verification tools for AI-assisted coding and contribute fixes across Python, Go, Rust, TypeScript, and Swift.

Before AI agents, I spent 12 years shipping production iOS apps — including teams behind fitness and fintech products with tens of millions of users. Now I combine that mobile shipping discipline (StoreKit/IAP, performance, App Store review) with Python backends and agent pipelines to ship solo products end to end.

📍 Shenzhen, China (UTC+8, flexible US/EU overlap) · **Available for remote contracts** (AI agents · Python/FastAPI · iOS) · [zigenhan@gmail.com](mailto:zigenhan@gmail.com)

---

## Open-source contributions

<!-- merged-bullet:begin -->
- **Open-source contributions:** ongoing work in **openidea** and **orca**, a two-month stretch in **Vibe-Trading**, targeted fixes across **rust-anything**, **cc-switch**, **safe-anything**, **FreeHand**, and **rea**, and several other repositories — 190 PRs merged so far, all indexed below.
<!-- merged-bullet:end -->

I contribute to codebases in domains I actively work in and tools I rely on every day. Because I build stock-research agents myself, I spent two months inside `Vibe-Trading` (HKUDS), working through issues across its data pipeline, backtest engine, and agent runtime in close iteration with the maintainers. Most other patches follow the same pattern: friction in my daily dev tools, or an iOS bug I can't walk past.

| Repo | Status | What the PRs cover |
|---|---|---|
| [openidea](https://github.com/l0ng-ai/openidea) (l0ng-ai) | Active · PR log below | Rust/Tauri IDE: Maven & Gradle builds, Java/Kotlin/Vue/Svelte/C#/.NET fixes, plugins, ACP discovery, VCS, editor/console, clipboard, CI |
| [orca](https://github.com/stablyai/orca) (stablyai) | Active · PR log below | CLI flag-guard family (recovery/wait-submit/direction), NFC/NFD inbox search, worktree cross-host lineage, Gitea pagination, GitLab encoding, agent hooks, UTF-16 safety, Claude/Codex bot & editor fixes |
| [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) (HKUDS) | Merged (2 months) · PR log below | Data loaders, backtest & paper-trade engine, agent runtime, grounding & eval fixes |
| [cc-switch](https://github.com/farion1231/cc-switch) (farion1231) | Merged ([#10699](https://github.com/farion1231/cc-switch/pull/10699), [#10650](https://github.com/farion1231/cc-switch/pull/10650), [#10866](https://github.com/farion1231/cc-switch/pull/10866)) | Kept Codex time reminders out of the system prompt; accepted `omp` fresh-install empty flow providers header; read live sessions from the per-agent SQLite store |
| [rea](https://github.com/morluto/rea) (morluto) | Merged ([#3023](https://github.com/morluto/rea/pull/3023), [#15422](https://github.com/morluto/rea/pull/15422), [#21409](https://github.com/morluto/rea/pull/21409)) | Persisted provider settings in `~/.config/rea/rea.json` across CLI and MCP runs; accepted `inspect_native_exports` evidence in managed boundary checks; degraded csv/tsv to json in the `--update` refusal answer |
| [iDroid](https://github.com/tiann/iDroid) (tiann) | Merged ([#3874](https://github.com/tiann/iDroid/pull/3874), [#1138](https://github.com/tiann/iDroid/pull/1138)) | Kept pen tablets on the stylus input path; answered `thread_get_state` flavor 17 (`ARM_NEON_STATE64`) in kernel |
| [FreeHand](https://github.com/microsoft/FreeHand) (Microsoft) | Merged ([#825](https://github.com/microsoft/FreeHand/pull/825)) | Stopped retrying `invalid_prompt` stream failures |
| [sleepytoken](https://github.com/erkamyaman/sleepytoken) (erkamyaman) | Merged ([#534](https://github.com/erkamyaman/sleepytoken/pull/534)) | Reported that no night has run yet when the output folder is missing |
| [pinky](https://github.com/DIYgod/pinky) (DIYgod) | Merged ([#284](https://github.com/DIYgod/pinky/pull/284)) | Fixed an iOS accessibility session leak pegging home-screen CPU at 90% (`Closes #283`) |
| [bowel](https://github.com/21stware/bowel) (21stware) | Merged ([#461](https://github.com/21stware/bowel/pull/461)) | Clarified Linux system-proxy docs to match `gsettings` backend detection (`Closes #458`) |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) (OpenMontageInc) | Merged ([#592](https://github.com/OpenMontageInc/OpenMontage/pull/592)) | Fixed `videoSrc` `public/` prefix bug breaking Remotion talking-head caption renders (`Fixes #570`) |
| [gemini-cli](https://github.com/google-gemini/gemini-cli) (Google) | In review ([#30726](https://github.com/google-gemini/gemini-cli/pull/30726)) | Sweep orphaned `projects.json` tmp files on init |

Not every contribution merges: the `gemini-cli` fix above and a patch for `freefall` are still waiting on review, and my work in `magpie` stopped at root-cause writeups rather than patches. <!-- merged-elsewhere:begin -->
Additional merged fixes across other repositories—including `rust-anything`, `safe-anything`, `langcore-live2d-studio`, and `tear`, plus several one-off patches—are listed in the final collapsible section below.
<!-- merged-elsewhere:end -->

<!-- merged-blocks:begin -->
<details>
<summary>Merged PR log — stablyai/orca (76)</summary>

| PR | What I fixed |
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
| [#80165](https://github.com/stablyai/orca/pull/80165) | Kept the saved Google account visible in the Antigravity menu even when chats bill a Gemini API key |
| [#79795](https://github.com/stablyai/orca/pull/79795) | Made bot group chats open at the newest message and stick to the end instead of stopping partway up history |
| [#79761](https://github.com/stablyai/orca/pull/79761) | Restored the Open-as picker in the pop-out menu so the Agent Dashboard can switch back to in-window |
| [#79647](https://github.com/stablyai/orca/pull/79647) | Stopped checkpoint commits from carrying a stranger's email so GitHub no longer credits the wrong account |
| [#79546](https://github.com/stablyai/orca/pull/79546) | fix(repos): move saved chats to a project re-added after a rename |
| [#79528](https://github.com/stablyai/orca/pull/79528) | Re-asks Git when a worktree listing comes back truncated so Windows deletions finish instead of leaving ghost entries |
| [#79437](https://github.com/stablyai/orca/pull/79437) | Registered the Gitea URL resolver at orcad startup so WSL/SSH hosts finally use the saved server address |
| [#79425](https://github.com/stablyai/orca/pull/79425) | Keeps an already-arrived Keychain answer when the event loop stalls past the 3-second timeout instead of failing sign-in |
| [#79382](https://github.com/stablyai/orca/pull/79382) | fix(terminal): send a worker brief after a permission signal has settled |
| [#77754](https://github.com/stablyai/orca/pull/77754) | Used natural Japanese for "anyway" and window prompts |
| [#77620](https://github.com/stablyai/orca/pull/77620) | Let worker-release clear a kept-open worker whose process already exited |
| [#77450](https://github.com/stablyai/orca/pull/77450) | Read the Antigravity workspace usage-limit notice as a usage limit |
| [#77445](https://github.com/stablyai/orca/pull/77445) | Closed superseded usage-limited runs of mixed-trigger automations |
| [#76914](https://github.com/stablyai/orca/pull/76914) | Started or cleared a macOS terminal service that launchd never ran |
| [#76855](https://github.com/stablyai/orca/pull/76855) | Stopped a closing streamed browser tab from quitting the app |
| [#76507](https://github.com/stablyai/orca/pull/76507) | Said why Copilot usage is cached when `gh` cannot refresh it |
| [#76352](https://github.com/stablyai/orca/pull/76352) | Showed self-closing HTML tags like `<div />` as text instead of dropping them |
| [#76338](https://github.com/stablyai/orca/pull/76338) | Listed files written by OMP's write tool in diffs and the Changed files panel |
| [#76129](https://github.com/stablyai/orca/pull/76129) | Listed manual-only linked skills after auto skills in the fallback index |
| [#75587](https://github.com/stablyai/orca/pull/75587) | Waited for agents before the `--effort` launch preflight |
| [#75260](https://github.com/stablyai/orca/pull/75260) | Hid Linked accounts while this host has bots off |
| [#74866](https://github.com/stablyai/orca/pull/74866) | Marked unreadable viewed images as "Preview unavailable" so deleted files stop looking like a still-loading row |
| [#74518](https://github.com/stablyai/orca/pull/74518) | Listed open peer questions in side-chat handover notices so Home Chat sees the pending work |
| [#74380](https://github.com/stablyai/orca/pull/74380) | Left `--plugin-dir` out of `claude auth login` invocations |
| [#74166](https://github.com/stablyai/orca/pull/74166) | fix(project-setup): stop imported folders from showing as forks of themselves |
| [#73420](https://github.com/stablyai/orca/pull/73420) | Named each room turn's prompt after its thread title |
| [#73289](https://github.com/stablyai/orca/pull/73289) | Passed the calling session ID to a Codex bot's own stdio servers |
| [#71852](https://github.com/stablyai/orca/pull/71852) | Dropped the inherited OAuth token from pinned account launches |
| [#70422](https://github.com/stablyai/orca/pull/70422) | Preserved open-at-line behavior in Cursor when installed as an extension |
| [#70102](https://github.com/stablyai/orca/pull/70102) | fix(gitea): keep scanning PR pages past a server-capped page size |
| [#69936](https://github.com/stablyai/orca/pull/69936) | Translated known effort levels in Agents settings regardless of app language |
| [#69542](https://github.com/stablyai/orca/pull/69542) | fix(cli): reject --setup when automations create targets a --bot |
| [#69473](https://github.com/stablyai/orca/pull/69473) | Classified local binary files before hitting the editor's 50 MB text gate |
| [#69211](https://github.com/stablyai/orca/pull/69211) | Named work items by identity when the title contains no ASCII characters |
| [#69187](https://github.com/stablyai/orca/pull/69187) | Listed Ruby operator and setter methods in Go to Symbol |
| [#68761](https://github.com/stablyai/orca/pull/68761) | Honored editable/deletable cell metadata in the ipynb editor, blocking edits on locked cells while keeping them readable |
| [#68678](https://github.com/stablyai/orca/pull/68678) | Treated a stack of marker-only lines as a quiet bot result |
| [#68297](https://github.com/stablyai/orca/pull/68297) | fix(jira): match attachment names across Unicode spellings (NFC/NFD) |
| [#67961](https://github.com/stablyai/orca/pull/67961) | fix(orchestration): reject a blank --retry-of instead of silently starting a new task |
| [#67295](https://github.com/stablyai/orca/pull/67295) | Read who asked each Tidy-up turn from the provider's records so memory updates see both sides |
| [#65774](https://github.com/stablyai/orca/pull/65774) | Matched macOS NFC/NFD byte spellings in the run-target picker so accented paths stop vanishing |
| [#65715](https://github.com/stablyai/orca/pull/65715) | Sent `ESC d` for Ctrl+Delete in Claude Code panes so it deletes the next word, not one char |
| [#64703](https://github.com/stablyai/orca/pull/64703) | Normalized Unicode forms in Activity inbox search so NFC queries match macOS NFD worktree names |
| [#64300](https://github.com/stablyai/orca/pull/64300) | Rejected empty target flags on `orchestration send` so unset shell variables stop misrouting messages |
| [#64250](https://github.com/stablyai/orca/pull/64250) | Rejected blank `--prompt` values on `agent launch` so empty variables stop starting idle agents |
| [#63510](https://github.com/stablyai/orca/pull/63510) | Kept user file symlinks out of the codex startup unshare pass so linked configs aren't clobbered |
| [#63028](https://github.com/stablyai/orca/pull/63028) | Routed Linear GraphQL and OAuth refresh through the proxy-aware HTTP client |
| [#62964](https://github.com/stablyai/orca/pull/62964) | Surfaced opencode relay credit exhaustion as a provider failure instead of falsely prompting the user to sign in |
| [#61897](https://github.com/stablyai/orca/pull/61897) | Made the 2000-unit formatter stderr cap UTF-16 surrogate-safe so emoji/CJK output stops crashing truncation |
| [#61886](https://github.com/stablyai/orca/pull/61886) | Skipped redundant `chmod` on unchanged hook scripts so reinstalls stop bumping file-integrity timestamps |

</details>

<details>
<summary>Merged PR log — l0ng-ai/openidea (50)</summary>

| PR | What I fixed |
|:-:|---|
| [#15909](https://github.com/l0ng-ai/openidea/pull/15909) | fix(agents): keep subagent chip dividers inside their rows on phones |
| [#13820](https://github.com/l0ng-ai/openidea/pull/13820) | fix(spell): check only the contents of string literals, not prefix or quotes |
| [#13259](https://github.com/l0ng-ai/openidea/pull/13259) | Made rendered {@link} targets clickable so doc comments jump straight to the named declaration |
| [#12682](https://github.com/l0ng-ai/openidea/pull/12682) | Repaints carriage-return progress lines even when the overwrite is the same length, fixing stuck console output |
| [#12223](https://github.com/l0ng-ai/openidea/pull/12223) | Stopped classified dependency declarations from pulling whole reactor class directories |
| [#12107](https://github.com/l0ng-ai/openidea/pull/12107) | Stepped line-end annotations past text a fold keeps visible |
| [#12088](https://github.com/l0ng-ai/openidea/pull/12088) | Debugged an edited single-file C/C++ build command exactly as written |
| [#12052](https://github.com/l0ng-ai/openidea/pull/12052) | Denied permission requests that hidden tasks get stuck on |
| [#12047](https://github.com/l0ng-ai/openidea/pull/12047) | Named the project kind in unsupported file transfer errors |
| [#12034](https://github.com/l0ng-ai/openidea/pull/12034) | Ran a script picked on a schema node inside that schema |
| [#11990](https://github.com/l0ng-ai/openidea/pull/11990) | Kept error balloons popping when a notification group is muted (`#11984`) |
| [#11804](https://github.com/l0ng-ai/openidea/pull/11804) | Scrolled the Branches pane horizontally instead of clipping repository names |
| [#11749](https://github.com/l0ng-ai/openidea/pull/11749) | Stopped a case-mismatched direnv unset from dropping the variable |
| [#11738](https://github.com/l0ng-ai/openidea/pull/11738) | Resolved `${settings.localRepository}` in the Surefire argLine |
| [#11515](https://github.com/l0ng-ai/openidea/pull/11515) | Kept log-level coloring off console lines the program had already styled |
| [#11398](https://github.com/l0ng-ai/openidea/pull/11398) | Kept the full Svelte component tag name intact in the custom tag colorer |
| [#11386](https://github.com/l0ng-ai/openidea/pull/11386) | Kept the Kotlin bridge silent when `jdtls` is not serving the project |
| [#11368](https://github.com/l0ng-ai/openidea/pull/11368) | Wrapped Git Log changed files in a root node showing the total count |
| [#11361](https://github.com/l0ng-ai/openidea/pull/11361) | Enabled stepping through multi-file Show Diff chains inside the preview tab |
| [#11255](https://github.com/l0ng-ai/openidea/pull/11255) | Preserved the resolved runtime classpath when the provided-scope probe fails |
| [#11222](https://github.com/l0ng-ai/openidea/pull/11222) | Rejected legacy .NET Framework projects with an actionable error message |
| [#11196](https://github.com/l0ng-ai/openidea/pull/11196) | Kept a paused run console paused after invoking Clear All |
| [#11165](https://github.com/l0ng-ai/openidea/pull/11165) | Handled null `TABLE_TYPE` values safely in JDBC table listings |
| [#11003](https://github.com/l0ng-ai/openidea/pull/11003) | Kept the Git Log scroll position pinned to the top when a new commit is prepended |
| [#10712](https://github.com/l0ng-ai/openidea/pull/10712) | Parsed localized Tomcat deployment lifecycle log lines |
| [#10609](https://github.com/l0ng-ai/openidea/pull/10609) | Allowed ESLint to lint and fix HTML files located under an ESLint config |
| [#10569](https://github.com/l0ng-ai/openidea/pull/10569) | Served side-by-side linked Gradle builds from a single `java-analyzer` instance |
| [#10529](https://github.com/l0ng-ai/openidea/pull/10529) | Handed focus to the next tab when a focused editor input closes |
| [#10271](https://github.com/l0ng-ai/openidea/pull/10271) | Extended viewport coverage past the largest scroll-wheel step during scrolling |
| [#10153](https://github.com/l0ng-ai/openidea/pull/10153) | Fell back to `session/new` when a discovery probe resume request is rejected |
| [#10061](https://github.com/l0ng-ai/openidea/pull/10061) | Fell back to `session/new` when the reserved discovery session no longer exists |
| [#10029](https://github.com/l0ng-ai/openidea/pull/10029) | Deduplicated open and recent project entries across Windows path separators |
| [#9696](https://github.com/l0ng-ai/openidea/pull/9696) | Exempted the Linux `.desktop` Handlebars template from `oxfmt` so Frontend CI stops failing early |
| [#9695](https://github.com/l0ng-ai/openidea/pull/9695) | Stopped static editor API imports from calling IPC at load time so mocked tests collect |
| [#9686](https://github.com/l0ng-ai/openidea/pull/9686) | Listed BOM-managed, transitive, and dynamic-version Gradle deps in External Libraries (`#9684`) |
| [#9657](https://github.com/l0ng-ai/openidea/pull/9657) | Closed ACP model-discovery sessions and marked them ephemeral so persisting agents stop leaking sessions |
| [#9644](https://github.com/l0ng-ai/openidea/pull/9644) | Applied checked Maven tool-window profiles to reused run configs so builds target the selected profile |
| [#9627](https://github.com/l0ng-ai/openidea/pull/9627) | Refreshed the cached marketplace index on pruned-asset 404s so plugin installs recover automatically |
| [#9554](https://github.com/l0ng-ai/openidea/pull/9554) | Documented that Windows `set_files` is the sole consumer of the clipboard `DROPFILES` encoder |
| [#9542](https://github.com/l0ng-ai/openidea/pull/9542) | Normalized Windows `CF_HDROP` clipboard paths to backslashes so strict Win32 apps like Xftp paste |
| [#9527](https://github.com/l0ng-ai/openidea/pull/9527) | Ignored stale upstream tracking after remote deletion so pushing a renamed branch uses its name |
| [#9162](https://github.com/l0ng-ai/openidea/pull/9162) | Picked up externally created C# source files in the analyzer without requiring a restart |
| [#9109](https://github.com/l0ng-ai/openidea/pull/9109) | Stopped passing `mvnd`-only `-T1` to plain Maven builds so standard `mvn` reloads stop crashing (`#9099`) |
| [#9036](https://github.com/l0ng-ai/openidea/pull/9036) | Resolved directory Vue imports to `index.vue` so Go to Definition matches Vite and webpack |
| [#8985](https://github.com/l0ng-ai/openidea/pull/8985) | Used JVM element presentations in navigation breadcrumbs so Java crumbs show class and interface icons |
| [#8919](https://github.com/l0ng-ai/openidea/pull/8919) | Moved Theme to item 1 in Quick Switch Scheme to match IntelliJ IDEA muscle memory |
| [#8752](https://github.com/l0ng-ai/openidea/pull/8752) | Expired cached GitHub pill metadata so PR icons refresh when drafts become ready or merge |
| [#8657](https://github.com/l0ng-ai/openidea/pull/8657) | Prevented global user bindings from hijacking passed-through terminal shortcuts like New Terminal Tab |
| [#8180](https://github.com/l0ng-ai/openidea/pull/8180) | Made `<os>`-activated Maven profiles show as active in the UI and actually toggle off when disabled |
| [#8101](https://github.com/l0ng-ai/openidea/pull/8101) | Added a root node to the GitHub pull request changes tree so multi-directory diffs group cleanly |

</details>

<details>
<summary>Merged PR log — HKUDS/Vibe-Trading (25)</summary>

| PR | What I fixed |
|:-:|---|
| [#2632](https://github.com/HKUDS/Vibe-Trading/pull/2632) | fix(channels): keep allow_loopback literal-only and fail closed on empty resolution |
| [#2192](https://github.com/HKUDS/Vibe-Trading/pull/2192) | Quoted bare integers pulled from read documents with source labels so grounding stops dropping unlabelled numbers |
| [#2185](https://github.com/HKUDS/Vibe-Trading/pull/2185) | Released wrapped multi-line percentage headers so valid percent cells stop getting redacted as amounts |
| [#2108](https://github.com/HKUDS/Vibe-Trading/pull/2108) | Matched percentage-point figures to bare declarations so CN margin and ROE moves stop getting redacted |
| [#2086](https://github.com/HKUDS/Vibe-Trading/pull/2086) | Resolved bare US ETFs and funds as US listings so market-data lookups stop mismatching |
| [#2083](https://github.com/HKUDS/Vibe-Trading/pull/2083) | Updated AKShare 1.20 forex import path so forex pairs stop falling into A-share loaders |
| [#2082](https://github.com/HKUDS/Vibe-Trading/pull/2082) | Decoded Eastmoney JSONP news envelopes and surfaced degraded indexes instead of returning empty lists |
| [#2066](https://github.com/HKUDS/Vibe-Trading/pull/2066) | Built phase 1 of a bar-agnostic order lifecycle state machine for paper trading |
| [#2060](https://github.com/HKUDS/Vibe-Trading/pull/2060) | Wired the chat stop button to cancel active swarm runs and freeze the spinning card |
| [#2059](https://github.com/HKUDS/Vibe-Trading/pull/2059) | Propagated session cancellation into SwarmTool and SwarmRuntime so stopped runs stop burning tokens |
| [#2058](https://github.com/HKUDS/Vibe-Trading/pull/2058) | Ingested numbers from `read_document` prose into the ledger so PDF figures stop getting redacted |
| [#2054](https://github.com/HKUDS/Vibe-Trading/pull/2054) | Added Robinhood MCP portfolio reads with account selection aligned to the live tool schema |
| [#2043](https://github.com/HKUDS/Vibe-Trading/pull/2043) | Scoped Moonshot `reasoning_effort` to official `kimi-k3.1` hosts and rejected invalid values before API 400s |
| [#1933](https://github.com/HKUDS/Vibe-Trading/pull/1933) | Published undefined zero-variance correlations as null instead of 0.0 so portfolios stop faking diversification |
| [#1864](https://github.com/HKUDS/Vibe-Trading/pull/1864) | Routed `BASE-USDT-PERP` perpetual contracts to the crypto market in backtests instead of misclassifying the venue |
| [#1811](https://github.com/HKUDS/Vibe-Trading/pull/1811) | Pooled journal PnL, drawdown, and dividends per settlement currency so multi-currency accounts stop mixing currencies |
| [#1799](https://github.com/HKUDS/Vibe-Trading/pull/1799) | Added a free Baostock fallback for valuation fields so missing Tushare tokens avoid all-NaN panels |
| [#1733](https://github.com/HKUDS/Vibe-Trading/pull/1733) | Merged four duplicate rows in the README quantlib contract table without losing contract details |
| [#1725](https://github.com/HKUDS/Vibe-Trading/pull/1725) | Extracted shared OHLCV schema assertions into loader test suites so column drift fails early |
| [#1708](https://github.com/HKUDS/Vibe-Trading/pull/1708) | Kept the system prompt byte-stable across runs so LLM prefix caching stops busting every turn |
| [#1678](https://github.com/HKUDS/Vibe-Trading/pull/1678) | Extracted 11 loop tuning getters from `loop.py` into a dedicated `tuning` module unchanged |
| [#1675](https://github.com/HKUDS/Vibe-Trading/pull/1675) | Added the built-in mStock read-only broker profile to the connector registry for account reads |
| [#1641](https://github.com/HKUDS/Vibe-Trading/pull/1641) | Extracted terminal-status resolution and result assembly from `AgentLoop` into a pure `run_outcome` module |
| [#1636](https://github.com/HKUDS/Vibe-Trading/pull/1636) | Extracted 220 lines of tool-result helpers from `loop.py` into `tool_results` with no behavior change |
| [#1285](https://github.com/HKUDS/Vibe-Trading/pull/1285) | Closed type-confusion, bool, and whitelist bypasses so live mandate adjustments only narrow risk |

</details>

<details>
<summary>Merged PR log — other repositories (39)</summary>

| Repo | PR | What I fixed |
|---|:-:|---|
| [rust-anything](https://github.com/erkamyaman/rust-anything) | [#2859](https://github.com/erkamyaman/rust-anything/pull/2859) | Exempted values an included file holds that the original's source spells out from the runtime check |
| [rust-anything](https://github.com/erkamyaman/rust-anything) | [#2593](https://github.com/erkamyaman/rust-anything/pull/2593) | Refused source-map mappings whose generated columns move backwards |
| [rust-anything](https://github.com/erkamyaman/rust-anything) | [#2592](https://github.com/erkamyaman/rust-anything/pull/2592) | Stopped a maximum-sized engine component from overflowing its buffer |
| [rust-anything](https://github.com/erkamyaman/rust-anything) | [#2591](https://github.com/erkamyaman/rust-anything/pull/2591) | Refused malformed chunked bodies instead of recording corrupted data |
| [rust-anything](https://github.com/erkamyaman/rust-anything) | [#2404](https://github.com/erkamyaman/rust-anything/pull/2404) | Kept a print-only effects binding's `after` map immutable during codegen |
| [rust-anything](https://github.com/erkamyaman/rust-anything) | [#2267](https://github.com/erkamyaman/rust-anything/pull/2267) | Named the stale `ANDROID_NDK_HOME` path in doctor output instead of a bare "not a usable NDK" line |
| [rust-anything](https://github.com/erkamyaman/rust-anything) | [#2266](https://github.com/erkamyaman/rust-anything/pull/2266) | Flattened multi-line Codex TOML parse errors onto one line so terminal rows stay readable |
| [cc-switch](https://github.com/farion1231/cc-switch) | [#11006](https://github.com/farion1231/cc-switch/pull/11006) | fix(codex): sync last configuration_update effort into top-level reasoning before stripping |
| [cc-switch](https://github.com/farion1231/cc-switch) | [#10933](https://github.com/farion1231/cc-switch/pull/10933) | Stopped the openai_responses proxy route from dropping plaintext reasoning content when encrypted_content is present |
| [cc-switch](https://github.com/farion1231/cc-switch) | [#10866](https://github.com/farion1231/cc-switch/pull/10866) | Read live openclaw sessions from the per-agent SQLite store |
| [cc-switch](https://github.com/farion1231/cc-switch) | [#10699](https://github.com/farion1231/cc-switch/pull/10699) | Accepted `omp`'s fresh-install empty flow providers header |
| [cc-switch](https://github.com/farion1231/cc-switch) | [#10650](https://github.com/farion1231/cc-switch/pull/10650) | Kept Codex time reminders out of the system prompt in proxy requests |
| [safe-anything](https://github.com/erkamyaman/safe-anything) | [#619](https://github.com/erkamyaman/safe-anything/pull/619) | Refused an unknown `--fail-on` value on `--list-rules` so a CI typo stops passing silently |
| [safe-anything](https://github.com/erkamyaman/safe-anything) | [#525](https://github.com/erkamyaman/safe-anything/pull/525) | Reported `FastAPI(debug=True)` and `Starlette(debug=True)` constructor switches as `code.debug-enabled` |
| [safe-anything](https://github.com/erkamyaman/safe-anything) | [#349](https://github.com/erkamyaman/safe-anything/pull/349) | Detected Flask `app.debug` and `app.config` DEBUG flags so unsafe debuggers stop slipping past scans |
| [safe-anything](https://github.com/erkamyaman/safe-anything) | [#348](https://github.com/erkamyaman/safe-anything/pull/348) | Returned JSON-RPC `-32602` for unknown MCP tools instead of wrapping protocol errors as tool output |
| [FreeHand](https://github.com/microsoft/FreeHand) | [#825](https://github.com/microsoft/FreeHand/pull/825) | Stopped retrying `invalid_prompt` stream failures |
| [FreeHand](https://github.com/microsoft/FreeHand) | [#549](https://github.com/microsoft/FreeHand/pull/549) | Retry errors reported inside an Anthropic stream |
| [FreeHand](https://github.com/microsoft/FreeHand) | [#542](https://github.com/microsoft/FreeHand/pull/542) | fix(providers): retry an Anthropic stream that ends with zero events |
| [rea](https://github.com/morluto/rea) | [#21409](https://github.com/morluto/rea/pull/21409) | Degraded csv/tsv to json in the `--update` refusal answer |
| [rea](https://github.com/morluto/rea) | [#15422](https://github.com/morluto/rea/pull/15422) | Accepted `inspect_native_exports` Evidence in managed boundary checks so PE/ELF coverage stops degrading to unsupported |
| [rea](https://github.com/morluto/rea) | [#3023](https://github.com/morluto/rea/pull/3023) | Persisted provider settings in `~/.config/rea/rea.json` across CLI and MCP runs with env precedence |
| [langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | [#356](https://github.com/Misakago/langcore-live2d-studio/pull/356) | Resolved web-root-relative asset paths and restored hashed webp names |
| [langcore-live2d-studio](https://github.com/Misakago/langcore-live2d-studio) | [#247](https://github.com/Misakago/langcore-live2d-studio/pull/247) | Made the agent driver bridge resilient to stalls and malformed input |
| [tear](https://github.com/anomalyco/tear) | [#350](https://github.com/anomalyco/tear/pull/350) | Kept the host stack in error failures for easier diagnosis |
| [tear](https://github.com/anomalyco/tear) | [#184](https://github.com/anomalyco/tear/pull/184) | Read and wrote the property-testing failure db under one store-side call per save so parallel runs stop clobbering it |
| [linger](https://github.com/simplexai-labs/linger) | [#1926](https://github.com/simplexai-labs/linger/pull/1926) | fix(composio): accept padded base64url when uploading large Gmail drafts |
| [linger](https://github.com/simplexai-labs/linger) | [#848](https://github.com/simplexai-labs/linger/pull/848) | Added a pre-launch auth check for the selected Pi model so missing keys fail immediately |
| [iDroid](https://github.com/tiann/iDroid) | [#3874](https://github.com/tiann/iDroid/pull/3874) | Kept pen tablets on the stylus input path |
| [iDroid](https://github.com/tiann/iDroid) | [#1138](https://github.com/tiann/iDroid/pull/1138) | Answered `thread_get_state` flavor 17 (`ARM_NEON_STATE64`) in the kernel |
| [bowel](https://github.com/21stware/bowel) | [#461](https://github.com/21stware/bowel/pull/461) | Clarified Linux system-proxy docs to reflect `gsettings` backend detection instead of desktop-name exclusions |
| [bob](https://github.com/Bndrwe/bob) | [#346](https://github.com/Bndrwe/bob/pull/346) | glb_shapes: match parts by name when glb_uv split one differently |
| [pinky](https://github.com/DIYgod/pinky) | [#284](https://github.com/DIYgod/pinky/pull/284) | Delivered accessibility-off before dropping the iOS tunnel so idle phones stop pinning CPU at 90% |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | [#592](https://github.com/OpenMontageInc/OpenMontage/pull/592) | Dropped the `public/` prefix from `videoSrc` so Remotion talking-head caption renders stop throwing TypeError |
| [humanoit](https://github.com/azakhary/humanoit) | [#75](https://github.com/azakhary/humanoit/pull/75) | Reported the solver reason for failed garment bakes to assistants |
| [sleepytoken](https://github.com/erkamyaman/sleepytoken) | [#534](https://github.com/erkamyaman/sleepytoken/pull/534) | Reported that no night has run yet when the output folder is missing |
| [phonebox](https://github.com/ersinkoc/phonebox) | [#2252](https://github.com/ersinkoc/phonebox/pull/2252) | Showed an Enterprise account's monthly spend limit as quota |
| [java-analyzer](https://github.com/l0ng-ai/java-analyzer) | [#835](https://github.com/l0ng-ai/java-analyzer/pull/835) | Followed JavaBeans naming when generating accessors |
| [bla](https://github.com/qybaihe/bla) | [#532](https://github.com/qybaihe/bla/pull/532) | Changed the plugin skill path to `./` so Claude Code installs pass manifest validation |

</details>
<!-- merged-blocks:end --><details>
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

## Gumroad products

Production-ready kits and playbooks on [Gumroad](https://zigentron.gumroad.com):

- [SwiftUI Backend Launch Kit](https://zigentron.gumroad.com/l/kaldzp) — $39
- [Evidence Web Archive Kit](https://zigentron.gumroad.com/l/bfxtrx) — $29
- [Self-Hosted Uptime Monitor Kit](https://zigentron.gumroad.com/l/bifqge) — $19
- [LLM Gateway Deploy Kit](https://zigentron.gumroad.com/l/cnaclz) — $29
- [Invoice OCR Extraction Kit](https://zigentron.gumroad.com/l/gqwckx) — $29
- [Docling Production Deploy Kit](https://zigentron.gumroad.com/l/xlhrkt) — $29
- [API Load Test Playbook Kit](https://zigentron.gumroad.com/l/vkxgz) — $39
- [Product Photo Background Kit](https://zigentron.gumroad.com/l/dhwmss) — $39
- [Docs-to-Markdown Batch Kit](https://zigentron.gumroad.com/l/xzggz) — $29
- [AI Coding Reliability Kit — Stop Fake-Green CI](https://zigentron.gumroad.com/l/wnqzl) — $39

## Work with me

I'm available for remote contract work. Reach me at **[zigenhan@gmail.com](mailto:zigenhan@gmail.com)** (Jason Han).

- **AI agents & verification:** multi-agent pipelines, tool use, deterministic evals and guardrails
- **Python backend (FastAPI):** async APIs, data pipelines, SQLite/Postgres, production deploys
- **iOS (SwiftUI / UIKit):** MVP to App Store release, StoreKit/IAP, performance and accessibility debugging

<p align="center">
  <a href="https://github.com/Jackzigen">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Jackzigen&theme=github_dark" />
      <img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Jackzigen&theme=default" alt="Top languages by commit" />
    </picture>
  </a>
  <a href="https://github.com/Jackzigen">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=Jackzigen&theme=github-dark-blue&hide_border=true" />
      <img height="165" src="https://streak-stats.demolab.com/?user=Jackzigen&theme=default&hide_border=true" alt="Contribution streak" />
    </picture>
  </a>
</p>
