# SPEC：<里程碑/功能名称>（版本 v0.1.0）

> 状态：草案 / 已由用户确认（YYYY-MM-DD）
> 开发自检与 QA 独立验收共用本文件。

## 1. 任务目标与范围
- 对应里程碑：引用 `docs/Spec/milestones.md` 编号（如 M1）
- 对应用户故事：引用 `docs/facts/user-stories.md` 编号（如 US-001、US-002）
- 本次明确不做（Out of Scope）：防止研发顺手改无关功能
- 分支：`release/v0.1.0` → `feature/<任务名>`

## 2. 界面与视觉引用
- 原型参考：`docs/Discussions/prototype-v0.1.0.html`（已确认定稿）
- 视觉规范：严格遵循根目录 `DESIGN.md`（列出本页重点章节）
- 界面清单：逐页列出路径、核心元素与首屏布局要求

## 3. 功能与交互规则
按页面 / 操作流写清：触发动作 → 预期行为 → 数据读写（引用 `docs/facts/technical-solution.md` / `database-schema.md`）→ 异常与边界处理

## 4. 验收标准
- [ ] 功能验收 1：（具体操作 + 明确预期结果）
- [ ] 功能验收 2：（含边界条件：空数据、断网、跨天、非法输入等）
- [ ] 视觉验收：配色、字体、图标库、组件库与 `DESIGN.md` 一致，无 Emoji 图标与多余 AI 文案

## 5. 交付记录（DEV 与 QA 填写）
- DEV 交付 commit：
- DEV 自检：实际执行的命令与结果 / 未验证范围
- QA 验收：通过 / 打回（问题清单链接）/ 未在真实浏览器验证的范围
