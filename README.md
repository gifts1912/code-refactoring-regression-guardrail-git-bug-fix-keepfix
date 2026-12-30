<div align="center">
  <img src="https://raw.githubusercontent.com/gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix/main/packages/vscode/images/icon.png" width="84" height="84" alt="KeepFix Logo" />
  <h1>AI Refactor &amp; Regression Guard · KeepFix</h1>
  <p><strong>AI代码重构防回归与Bug修复保护——守护每一处历史边缘 Bug 修复不被智能体顺手误删或颠倒顺序</strong></p>
  <p><em>Keep every bug fix alive: mine surviving Git bugfixes, warn coding agents before edits, and catch deleted or inverted guards inline</em></p>

  <p>
    <a href="https://www.zhiyuanv.com/keepfix.html"><img src="https://img.shields.io/badge/🌐_官方网站与指南-KeepFix-059669?style=for-the-badge" alt="Official Website" /></a>
    <a href="https://open-vsx.org/extension/inkmap/keepfix-vscode"><img src="https://img.shields.io/open-vsx/v/inkmap/keepfix-vscode?style=for-the-badge&label=Cursor%20%2F%20Open%20VSX&color=059669" alt="Open VSX" /></a>
    <a href="https://marketplace.visualstudio.com/items?itemName=inkmap.keepfix-vscode"><img src="https://img.shields.io/visual-studio-marketplace/v/inkmap.keepfix-vscode?style=for-the-badge&label=VS%20Code&color=0284c7" alt="VS Code Marketplace" /></a>
    <a href="https://www.npmjs.com/package/keepfix-mcp"><img src="https://img.shields.io/npm/v/keepfix-mcp?style=for-the-badge&label=npm%20MCP&color=cb3837" alt="npm keepfix-mcp" /></a>
  </p>

  <p>
    <a href="#简体中文"><strong>简体中文</strong></a> · <a href="#english"><strong>English</strong></a> · <a href="https://www.zhiyuanv.com/keepfix.html"><strong>产品主页</strong></a> · <a href="https://www.zhiyuanv.com/software.html#keepfix"><strong>开通 Pro</strong></a>
  </p>

  <p>
    <img src="https://www.zhiyuanv.com/gifs/demo-keepfix-zh.gif" width="880" alt="AI代码重构防回归与Bug修复保护 · KeepFix — 挖掘历史修复、拦截 AI 误删与顺序颠倒、重构自愈演示" />
  </p>
</div>

---

<a id="简体中文"></a>

## 为什么 AI 时代的代码重构急需 KeepFix？

用 **Cursor、Claude Code、Codex、DeepSeek Harness、Google Antigravity** 重构代码或开发新功能时，智能体只看当前局部上下文，极易把几周前专门修复线上边缘故障的几行关键防御代码（如 **iOS Safari 日期解析 `NaN`**、**金额元转分浮点舍入**、**并发先释放锁再唤醒等待队列**）当成“多余逻辑”顺手清理或颠倒顺序，导致老 Bug 反复复活。

**KeepFix** 为历史修复建立抗漂移护栏并存入 `.keepfix/seals.jsonl`（**业务源码零注释污染、100% 纯本机运行不传代码**）：

## 功能与核心优势

- **冷启动一键挖掘历史修复**：无需手工编写规则，自动扫描 Git 提交正文与补丁注释，按 4 维置信度筛出存活至今的关键 `fix:` 提交，支持 15 秒纯内存交互式消防演习。
- **改前轻量提醒（`< 60 Tokens`）**：Agent 读取或通过 Shell 触碰受保护文件前自动注入一句话不变量提醒，同时实时阻断直接编辑或 `rm` / `sed` 篡改 `.keepfix/seals.jsonl`。
- **编辑器红波浪线 + Stop Hook 双重秒级拦截**：关键防御代码被误删，或**两行代码都在但执行先后顺序被颠倒（`[ORDER INVERTED]`）**时，编辑器当场标出原生红色 Diagnostics 波浪线、函数顶部切斯特顿之栏 CodeLens 与一键恢复 Quick Fix，并在 Agent 结束回合前自动拦截打回返工。
- **日常重构零误报自愈**：跨目录文件重命名、行号大幅平移、Prettier / Black / rustfmt / gofmt 格式化以及同文件 2 跳辅助函数抽离均自动静默跟进；同时以字节级掩码隔离注释、日志字符串与未调用兄弟函数的同名伪匹配。
- **合法等价改写一键重绑（`rebind`）**：架构升级换库时，Agent 提交新锚点与因果证明（内置防单变量名欺骗校验），由人类在面板一键确认更新指纹。

