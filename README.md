# Vibe Dev Workflow｜小白规范化 AI 软件开发全流程 Skill

> 一套专为**零基础小白与独立开发者**打造的端到端 Vibe Coding 工程化开发技能。
> 不再“口喷两句 → AI 胡乱写一坨 → 画面丑、AI 味重、越改越乱回不去”，而是由 AI 充当严守纪律的全栈产研导师，手把手带你走完 **「产品架构 → UI 视觉规范 → 多 Agent 分工开发与 Git 三层分支管控」** 完整闭环，稳稳做出高质量网页、工具软件或 SaaS 产品。

> **第一次用？先看 [guide.html](./guide.html)**：一张会自动播放的“开发路线图”，1 分钟看懂整个流程、每一站你要做什么、哪些地方需要你拍板。电脑和手机都能看，离线可用。
>
> 注意：在 GitHub 网页上点开 `guide.html` 只会显示一堆代码，这是正常的。**要先下载到本地，再用浏览器打开**：
> - 电脑：下载技能包（见下方“下载”）后，双击文件夹里的 `guide.html`。
> - 手机：把 `guide.html` 发到手机上，在微信或 QQ 里点开后选“用其他应用打开”，再选一个浏览器。

---

## 核心特色

1. **三阶段硬门禁，绝不未规划就乱写代码**
   - **Phase 01 产品架构（9 步打地基）**：文档与代码分离、唯一事实文档（`docs/facts/`）、工程纪律正文（`docs/工程规则.md`）、用户角色做减法、稳定编号用户故事与 `P0/P1/P2` 优先级、故事推导界面、大白话技术栈与数据库选型、开发里程碑（`docs/Spec/milestones.md`）。
   - **Phase 02 产品 UI 与视觉规范（告别丑网站与 AI 味）**：内置全网可预览 + AI 可直接调用的开源 UI / 图标 / 动效 / 配色 / 灵感资源库（`shadcn/ui`、`HeroUI`、`21st.dev`、`Animal Island UI`、`Inkra`、`React Bits`、`Magic UI`、`Lucide`、`tweakcn` 等）；AI 当“选品导购”甚至生成**本地可点击对比的风格试衣间**，最终沉淀为根目录 8 维度 `DESIGN.md` + 人眼确认用 HTML 视觉预览页。
   - **Phase 03 多 Agent 协作与 Git 安全网**：`PRODUCT / DEV / QA / GIT` 四岗位职责隔离、HTML 原型人工去 AI 味关卡、标准 `SPEC.md` 产研测对齐、**功能 + 视觉双验收**、**Git 三层分支（`main` → `release/v0.1.0` → `feature/*`）+ 语义版本号（`X.Y.Z`）**，随时安全回退，合并 `main` 与上线必须经你真人授权。
2. **跨平台适配**
   - 遵循 **Agent Skills 开放标准**（`SKILL.md` + `references/` + `assets/`），面向 **Claude Code、OpenAI Codex、Google Antigravity、WorkBuddy** 设计。
   - 内置规则入口桥接策略（`AGENTS.md` 为总入口，Claude Code 用一行 `@AGENTS.md` 导入），以及针对不同宿主的 **三档多角色协作适配**（原生多会话 / 主从 Subagent / 单会话严格角色锁）。
   - 兼容外接 Skill（如 `宝玉 Design`、`toSpec`），**未安装任何第三方 Skill 也能完整跑通**。
3. **完整模式 + 轻量模式**：长期项目走完整三阶段；一次性小页面可选轻量模式，少写文档、快速出效果。已有代码的老项目也能接入，不推倒重来。
4. **开箱即用的模板**：`AGENTS.md`、`CLAUDE.md`、工程规则、`DESIGN.md`、SPEC、两份 `.gitignore` 都有现成模板，AI 照着填，产出更稳定。

---

## 目录结构

```text
vibe-dev-workflow/
├── SKILL.md                          # 核心总控说明书（渐进式披露入口）
├── README.md                         # 本安装与使用指南
├── guide.html                        # 小白图文路线图（可点击、离线可用）
├── LICENSE                           # MIT 许可证
├── CHANGELOG.md                      # 版本更新记录
├── references/
│   ├── phase-01-architecture.md      # Phase 01 产品架构 9 步 SOP
│   ├── phase-02-ui-design.md         # Phase 02 视觉规范、选品导购与 DESIGN.md SOP
│   ├── phase-03-multi-agent-git.md   # Phase 03 四角色隔离、原型去 AI 味、SPEC 与 Git 三层分支 SOP
│   ├── ui-resources.md               # 全网可预览 + AI 可直接调用的 UI / 图标 / 动效 / 配色资源弹药库
│   └── agent-adapters.md             # Codex / Claude Code / WorkBuddy / Antigravity 四端适配手册
└── assets/templates/
    ├── AGENTS.md                     # AI 协作入口模板
    ├── CLAUDE.md                     # Claude Code 导入模板（@AGENTS.md）
    ├── engineering-rules.md          # docs/工程规则.md 模板（纪律 + 仓库分工 + 分支约定）
    ├── DESIGN.md                     # 8 维度视觉规范模板
    ├── SPEC.md                       # 任务规格说明书模板
    ├── gitignore-root.txt            # 根目录文档仓库 .gitignore
    └── gitignore-src.txt             # src/ 源码仓库 .gitignore
```

---

## 下载

任选一种：

- **直接下载（最通用，不需要装任何东西）**：在本仓库页面点绿色的 **Code** 按钮 → **Download ZIP**，解压。
  解压后的文件夹名一般是 `仓库名-main`，**请改名为 `vibe-dev-workflow`**，再按下一节复制到对应位置。
