# 跨平台多端适配手册（Codex / Claude Code / WorkBuddy / Google Antigravity）

本 Skill 遵循 **Agent Skills 开放标准**，不绑定任何单一厂商。以下是四大主流 Coding Agent 平台在**规则入口桥接、环境准备、Phase 03 四角色协作模式、以及原型/UI 预览**上的具体适配规范。

---

## 一、规则入口文件桥接策略（严守唯一事实原则）

为确保同一个项目在不同 Agent 之间无缝切换且规则绝不打架：

1. **核心正文唯一位置**：
   - 工程纪律唯一正文：`docs/工程规则.md`
   - 视觉规范唯一事实：`DESIGN.md`
   - 产品事实唯一目录：`docs/facts/`
2. **默认总入口**：项目根目录创建 `AGENTS.md`，明确列出 AI 开工必读文件清单并引用 `docs/工程规则.md` 与 `DESIGN.md`。
3. **跨平台轻量桥接（不复制正文）**：
   - **OpenAI Codex / WorkBuddy / Cursor / Google Antigravity**：原生识别 `AGENTS.md`，无需额外冗余文件。
   - **Claude Code**：Claude Code 启动时自动加载的是 `CLAUDE.md`，不会自动读 `AGENTS.md`。若用户在 Claude Code 中工作（或明确希望兼容 Claude Code），按模板 [CLAUDE.md](../assets/templates/CLAUDE.md) 在根目录创建 `CLAUDE.md`，核心只有一行导入语句：
     ```markdown
     @AGENTS.md
     ```
     `@文件路径` 是 Claude Code 的导入语法，会在启动时把 `AGENTS.md` 的全文直接载入上下文，比写一句“请去读 AGENTS.md”可靠得多（后者要靠 AI 自觉去读）。不要把规则正文复制进 `CLAUDE.md`。
     - 验证方法：在项目根目录启动 Claude Code 后输入 `/memory`，能看到 `CLAUDE.md` 及其导入的 `AGENTS.md` 即为生效。
   - **Google Antigravity 额外提示**：Antigravity 原生支持 `AGENTS.md` 与 `GEMINI.md`，只需保留 `AGENTS.md` 即可，避免与 `GEMINI.md` 双份维护。

---

## 二、四大平台初始化检查清单（Phase 01 开工提醒）

| 平台 | 开工前给用户的专属提醒 | 推荐模型/思考配置 | 权限与目录注意 |
|---|---|---|---|
| **OpenAI Codex** | 桌面端左上角务必从 `ChatGPT` 切换到 **`Codex` 模式**（构建、调试和发布） | 选用订阅支持的最高版本模型 + **高 / 极高思考度**（打地基阶段不省思考） | 绑定新建的固定空白目录，开启完整读写权限 |
| **Claude Code** | 架构设计阶段建议开启 **Plan Mode**（`Shift+Tab` 切换），讨论确认后再落盘 | 规划阶段优先高推理模型（如 Opus / Sonnet + Extended Thinking） | 在项目根目录启动 `claude`，确认 `CLAUDE.md` 已用 `@AGENTS.md` 导入规则 |
| **WorkBuddy** | 在项目工作区关联固定的空白文件夹，避免中文特殊符号或频繁移动路径 | 选择平台支持的最强编程推理模型 | 开启本地文件操作与终端 Git 执行权限 |
| **Google Antigravity** | 将空白项目文件夹作为 Workspace 打开；可充分利用内置预览与独立子 Agent | 选用高推理档位模型完成架构与视觉规范设计 | 若需在页面里预览原型/成品，可直接调用 `browser` 子 Agent 或生成本地 HTML 供预览 |

---

## 三、Phase 03「四专职角色（PRODUCT / DEV / QA / GIT）」三档适配模式

珍妮与丁丁流程的核心工程亮点在于**职责隔离**（避免同一个上下文既写代码又敷衍自测）。请根据当前宿主平台的能力，自动选择最合适的模式并向用户说明：

### 模式 A：原生多会话并排模式（最适合 Codex / Claude Code 多终端 / WorkBuddy）
- 引导用户在当前项目下**新建 4 个独立会话/标签页**，分别命名为：`PRODUCT`、`DEV`、`QA`、`GIT`。
- 直接输出 [phase-03-multi-agent-git.md](./phase-03-multi-agent-git.md) 中的 4 段岗位初始化指令，让用户逐一粘贴启动。
- **优势**：上下文 100% 物理隔离，小白在界面上能直观看到四个“AI 员工”各司其职。

### 模式 B：主从 Subagent 编排模式（最适合 Google Antigravity / Claude Code Subagents）
- 当宿主支持调用独立上下文子 Agent（如 Antigravity 的 `invoke_subagent` / `define_subagent`，或 Claude Code 的 `Agent` 工具）时：
  - 主会话充当 **协调者 + 产品沟通窗口**，负责与用户确认原型、汇报进度和请求授权。
  - **独立 QA 验收必须委派给全新上下文的只读/测试子 Agent**，只传给它：`SPEC.md`、`DESIGN.md` 和 `DEV` 提交的 commit hash，让它客观挑刺，杜绝“自己写自己夸”。
  - 若具备浏览器工具（如 Antigravity 的 `browser` 子 Agent），QA 阶段可直接打开本地开发服务器进行真实点击交互与视觉走查。

### 模式 C：单会话严格角色锁模式（兜底兼容任意单窗口/轻量 Agent）
- 当用户明确表示“我就想在一个聊天窗口里走完，不想切来切去”时启用：
  - 每次切换环节前，必须显式声明角色锁头与禁区，例如：
    - `🎭 [角色锁：PRODUCT｜职责：画原型与写 SPEC｜禁区：不写业务代码]`
    - `🎭 [角色锁：DEV｜职责：按 SPEC+DESIGN 写代码自检｜禁区：不改 SPEC、不合并 main]`
    - `🎭 [角色锁：QA｜职责：冷启动独立验收｜禁区：不直接修代码，只列问题清单]`
    - `🎭 [角色锁：GIT｜职责：三层分支与合并管理｜禁区：无全测通过与用户授权绝不合 main]`
  - 进入 `QA` 角色锁时，**必须重新从磁盘读取 `docs/Spec/xxx.md`、`DESIGN.md` 并运行 `git diff` 与真实测试命令**，以客观证据代替“记忆里的自我感觉良好”。
  - 向用户说明这个模式的局限：同一个上下文既写代码又验收，客观性不如模式 A / B。重要里程碑建议至少让 QA 在一个新会话里冷启动复验一次。

---

## 四、可选外接 Skill 优雅降级策略

视频 03 中推荐了两个外接 Skill：**`宝玉 Design`**（画原型）和 **`toSpec`**（写标准 SPEC）：
1. **如果当前宿主已安装这两个 Skill**：在 Phase 03 明确提示或调用对应 Skill。
2. **如果当前宿主未安装（绝大多数新下载本 Skill 的小白）**：**绝不报错或要求用户先去折腾安装**！直接无缝使用本 Skill 内置在 [phase-03-multi-agent-git.md](./phase-03-multi-agent-git.md) 中的等价高标准「HTML 交互原型生成规范 + 去 AI 味检查清单」与「标准 SPEC 需求规格说明书模板」，做到零门槛开箱即用。