支持 TypeScript / JavaScript、Python、Rust、Go、C / C++，以及 Shell、SQL、YAML 等通用文本文件。

## 安装

一键接入 Cursor、Claude Code、DeepSeek Harness 或 Git `pre-commit`：

```bash
npx -y keepfix-mcp@latest install --cursor
npx -y keepfix-mcp@latest install --claude
dsh plugin --profile web add dsh-keepfix
```

| 所在平台 | 安装与启用方式 |
| :--- | :--- |
| **VS Code / Cursor / Windsurf / TRAE** | 扩展市场搜索 **`KeepFix`** 安装（`inkmap.keepfix-vscode`），或从 GitHub Releases 下载 `.vsix` |
| **Claude Code（完整本地钩子 + MCP + 面板）** | `npx -y keepfix-mcp@latest install --claude` |
| **Claude 官方插件目录（纯声明技能）** | `/plugin marketplace add gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix` |
| **OpenAI Codex / ChatGPT** | `codex plugin marketplace add gifts1912/code-refactoring-regression-guardrail-git-bug-fix-keepfix` 或在 `chatgpt.com/plugins` 上传 Release 中的 `keepfix-chatgpt-plugin.zip` |
| **Google Antigravity** | 解压 GitHub Release 中的 `keepfix-antigravity-<版本>.zip` 并运行 `node install.mjs` |
| **DeepSeek Harness** | `dsh plugin --profile web add dsh-keepfix`（工具栏实时显示破损告警角标） |
| **Git `pre-commit` 本地门禁** | `npx -y keepfix-mcp@latest install --git-hook` |

## 示例：拦截 AI 误删与语句顺序颠倒

扫描老项目历史修复、手动锁定一条多语句时序不变量，并对当前 `git diff` 执行毫秒级核对：

```bash
npx -y keepfix-mcp@latest scan
npx -y keepfix-mcp@latest seal --file src/sync/lock.rs --symbol release_permit --why "持锁唤醒等待队列会导致立即争抢死锁" --invariant "必须先 drop(permit) 再调用 q.notify_waiters()" --snippet "drop(permit)" --snippet "q.notify_waiters()"
npx -y keepfix-mcp@latest check
```

### 团队 Git `pre-commit` / Lefthook 一键门禁

```yaml
pre-commit:
  commands:
    keepfix:
      run: npx -y keepfix-mcp@latest check
```

或一条命令安装原生钩子：`npx -y keepfix-mcp@latest install --git-hook`

## 诚实边界

- 默认钩子做毫秒级纯静态核对（绝不在后台静默执行任意外部 Shell 命令）；声明了 `verifyCmd` 的护栏可在面板点击「运行验证」或通过 `keepfix check --verify` 显式执行回归测试。
- 已隔离注释、字符串、日志字面量、顶部 `import` 与未调用兄弟函数的伪匹配；但若**同一个函数体内部**原本就有两处完全相同的表达式，仅删掉其中一处仍可能被另一处满足。
- 100% 本机运行，绝不上传任何源码或 Git 历史。

不用登录就能一直免费用：查看护栏、扫描 Git 历史、修改前提醒、改完核对、重绑和运行验证都不限次、不限项目，每个项目可以新增到 3 条生效的护栏。每个项目新增第 4 条起需要 KeepFix Pro。已经生效的护栏（哪怕超过 3 条）一直有效、一直提醒，不会因为没付费停下；内置演示免费。