- **一条命令安装（电脑上装了 Node.js 才能用）**：
  ```bash
  npx skills add lilishan4462-li/vibe-dev-workflow
  ```
- **从技能市场下载**：如果你是在 SkillHub 等技能市场看到的本技能，按市场页面的“安装”按钮或说明操作即可。

---

## 四大平台安装与使用方式

### 1. Google Antigravity
- **全局安装（推荐，所有项目通用）**：将整个 `vibe-dev-workflow/` 文件夹复制到：
  - Windows：`C:\Users\<你的用户名>\.gemini\config\skills\vibe-dev-workflow\`
  - macOS / Linux：`~/.gemini/config/skills/vibe-dev-workflow/`
- **单项目安装**：复制到目标项目的 `.agents/skills/vibe-dev-workflow/`。

### 2. Claude Code
- **全局安装**：将 `vibe-dev-workflow/` 复制到 `~/.claude/skills/vibe-dev-workflow/`。
- **单项目安装**：复制到目标项目的 `.claude/skills/vibe-dev-workflow/`。
- 也可以用上一节的 `npx skills add` 命令一键安装。

### 3. OpenAI Codex
- **全局安装**：将 `vibe-dev-workflow/` 复制到 `~/.agents/skills/vibe-dev-workflow/`（较早版本的 Codex 使用 `~/.codex/skills/`，如果新路径不生效就放这里）。
- **单项目安装**：复制到目标项目的 `.agents/skills/vibe-dev-workflow/`。
- 安装后若没出现，重启 Codex。路径以 [Codex 官方 Skills 文档](https://developers.openai.com/codex/skills) 为准。
- **重要提醒**：使用 Codex 桌面端时，请先把左上角从 `ChatGPT` 模式切换到 **`Codex` 模式**，并将模型思考度调至高/极高。

### 4. WorkBuddy
- 优先使用 WorkBuddy 自带的技能管理 / 导入功能，选择 `vibe-dev-workflow/` 文件夹。
- 手动安装时，社区资料给出的用户级目录是 `~/.workbuddy/skills/vibe-dev-workflow/`（Windows 也可能是 `%APPDATA%\WorkBuddy\skills\`），不同版本可能不同，请以你本机 WorkBuddy 的实际目录为准。

> **小技巧**：`.agents/skills/` 这个项目级目录同时被 Codex 和 Antigravity 识别。只用这两个工具的话，放一份在项目里就够了。

### 实测状态（如实说明）
| 平台 | 状态 |
|---|---|
| Google Antigravity | 已用全新子 Agent 在空白项目里跑通 Phase 01 → 03 的对话流程（当时测试机未装 Git） |
| Git 流程（Windows，Git 2.56.1） | 已按模板和文档命令实跑：两个仓库初始化与隔离、`main` → `release/v0.1.0` → `feature/*`、合并与附注标签、从标签修复 `v0.1.1`、`git revert` 撤销、查看历史版本 |
| Claude Code / OpenAI Codex / WorkBuddy | 按各平台公开文档适配，尚未逐一实测 |

欢迎在 Issue 里反馈你在各平台的使用情况。

---

## 快速上手（小白第一句话怎么说？）

建好一个**空白项目文件夹**并在任意上述 Agent 中打开它，然后直接发一句话唤醒本 Skill：

> “请使用 `vibe-dev-workflow` 技能，把我当小白，按规范开发流程从 0 到 1 带我做一个【你想做的网站/工具/SaaS，2~3 句话随便描述】。”

接下来你什么专业术语都不用背，只需要像项目老板一样跟着 AI 的节奏做选择题、挑喜欢的 UI 风格、给原型挑刺去 AI 味、最后亲自验收成品即可！

AI 第一次启动本技能时，会先检查你的文件夹，问你要不要先看一眼路线图（`guide.html`），再让你选择完整模式或轻量模式，然后从第一站开始带你走。

---

## 发布这个技能（给作者，以及想 Fork 修改的人）

### 发布到 GitHub
1. 在 GitHub 新建一个公开仓库（例如 `vibe-dev-workflow`）。
2. 把本文件夹里的**全部内容**放在仓库根目录：`SKILL.md`、`README.md` 要直接在根目录，不要外面再套一层文件夹。这样仓库首页会直接显示本说明，`npx skills add` 也能找到 `SKILL.md`。
3. 如果你是 Fork 后自己发布：把本说明里的 `lilishan4462-li/vibe-dev-workflow` 换成你的仓库地址；`LICENSE` 里保留原作者署名，可以在下面加一行你自己的署名。
4. 每次更新：改 `SKILL.md` 里的 `metadata.version`，在 `CHANGELOG.md` 记一笔，提交后可以在 GitHub 上建一个同名的 Release（如 `v1.1.0`），方便用户知道有新版本。

### 发布到技能市场（SkillHub 等）
各市场的上传方式不同，一般是填写 GitHub 仓库地址或上传压缩包。按市场的上传说明操作即可，技能包本身不需要为某个市场单独修改。上传前确认：
- 压缩包解开后第一层就是 `SKILL.md`；
- 市场要求填写的简介，可以直接用 `SKILL.md` 开头的 `description`。

### 不要上传的东西
- 用来学习流程的原始视频、截图等素材：版权属于原作者，不要放进仓库或技能包。
- 你自己项目里的密钥、`.env`、真实用户数据。

---

## 致谢

本技能的三阶段流程、工程规则与多 Agent 协作方法，整理自抖音创作者**珍妮和丁丁**面向小白的开发系列视频（小白开发 01~03），并在此基础上补充了模板、Git 实测修正、轻量模式与跨平台适配。感谢原作者的分享。