KeepFix Pro 为一次买断终身有效：国内 ¥19.9（微信支付），海外 \$5（银行卡），不限设备数，无自动续费。

---

<a id="english"></a>

## English Guide — AI Refactor &amp; Regression Guard · KeepFix

<p align="center">
  <img src="https://www.zhiyuanv.com/gifs/demo-keepfix-en.gif" width="880" alt="AI Refactor & Regression Guard · KeepFix — Mine Git bugfixes, catch deleted or inverted guards inline, survive refactors with 0 false alarms" />
</p>

AI coding agents only see local context. Weeks after you fixed an iOS Safari date bug, an IEEE-754 rounding glitch, or a lock-release ordering race, an agent happily "cleans up" those odd-looking lines during a refactor — resurrecting the production bug.

**KeepFix** pins load-bearing historical bugfixes in `.keepfix/seals.jsonl` with **zero comments added to your source code** and **100% local execution**:

## Features

- **Cold-Start Git Archaeology**: Scan Git commit bodies and diff comments in one click to surface surviving high-confidence `fix:` commits — plus a 15-second in-memory Fire Drill sandbox.
- **Pre-Edit Context Injection (`< 60 tokens`)**: Warn agents right before they edit or run shell commands against guarded files, while blocking direct edits or shell tampering (`rm` / `sed`) on `.keepfix/seals.jsonl`.
- **Inline IDE Squiggles + Stop-Hook Interception**: Deleted fixes or **inverted multi-statement sequences (`[ORDER INVERTED]`)** immediately light up native red IDE Diagnostics, Chesterton's Fence CodeLens, Quick Fix restore prompts, and Claude/Cursor `Stop` hooks with the original bug story.
- **Zero-False-Alarm Refactor Survival**: File renames across directories, 50-line shifts, Prettier/Black/rustfmt/gofmt formatting, and 2-hop same-file helper extractions pass silently — while byte-level masking prevents comments, log strings, or uncalled sibling functions from spoofing a match.
- **1-Click Equivalent Rebind**: When migrating libraries legitimately, the agent submits `keepfix rebind` with a causal justification (screened against 1-token spoofing) for your 1-click approval.

## Install

```bash
npx -y keepfix-mcp@latest install --cursor
npx -y keepfix-mcp@latest install --claude
dsh plugin --profile web add dsh-keepfix
```

## Example: Catching Deleted &amp; Inverted Fixes

```bash
npx -y keepfix-mcp@latest scan
npx -y keepfix-mcp@latest check
```

### Team Git `pre-commit` & Lefthook Gate

```yaml
pre-commit:
  commands:
    keepfix:
      run: npx -y keepfix-mcp@latest check
```

Or install the native `.husky` / Git hook in one line: `npx -y keepfix-mcp@latest install --git-hook`

## Honest limits

- Background hooks perform fast static invariant checks and never execute arbitrary shell commands silently; run declared `verifyCmd` regression tests explicitly from the panel or via `keepfix check --verify`.
- Byte-level masking isolates strings, comments, imports, and uncalled sibling methods, though an identical duplicate expression *inside the exact same function body* can still mask a partial deletion.
- Runs 100% locally; zero source code is uploaded.

KeepFix is free without sign-in and without a limit on uses or projects: viewing guards, scanning Git history, hints before edits, checks, rebinds and verification, plus up to 3 active guards per project. Adding a 4th guard to a project needs KeepFix Pro. Guards that are already active, even more than 3, always stay active and checked, whether or not you pay. The built-in demo is free.

KeepFix Pro is a one-time lifetime purchase: ¥19.9 in mainland China (WeChat Pay) or \$5 elsewhere (card), unlimited devices, no subscription. https://zhiyuanv.com/keepfix.html

<!-- related-plugins:start (generated by scripts/sync-related-plugins.mjs; edit scripts/related-plugins.json instead) -->
## More plugins from Zhiyuan Vision · 同作者的其他插件

Free and paid DeepSeek Harness / VS Code / Cursor / Claude Code plugins from the same team. If this one helps, a ⭐ on its repository helps others find it. 同一团队的其他插件，觉得有用欢迎到仓库点个 ⭐。

- **[AI Notes & To-Do for Focus · NoteHandoff](https://github.com/gifts1912/ai-notes-memo-todo-agent-task-manager-notehandoff)** — AI笔记·待办·任务交接 · NoteHandoff
- **[Markdown Mindmap · Inkmap](https://github.com/gifts1912/markdown-mindmap-inkmap)** — Markdown 思维导图 · Inkmap
- **[AI Humanizer & Chinese Rewrite · PlainTone](https://github.com/gifts1912/ai-humanizer-chinese-rewrite-plaintone)** — 去AI味改写与文章润色 · PlainTone
- **[AI Slop UI Linter & WCAG Contrast · DomCraft](https://github.com/gifts1912/frontend-ui-design-linter-domcraft)** — 前端去AI味与UI规范检查 · DomCraft
- **[Git Diff Review & Split Commit · ClaimDiff](https://github.com/gifts1912/ClaimDiff)** — AI代码审查与Git拆分提交 · ClaimDiff
- **[AI Chat History & Session Handoff · WarmPass](https://github.com/gifts1912/ai-chat-history-resume-session-handoff-claude-code-codex-cursor-warmpass)** — AI 对话历史续聊与会话迁移 · WarmPass

<details>
<summary>All 64 plugins · 全部 64 个插件</summary>

- **[i18n Missing Keys & Locale Sync · GlotGrid](https://github.com/gifts1912/GlotGrid)** — 国际化漏翻检查与硬编码扫描 · GlotGrid
- **[Visual Regression & E2E Testing · ProofStage](https://github.com/gifts1912/ProofStage)** — 视觉回归测试与截图对比 · ProofStage
- **[Visual Data Pipeline & DAG Workflow · WireDag](https://github.com/gifts1912/WireDag)** — 可视化工作流与数据管道增量重跑 · WireDag
- **[Token Cost Estimate & Budget Limit · TokenLid](https://github.com/gifts1912/token-cost-budget-limit-tokenlid)** — Token费用预估与预算止损 · TokenLid
- **[Undo Delete & File Snapshot · UndoVault](https://github.com/gifts1912/undo-delete-file-snapshot-undovault)** — AI误删恢复与文件快照回滚 · UndoVault
- **[Secret Scan & SBOM License Check · ShipShield](https://github.com/gifts1912/ShipShield)** — 密钥泄露检查与代码安全扫描 · ShipShield
- **[Codebase Graph & Blast Radius · ArchLens](https://github.com/gifts1912/codebase-architecture-code-graph-dependency-impact-analysis-archlens)** — 代码依赖图与改动影响分析 · ArchLens
- **[ER Diagram & SQL Migration Risk · SchemaDock](https://github.com/gifts1912/SchemaDock)** — 数据库ER图与SQL迁移风险检查 · SchemaDock
- **[Citation & Reference Checker · CiteProof](https://github.com/gifts1912/citation-reference-checker-citeproof)** — 参考文献核查与虚假引用检查 · CiteProof
- **[Duplicate Invoice & Expense Report · InvoSift](https://github.com/gifts1912/invoice-duplicate-expense-report-invosift)** — 电子发票查重与报销表 · InvoSift
- **[Thesis Defense PPT & Slides · DefenseDeck](https://github.com/gifts1912/thesis-defense-ppt-defensedeck)** — 论文答辩PPT与开题报告PPT · DefenseDeck
- **[Research Paper & PDF Translator · PaperLucid](https://github.com/gifts1912/pdf-translator-research-paper-translation-bilingual-paperlucid)** — 英文论文翻译与PDF文献翻译 · PaperLucid
- **[Journal Figure & Three-Line Table · PaperPlot](https://github.com/gifts1912/scientific-figure-three-line-table-paperplot)** — 论文作图与三线表 · PaperPlot
- **[Thesis Format & Word Template · ThesisFit](https://github.com/gifts1912/thesis-format-word-template-thesisfit)** — 毕业论文排版与论文格式调整 · ThesisFit
- **[Resume Optimizer & JD Match · CVTailor](https://github.com/gifts1912/resume-optimizer-jd-match-cvtailor)** — 简历优化与JD岗位匹配 · CVTailor
- **[Payslip Generator & Payroll Split · PaySlice](https://github.com/gifts1912/payslip-payroll-split-payslice)** — 工资条拆分与工资表加密 · PaySlice
- **[Exam Paper Maker & Quiz Builder · ExamPress](https://github.com/gifts1912/exam-paper-quiz-builder-exampress)** — 试卷排版与题库组卷 · ExamPress
- **[Official Document Format & Gongwen · RedMast](https://github.com/gifts1912/gongwen-official-document-format-redmast)** — 公文排版与公文格式检查 · RedMast
- **[Tender Compliance & Bid Checker · BidMatch](https://github.com/gifts1912/tender-bid-checker-bidmatch)** — 标书检查与投标文件响应核对 · BidMatch
- **[Grade Analysis & Student Comments · GradeNote](https://github.com/gifts1912/grade-analysis-student-comments-gradenote)** — 成绩分析与学生评语生成 · GradeNote
- **[Shenlun Essay Grading & Feedback · ScoreLens](https://github.com/gifts1912/shenlun-essay-grading-scorelens)** — 申论批改与采分点分析 · ScoreLens
- **[WeChat Markdown & Article Format · WeLayout](https://github.com/gifts1912/wechat-markdown-article-format-welayout)** — 公众号排版与Markdown转公众号 · WeLayout
- **[Content Repurpose & Cross-Post · CrossPost](https://github.com/gifts1912/multi-platform-content-repurpose-crosspost)** — 一稿多发与公众号转小红书 · CrossPost
- **[Banned Words & Ad Compliance · PostGuard](https://github.com/gifts1912/banned-words-ad-compliance-postguard)** — 违禁词检测与广告法极限词 · PostGuard
- **[Writing Style & Content Analytics · PenPrint](https://github.com/gifts1912/writing-style-content-analytics-penprint)** — 写作风格学习与账号复盘 · PenPrint
- **[Sponsored Script & Brief Checker · BriefCheck](https://github.com/gifts1912/sponsored-script-brief-checker-briefcheck)** — 商单脚本检查与Brief核对 · BriefCheck
- **[Video to Notes & Lecture Notes · LectureTrace](https://github.com/gifts1912/video-to-notes-lecture-notes-course-summary-lecturetrace)** — 网课笔记与视频转讲义 · LectureTrace
- **[PDF, Word, Excel & PPT Viewer · DocPeek](https://github.com/gifts1912/pdf-word-excel-ppt-docx-wps-office-document-viewer-preview-docpeek)** — Office文档预览与PDF预览 · DocPeek
- **[Image Viewer & GIF Player · PixPeek](https://github.com/gifts1912/image-photo-viewer-gif-player-psd-raw-pixpeek)** — 图片查看器与动图播放 · PixPeek
- **[Video Player & Audio Player · PlayPeek](https://github.com/gifts1912/video-audio-music-media-player-preview-playpeek)** — 视频播放器与音乐播放器 · PlayPeek
- **[Excel Data Cleaning & Pivot · SheetForge](https://github.com/gifts1912/SheetForge)** — Excel表格数据清洗与数据透视表 · SheetForge
- **[API Contract Drift & OpenAPI Mock · PactPulse](https://github.com/gifts1912/PactPulse)** — 接口调试与前后端联调 · PactPulse
- **[Software Copyright & Source Code · CopyReg](https://github.com/gifts1912/software-copyright-ruanzhu-copyreg)** — 软著申请材料与软著源代码整理 · CopyReg
- **[Figma to Code & Design QA · MockMend](https://github.com/gifts1912/figma-to-code-design-qa-mockmend)** — 设计稿还原度检查与Figma转代码 · MockMend
- **[PDF Binder & Bookmarks · DossierKit](https://github.com/gifts1912/pdf-binder-bookmarks-dossierkit)** — 职称评审材料组卷与PDF合并 · DossierKit
- **[Grant Proposal & Checklist · GrantProof](https://github.com/gifts1912/grant-proposal-review-grantproof)** — 基金申请书检查与形式审查 · GrantProof
- **[Research Flowchart & PPTX · ResearchMap](https://github.com/gifts1912/research-flowchart-pptx-researchmap)** — 科研技术路线图与可编辑PPT · ResearchMap
- **[Manuscript Data & Excel Check · DataProof](https://github.com/gifts1912/manuscript-data-check-dataproof)** — 论文数据核对与表文一致性检查 · DataProof
- **[Grant Budget & Justification · GrantBudget](https://github.com/gifts1912/grant-budget-calculator-grantbudget)** — 科研经费预算与预算说明 · GrantBudget
- **[Grant Number & Funding Check · GrantTrack](https://github.com/gifts1912/grant-number-funding-check-granttrack)** — 基金号核对与科研成果核验 · GrantTrack
- **[Statistics Check & P-value Review · StatProof](https://github.com/gifts1912/p-value-statistics-check-statproof)** — 论文统计复核与p值复算 · StatProof
- **[Scheduled Task Monitor · RunWatch](https://github.com/gifts1912/runwatch)** — 定时任务巡检 · RunWatch
- **[Word Mail Merge · BatchDoc](https://github.com/gifts1912/batchdoc)** — Word 批量套打 · BatchDoc
- **[Disk Space Monitor · DiskRadar](https://github.com/gifts1912/diskradar)** — 磁盘空间监控 · DiskRadar
- **[Assignment Submission Tracker · CollectCheck](https://github.com/gifts1912/collectcheck)** — 作业收交统计 · CollectCheck
- **[Manuscript Revision Review · RevisionCheck](https://github.com/gifts1912/revisioncheck)** — 论文返修核查 · RevisionCheck
- **[MCP Configuration Audit · ToolScope](https://github.com/gifts1912/toolscope)** — MCP 工具配置诊断 · ToolScope
- **[Agent Approval Inbox · ActionInbox](https://github.com/gifts1912/actioninbox)** — 智能体审批收件箱 · ActionInbox
- **[Demo Video Maker & Screen Recorder · DemoRedo](https://github.com/gifts1912/product-demo-video-maker-screen-recorder-demoredo)** — 产品演示视频制作与自动录屏 · DemoRedo
- **[Citation Impact Report · CiteFolio](https://github.com/gifts1912/citation-impact-report-citefolio)** — 论文查引与引用报告 · 引证簿 CiteFolio
- **[Next Prompt & Tab Completion · PromptWake](https://github.com/gifts1912/next-prompt-prediction-tab-completion-promptwake)** — 提示词预测与Tab补全 · PromptWake
- **[Lab Reports & Word Templates · LabReport](https://github.com/gifts1912/labreport)** — 实验报告整理与Word模板回填 · LabReport
- **[Equation Numbers & References · FormulaCheck](https://github.com/gifts1912/formulacheck)** — 公式编号与交叉引用检查 · FormulaCheck
- **[Thesis Consistency & Abstracts · ThesisSync](https://github.com/gifts1912/thesissync)** — 论文一致性检查与中英文摘要核对 · ThesisSync
- **[Mermaid to PPT & SVG · FigureBridge](https://github.com/gifts1912/figurebridge)** — Mermaid转PPT与流程图 · FigureBridge
- **[Project Defense & Code Map · ProjectDefense](https://github.com/gifts1912/projectdefense)** — 毕业设计答辩与源码核对 · ProjectDefense
- **[Reviewer Replies & Revisions · TutorReply](https://github.com/gifts1912/tutorreply)** — 盲审意见回复与论文修改说明 · TutorReply
- **[Research Code Packaging · ReproPack](https://github.com/gifts1912/repropack)** — 数学建模提交与科研代码打包 · ReproPack

</details>
<!-- related-plugins:end -->
