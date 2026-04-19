# QA Methodology Skill + QA Leader 方法论升级实施计划

> 创建：2026-04-19  
> 父计划：子计划 4 Umbrella（QA 体系优化方向）  
> 设计规格：`ProjectManager/Specs/2026-04-19-qa-leader-methodology-upgrade-design.md`  
> 状态：⬜ 待排期
>
> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 完整实现 QA 方法论升级的全 5 Phase 路线图。Phase 1 新建通用 qa-methodology skill + 改造 qa-leader；Phase 2 稳住 Playwright 模式化；Phase 3 补 Browser Agent；Phase 4 A 类 Fix Loop；Phase 5 Provider 生态扩展（只面向 webapp，见 spec §1 适用范围）。

**Architecture:** qa-methodology 作为独立 skill 在 `E:\Projects\QALeader\skill\qa-methodology\` 下开发（见 spec §2.5），不含任何项目专属内容。qa-leader-canonical.md 保持项目编排器角色，新增情境分流步骤并引用 qa-methodology skill。Phase 1 ~ Phase 4 只在 Cursor 渠道下开发验证，`.mdc` 从 canonical 同步生成；Claude Code 渠道的 SKILL.md 衍生与发布延后到 Phase 5 之后作为独立适配阶段。后续 Phase 在此骨架上逐步补充 runner 和 fix loop 能力。

**渠道策略:** Phase 1 ~ Phase 4 主渠道 = Cursor，所有"开发 → 同步到全局 → MathQuest 验收"的回路只经过 `~/.cursor/skills/local/` 和 `.cursor/rules/`。Claude Code 渠道（`~/.claude/skills/` + MathQuest 侧 `.claude/skills/qa-leader/SKILL.md`）的适配统一放在 Phase 5 之后作为 Claude Code 适配阶段执行，避免 Phase 1 ~ Phase 4 过程中两个渠道同时维护导致的一致性负担。

**Tech Stack:** Phase 1 为 Markdown + JSON schema；Phase 2 涉及 Playwright 脚本改造；Phase 3 涉及 Node.js + Playwright API 开发；Phase 4 涉及 qa-leader 编排逻辑扩展。

### 执行地约定

本计划涉及两个 repo，每个 Task 必须在正确的 repo 内执行：

| Task | 执行地 | 说明 |
|------|--------|------|
| Task 1 ~ 3.5 | **QAleader repo**（`E:\Projects\QALeader\`） | 开发 qa-methodology skill 本体文件（含 onboarding 与编排器模板） |
| Task 4 ~ 6 | **MathQuest repo**（`E:\Projects\MathQuest\`） | 改造项目编排器 canonical、`.cursor/rules/qa-leader.mdc`、计划索引（`.claude/skills/qa-leader/SKILL.md` 延后到 Claude Code 适配阶段） |
| Task 7 验收门 | **MathQuest repo**（且在启动前跑 Step 0 把三个 skill 从 QAleader repo 手动同步到 `~/.cursor/skills/local/`） | 在 MathQuest 上跑一轮 QA 验证方法论（Cursor 渠道） |
| Phase 5 Task P5-1 | 从 QAleader → 用户全局目录 | 先发布到 `~/.cursor/skills/local/`；Claude Code 渠道（`~/.claude/skills/`）延后 |
| Claude Code 适配阶段（Phase 5 之后，独立阶段） | 两处都改 | 生成 MathQuest 侧 `.claude/skills/qa-leader/SKILL.md`、发布 skill 到 `~/.claude/skills/`、并在 MathQuest 上跑一轮 Claude Code 渠道验收 |

**路径约定**：
- 开发动作（Create/Modify/mkdir/git add）：QAleader repo 内一律写相对路径 `skill/qa-methodology/...`
- MathQuest canonical 里的方法论引用路径（如 `> 📖 ...:` 行）：Phase 1 ~ Phase 4 一律写 Cursor 全局路径 `~/.cursor/skills/local/qa-methodology/...`（skill 内容已通过 Task 7 Step 0 同步到该位置）。Claude Code 适配阶段启动后再评估是否需要改成跨渠道通用措辞。

---

### 会话交接进度（最近更新：2026-04-19）

> 跨 session / 跨设备的**入口锚点**。新 session 或新设备拉取 git 后从这里读起，3 分钟内定位下一步。

#### Phase 1 进度

| Task | 状态 | 产物 | 执行地 |
|------|------|------|--------|
| 1. qa-methodology skill 入口 + 情境模式 + 执行强度 + Browser Agent 能力 | ✅ 完成 | `skill/qa-methodology/SKILL.md` / `context-modes.md` / `execution-intensity.md` / `browser-capabilities.md` | QAleader repo |
| 2. taxonomy + Issue 分流规则 | ✅ 完成 | `skill/qa-methodology/taxonomy.md` / `issue-triage-rules.md` | QAleader repo |
| 2.5. SKILL.md 执行纪律章节 | ✅ 完成 | SKILL.md §执行纪律 | QAleader repo |
| 3. Health Score + 报告模板 + baseline schema | ✅ 完成 | `health-score-rubric.md` / `templates/qa-report-template.md` / `templates/baseline.schema.json` | QAleader repo |
| 3.5. onboarding 工作流 + canonical 模板 + SKILL.md 外部依赖节 | ✅ 完成 | `onboarding.md` / `templates/qa-leader-canonical.template.md` / SKILL.md §外部 skill 依赖 | QAleader repo |
| 4. MathQuest canonical 按新方法论改造 | ⬜ **下一步从这里开始** | MathQuest `QA/qa-leader-canonical.md` 变更 | **MathQuest repo** |
| 5. MathQuest `.cursor/rules/qa-leader.mdc` 同步（Claude Code SKILL.md 延后） | ⬜ 待开工 | 只同步 .mdc；Claude Code 侧 SKILL.md 延后到 Claude Code 适配阶段 | **MathQuest repo** |
| 6. MathQuest Plan 索引更新 | ⬜ 待开工 | MathQuest `ProjectManager/Plan/README.md` | **MathQuest repo** |
| 7. Phase 1 验收门（首轮真实 QA 跑通） | ⬜ **可用性试金石** | 新 baseline + 验收结论 | **MathQuest repo** |

Phase 2 / 3 / 4 / 5 全部未开工，详见 §四 ~ §七。

已完成 Task 的详细 commit 溯源：`git log --oneline -- skill/`

#### 下一步入口

**Phase 1 Task 4，在 MathQuest repo（`E:\Projects\MathQuest\`）操作。** 详细步骤见本文档 §三 Task 4。

#### 跨设备接续提示

1. **skill 尚未同步到 Cursor 全局目录**：另一台设备首次跑到 Task 7 时，必须先执行 Task 7 Step 0 的三条 robocopy 命令，把 `skill/qa-methodology/` / `skill/agent-as-user-qa/` / `skill/visual-screenshot-qa/` 同步到 `~/.cursor/skills/local/`。
2. **路径解析（agent 强制 precheck，不是给人看的提醒）**：plan 里所有 robocopy / PowerShell 命令用 `E:\Projects\QALeader\` 和 `E:\Projects\MathQuest\` 作为**示例占位值**——这是本 repo 作者机器上的路径，**不是跨设备约定**。在另一台设备上当 agent 准备执行这些命令时，**必须先做以下 precheck，不得把命令原样照抄执行**：
   - **QAleader repo 绝对路径**：若 agent 当前 workspace 即 QAleader repo，用 `git rev-parse --show-toplevel` 查出；若当前 workspace 是 MathQuest repo（例如 Task 7 Step 0 场景），QAleader 路径无法从当前 workspace 自动推断，**必须问用户**。
   - **MathQuest repo 绝对路径**：没有任何可从 QAleader repo 内部推断的线索，**必须问用户**（除非用户已在此前轮次明确告知）。
   - **替换动作**：把 precheck 得到的路径代入命令里的 `E:\Projects\QALeader\` / `E:\Projects\MathQuest\` 前缀，再执行。
   - **禁止行为**：仅凭 plan 文本里的 `E:\Projects\...` 原样跑命令、然后等 robocopy 自己报错再 debug——这会浪费用户时间，且部分命令（如 `Remove-Item ... -Recurse -Force` 的兜底清理）在错误路径下具有不可逆风险。
3. **渠道策略**：Phase 1 ~ Phase 4 只走 Cursor 渠道（`~/.cursor/skills/local/` + `.cursor/rules/`）。Claude Code 渠道（`~/.claude/skills/` + MathQuest `.claude/skills/qa-leader/SKILL.md`）一律延后到 Phase 5 之后的 Claude Code 适配阶段。详见开头"渠道策略"节。

#### 暂挂事项（不阻塞主干推进）

| 事项 | 状态 | 建议处理窗口 |
|------|------|--------------|
| P3 级方法论一致性微调：本轮 Gap A/B/C/D 收敛过程中从 spec 对照 skill 文件时识别出若干低优先级差异（涉及 taxonomy 细节、health-score 注解措辞、冗余复制等）。**具体清单尚未细化**。 | ⏸️ 暂挂 | Phase 1 Task 7 验收门启动前做一次集中清理 |
| Claude Code 渠道适配阶段全部步骤（Task 5 Step D1-D3、Phase 5 Task P5-1 Step 2 等） | ⏸️ 延后 | Phase 5 之后作为独立阶段 |

#### 本轮会话工作区状态

- HEAD：`a2c8b50 按 Cursor-first 渠道策略重构 QA 方法论 skill 实施计划`（见 git log）
- 工作区：干净，无未提交文件

---

## 一、背景

### 前置相关规格（开工前必读）

> 📑 规格索引：`ProjectManager/Specs/_index.md`

| 规格 | 本计划从中继承的硬约束 |
|------|--------------------|
| `2026-04-19-qa-leader-methodology-upgrade-design.md` | 编排器 + 方法论 skill 拆层架构；4 种 QA 情境模式；quick/full 执行强度；7 类 category + P0-P3 severity；A/B/C Issue 分流；Health Score 加权评分；baseline JSON schema |

### 跨系统维度清单

- [ ] QA 流程 / 报告 / Issue 分流

### 工作脉络

研究方案 `.research/2026-04-18-gstack-qa-absorption-plan.md` → 设计规格 → 本实施计划。Phase 1 只落规范文档，不改源代码，不引入新 runner。

---

## 二、文件结构

### 新建文件（在 QAleader repo 下）

| 文件 | 职责 |
|------|------|
| `skill/qa-methodology/SKILL.md` | skill 入口：方法论概述 + 术语表 + 使用指引 |
| `skill/qa-methodology/context-modes.md` | 4 种 QA 情境模式定义 |
| `skill/qa-methodology/browser-capabilities.md` | Browser Agent 执行腿的 8 组必需能力（webapp 专用） |
| `skill/qa-methodology/execution-intensity.md` | quick / full 执行强度 |
| `skill/qa-methodology/taxonomy.md` | 7 类 category + 4 级 severity + 逐页检查清单 |
| `skill/qa-methodology/issue-triage-rules.md` | A/B/C 三类 Issue 分流规则 |
| `skill/qa-methodology/health-score-rubric.md` | 分项评分 + 权重 + 计算公式 |
| `skill/qa-methodology/onboarding.md` | 新项目接入工作流（必需输入清单 + 生成步骤） |
| `skill/qa-methodology/templates/qa-report-template.md` | 结构化 QA 报告模板 |
| `skill/qa-methodology/templates/qa-leader-canonical.template.md` | 项目编排器 canonical.md 模板（含占位符） |
| `skill/qa-methodology/templates/baseline.schema.json` | baseline JSON schema |

### 修改文件（在 MathQuest repo 下）

| 文件 | 改动 |
|------|------|
| `QA/qa-leader-canonical.md` | 新增步骤 0.5 + 第二层改名 + 缺陷分流扩展 + 汇总步骤 |
| `.cursor/rules/qa-leader.mdc` | 从 canonical 同步重新生成（Phase 1 主渠道产物） |
| `.claude/skills/qa-leader/SKILL.md` | **延后到 Claude Code 适配阶段**（Phase 5 之后）再从 canonical 同步生成 |
| `ProjectManager/Plan/README.md` | 索引本计划 |

---

## 三、实施任务

### Task 1: 创建 qa-methodology skill 入口 + 情境模式 + 执行强度

> 执行地：QAleader repo（`E:\Projects\QALeader\`）

**Files:**
- Create: `skill/qa-methodology/SKILL.md`
- Create: `skill/qa-methodology/context-modes.md`
- Create: `skill/qa-methodology/browser-capabilities.md`
- Create: `skill/qa-methodology/execution-intensity.md`

- [x] **Step 1: 创建目录结构**

```bash
mkdir -p skill/qa-methodology/templates
```

- [x] **Step 2: 创建 SKILL.md**

写入 skill 入口文件。包含：
- YAML frontmatter（name, description, 不设 triggers — 本 skill 由 qa-leader 引用调用，不直接触发）
- 方法论概述：解释本 skill 定义了通用 QA 方法论，包括情境模式、执行强度、分类体系、评分规则、分流规则、报告模板
- 术语表：context mode, execution intensity, taxonomy, health score, baseline, triage class
- 使用指引：说明本 skill 作为方法论参考被项目编排器引用，agent 执行 QA 时按需读取各子文件
- 文件索引：列出所有子文件及其用途
- **外部 skill 依赖节**（位于"与项目编排器的边界"节之前）：required 3 项（`agent-as-user-qa` / `visual-screenshot-qa` / Browser Agent Phase 3+）+ recommended 5 项（`requesting-code-review` / `code-review` plugin / `webapp-testing` / `test-driven-development` / `verification-before-completion`），每项注明用途、调用层级、缺失影响或替代方案。本节与 onboarding §3.E 和 canonical 模板 §4b 三方 1:1 对齐。

SKILL.md 的 frontmatter：

```yaml
---
name: qa-methodology
description: |
  通用 QA 方法论：情境模式、分类体系、健康度评分、Issue 分流规则、报告模板。
  不含任何项目专属内容，设计为可跨项目复用。
  由项目级 QA 编排器（如 qa-leader）引用调用，不直接触发。
---
```

- [x] **Step 3: 创建 context-modes.md**

写入 4 种 QA 情境模式定义。每种模式包含：
- 模式名（explore / diff-aware / regression / human-judgment）
- 目标（一句话）
- 使用时机（列出典型场景）
- 输入要求（该模式下 agent 需要什么上下文）
- 输出要求（该模式下应产出什么）
- 与其他模式的关系

**新增 "Web 项目推荐 Runner 映射" 章节**，定义两类互补 runner 及其适用情境：

Browser Agent（交互式浏览器）适合的场景：
- 临时试玩新页面/新交互
- 复现"偶发""多步之后才出现"的问题
- 快速看版本有没有明显炸点
- 边操作边查 console / network / 页面状态变化

自动化测试套件（Playwright / Cypress 等）适合的场景：
- 注册→答题→结算等主路径回归
- 历史 Issue 防回归
- 版本验收清单自动化
- CI 中的自动质量门

情境→推荐 runner 映射表（双列：当前可用 vs 目标）：

| 情境 | Phase 1-2 当前可用 | Phase 3+ 目标 |
|------|-------------------|--------------|
| explore | Playwright 手动导航 + agent-as-user-qa | Browser Agent |
| diff-aware | Playwright 定向脚本 | Playwright + Browser Agent 辅助 |
| regression | Playwright + Vitest | 同左 |
| human-judgment | agent-as-user-qa + visual-screenshot-qa | Browser Agent + agent-as-user-qa |

**注意**：本文件不再内联 Browser Agent 能力详表。具体能力清单（8 组：A 导航与会话、B 结构扫描、C 交互操作、D 旁路状态查询、E 截图视觉、F 页面诊断、G 探索便利性、H 产出归档）写入独立文件 `browser-capabilities.md`（见 Step 3.5），本文件只做一句话引用 + 标注 Phase 1-2 的能力缺口。

内容来源：设计规格 §3.1 + 研究方案 §7.1。

- [x] **Step 3.5: 创建 browser-capabilities.md**

写入 Browser Agent 执行腿的能力规范。包含：

- 为什么 Playwright 不够（§1 引子）
- 8 组必需能力 A-H，其中 G（探索便利性 = 持久会话 + 命令级反馈 + agent 即时决策）是关键差异
- Playwright 与 Browser Agent 的能力对比表
- 情境 → 能力组依赖表（explore 需全 8 组，regression/diff-aware 可降级）
- 与实现解耦：只定义能力要求，不绑定具体技术栈
- 明确**不纳入**的能力：handoff / resume（个人 webapp 项目 + localhost 场景不需要）

内容来源：设计规格 §7.2 + gstack `/browse` SKILL.md 能力盘点。

- [x] **Step 4: 创建 execution-intensity.md**

写入 quick / full 两种执行强度定义。每种包含：
- 强度名
- 时间预期
- 覆盖范围
- 典型场景
- 情境 × 强度组合矩阵

内容来源：设计规格 §3.2。

- [x] **Step 5: 验证文件存在且格式正确**

```bash
ls skill/qa-methodology/SKILL.md
ls skill/qa-methodology/context-modes.md
ls skill/qa-methodology/browser-capabilities.md
ls skill/qa-methodology/execution-intensity.md
```

检查：3 个文件都存在，SKILL.md 有正确的 YAML frontmatter。

- [x] **Step 6: Commit**（在 QAleader repo）

```bash
git add skill/qa-methodology/SKILL.md skill/qa-methodology/context-modes.md skill/qa-methodology/browser-capabilities.md skill/qa-methodology/execution-intensity.md
git commit -m "新增 qa-methodology skill 入口、情境模式、Browser Agent 能力规范和执行强度定义"
```

---

### Task 2: 创建 taxonomy + Issue 分流规则

> 执行地：QAleader repo

**Files:**
- Create: `skill/qa-methodology/taxonomy.md`
- Create: `skill/qa-methodology/issue-triage-rules.md`

- [x] **Step 1: 创建 taxonomy.md**

写入完整分类体系：

**Severity 定义**（4 级）：
- critical：阻塞核心流程，崩溃/数据丢失
- high：主要功能异常，无 workaround
- medium：有问题但可绕过
- low：细节瑕疵

**Category 定义**（7 类），每类附带：
- 类名
- 定义（一句话）
- 典型子项清单（6-8 项）

7 类为：visual, functional, ux, content, performance, console, accessibility。

**逐页检查清单**：
1. Visual scan
2. Interactive elements — 点击所有按钮/链接/控件
3. Forms — 填写并提交，测试空提交/非法数据/边界
4. Navigation — 检查所有进出路径
5. States — 空状态/加载中/错误/溢出
6. Console — 交互后检查 JS 错误
7. Responsiveness — 移动端视口（如适用）

内容来源：Gstack `issue-taxonomy.md` 适配（去掉 Gstack 专属命令引用）+ 设计规格 §3.3。

- [x] **Step 2: 创建 issue-triage-rules.md**

写入 A/B/C 三类 Issue 分流规则：

| 类型 | 定义 | 判定条件 | 处理方式 |
|------|------|---------|---------|
| A | 客观 + 高置信度 + 可验证 | console error、死按钮、确定性状态 bug；能明确定位根因 | 可进入自动 fix loop |
| B | 客观但低置信度 / 修复面大 | 根因不明、跨模块影响、可能是误判 | 记录 Issue，不自动修 |
| C | 体验 / 产品判断类 | 节奏、奖励感、视觉愉悦度 | 记录 Issue，进入产品裁决 |

附带：
- 判定流程图（文本格式决策树）
- 典型案例（每类 2-3 个例子）
- 与传统"产品裁决"流程的映射说明

内容来源：研究方案 §5 + 设计规格 §3.4。

- [x] **Step 3: 验证**

```bash
ls skill/qa-methodology/taxonomy.md
ls skill/qa-methodology/issue-triage-rules.md
```

- [x] **Step 4: Commit**（在 QAleader repo）

```bash
git add skill/qa-methodology/taxonomy.md skill/qa-methodology/issue-triage-rules.md
git commit -m "新增 QA taxonomy 分类体系和 A/B/C Issue 分流规则"
```

---

### Task 2.5: 在 SKILL.md 中新增执行纪律章节

> 执行地：QAleader repo

**Files:**
- Modify: `skill/qa-methodology/SKILL.md`

- [x] **Step 1: 在 SKILL.md 中新增"执行纪律"章节**

在文件索引之后、使用指引之前，新增两条执行纪律：

**即时落盘纪律**：
- Issue 发现时立即写入报告草稿（severity + category + triageClass + 简述 + 截图引用）
- 不允许先记关键词、session 结束时再补全
- 目的：防止证据遗漏、严重度漂移、复现步骤失真

**源码读取纪律**（三阶段规则）：

| 阶段 | 视角 | 是否读源码 |
|------|------|-----------|
| 问题发现 | 用户视角 | 不读 |
| 分类与归因 | 有限开发视角 | 允许有限读取（辅助 A/B/C 置信度判断） |
| 报告输出 | 用户视角 | 不基于源码给修法承诺 |

内容来源：研究方案 §7.5（即时落盘）+ §8.3（源码读取适配规则）+ 设计规格 §3.5。

- [x] **Step 2: Commit**（在 QAleader repo）

```bash
git add skill/qa-methodology/SKILL.md
git commit -m "qa-methodology skill 新增执行纪律：即时落盘 + 源码读取三阶段规则"
```

---

### Task 3: 创建 Health Score 评分规则 + 报告模板 + baseline schema

> 执行地：QAleader repo

**Files:**
- Create: `skill/qa-methodology/health-score-rubric.md`
- Create: `skill/qa-methodology/templates/qa-report-template.md`
- Create: `skill/qa-methodology/templates/baseline.schema.json`

- [x] **Step 1: 创建 health-score-rubric.md**

写入完整评分规则：

**权重表**：

| Category | 权重 |
|----------|-----|
| Console | 15% |
| Links | 10% |
| Visual | 10% |
| Functional | 20% |
| UX | 15% |
| Performance | 10% |
| Content | 5% |
| Accessibility | 15% |

**Console 分项评分**：
- 0 errors → 100
- 1-3 errors → 70
- 4-10 errors → 40
- 10+ errors → 10

**Links 分项评分**：
- 0 broken → 100
- 每个 broken link → -15（最低 0）

**其余 Category 通用规则**：
- 起始 100 分
- critical → -25
- high → -15
- medium → -8
- low → -3
- 最低 0

**最终分计算**：`score = Σ (category_score × weight)`

内容来源：Gstack health score rubric + 设计规格 §3.5。

- [x] **Step 2: 创建 templates/qa-report-template.md**

写入完整 Markdown 报告模板，包含占位符标记 `{FIELD}`：

```markdown
# QA Report: {APP_NAME}

| Field | Value |
|-------|-------|
| **Date** | {DATE} |
| **Scope** | {SCOPE} |
| **Context Mode** | explore / diff-aware / regression / human-judgment |
| **Intensity** | quick / full |
| **Branch** | {BRANCH} |
| **Commit** | {COMMIT_SHA} |
| **Duration** | {DURATION} |
| **Pages visited** | {COUNT} |

## Health Score: {SCORE}/100

| Category | Score |
|----------|-------|
| Console | {0-100} |
| Links | {0-100} |
| Visual | {0-100} |
| Functional | {0-100} |
| UX | {0-100} |
| Performance | {0-100} |
| Content | {0-100} |
| Accessibility | {0-100} |

## Top 3 Things to Fix
...（完整模板结构）
```

与 Gstack 模板的区别：
- 新增 Context Mode 和 Intensity 元信息
- 新增 Triage Class（A/B/C）标注
- 去掉 Gstack 专属字段（PR, Tier, Framework detection）

内容来源：Gstack `qa-report-template.md` 适配 + 设计规格 §3.6。

- [x] **Step 3: 创建 templates/baseline.schema.json**

写入 JSON schema，与设计规格 §3.7 一致，但使用真实 JSON Schema 格式（`$schema`, `type`, `properties`, `required`）。

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "QA Baseline",
  "type": "object",
  "required": ["date", "scope", "mode", "intensity", "healthScore", "categoryScores", "issues"],
  "properties": {
    "date": { "type": "string", "format": "date" },
    "scope": { "type": "string" },
    "mode": { "type": "string", "enum": ["explore", "diff-aware", "regression", "human-judgment"] },
    "intensity": { "type": "string", "enum": ["quick", "full"] },
    "branch": { "type": "string" },
    "commit": { "type": "string" },
    "healthScore": { "type": "number", "minimum": 0, "maximum": 100 },
    "categoryScores": {
      "type": "object",
      "properties": {
        "console": { "type": "number" },
        "links": { "type": "number" },
        "visual": { "type": "number" },
        "functional": { "type": "number" },
        "ux": { "type": "number" },
        "performance": { "type": "number" },
        "content": { "type": "number" },
        "accessibility": { "type": "number" }
      },
      "required": ["console", "links", "visual", "functional", "ux", "performance", "content", "accessibility"]
    },
    "issues": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "title", "severity", "category", "triageClass"],
        "properties": {
          "id": { "type": "string" },
          "title": { "type": "string" },
          "severity": { "type": "string", "enum": ["P0", "P1", "P2", "P3"] },
          "category": { "type": "string", "enum": ["visual", "functional", "ux", "content", "performance", "console", "accessibility"] },
          "triageClass": { "type": "string", "enum": ["A", "B", "C"] }
        }
      }
    }
  }
}
```

- [x] **Step 4: 验证**

```bash
ls skill/qa-methodology/health-score-rubric.md
ls skill/qa-methodology/templates/qa-report-template.md
ls skill/qa-methodology/templates/baseline.schema.json
```

验证 baseline.schema.json 是合法 JSON：

```bash
node -e "JSON.parse(require('fs').readFileSync('skill/qa-methodology/templates/baseline.schema.json', 'utf8')); console.log('Valid JSON')"
```

- [x] **Step 5: Commit**（在 QAleader repo）

```bash
git add skill/qa-methodology/health-score-rubric.md skill/qa-methodology/templates/
git commit -m "新增 Health Score 评分规则、QA 报告模板和 baseline JSON schema"
```

---

### Task 3.5: 创建 onboarding 工作流 + 编排器模板

> 执行地：QAleader repo
>
> **目的**：交付 spec §3.9 约定的"新项目接入工作流"。本 Task 产出的两个文件是 skill 跨项目复用的核心入口——没有它们，每个新 webapp 项目接入时都要从 MathQuest canonical 复制再改，样本项目的隐式假设会污染新项目。

**Files:**
- Create: `skill/qa-methodology/onboarding.md`
- Create: `skill/qa-methodology/templates/qa-leader-canonical.template.md`

- [x] **Step 1: 创建 onboarding.md**

写入新项目接入工作流。结构（对应 spec §3.9）：

- §1 何时使用（新项目接入 / 既有项目重构 / 样本迁移）
- §2 生成产物（主产物 canonical.md + 环境衍生 `.mdc` / `SKILL.md`）
- §3 必需收集的 7 组项目信息：A 基础识别、B 设计文档、C 用户画像、D 模块划分、E runner 生态、F 产出物路径、G 偏离规则
- §4 7 步工作流：预检 → 自动扫描成草稿 → 与用户交互补齐 → 套模板 → 评审裁剪 → 生成衍生物 → 首轮验收（agent 自动探测 + 用户只确认/补齐 C 与候选项，避免逐项访谈）
- §5 与方法论的解耦要求（canonical 只含项目信息）
- §6 当前可用样本（MathQuest canonical 的分离读法）
- §7 onboarding 自身的迭代规则

内容来源：spec §3.9 + §2.3 + §2.4。

- [x] **Step 2: 创建 canonical 模板**

写入 `templates/qa-leader-canonical.template.md`，带 `{{...}}` 占位符的 10 节结构：

1. 触发条件
2. §1 项目概况
3. §2 目标用户画像
4. §3 模块划分
5. §4 依赖可用性（拆分：§4a 项目运行时工具依赖 + §4b 方法论 skill 依赖）
6. §5 情境 → Runner 映射（项目级覆盖）
7. §6 产出物路径约定
8. §7 缺陷流转规则（拆分：§7a 发现 + §7b 产品裁决三类标准 + §7c 回写）
9. §8 执行编排（§8a 方法论层 + §8b 推荐三层执行骨架 + §8c 项目特有扩展）
10. §9 用户可指定执行范围 + §10 版本维护

模板开头保留一段 HTML 注释，说明使用方式，便于生成后维护者溯源。

**关键约束**：

- 模板本身不复写方法论。所有方法论内容通过 `> 📖 见 qa-methodology/...` 的引用方式出现，不在模板正文里展开。
- §4b 的 skill 依赖清单与 SKILL.md 的"外部 skill 依赖"节 1:1 对应（required 3 项 + recommended 5 项）
- §7b 产品裁决类型固定为三种（接受 / 修复 / 降级跟踪），项目只能扩展不能替换基础三类
- §8b 三层执行骨架（CR → Runner → 拟真人工）是**推荐的但可选**——项目可整层删除（标"本项目不使用本层"），但不应打乱结构。这是本 skill 跨项目复用价值的核心载体

- [x] **Step 3: 更新 SKILL.md（引用 + 外部 skill 依赖节）**

两处改动：

1. **"何时使用本 skill"和"文件索引"两节**：添加对 `onboarding.md` 和 `qa-leader-canonical.template.md` 的引用
2. **新增"外部 skill 依赖"节**（紧邻"与项目编排器的边界"节之前）：
   - Required（3 项）：`agent-as-user-qa` / `visual-screenshot-qa` / Browser Agent（Phase 3+）
   - Recommended（5 项）：`requesting-code-review`（obra） / `code-review` plugin（Claude Code 官方） / `webapp-testing`（Anthropic） / `test-driven-development`（obra） / `verification-before-completion`（obra）
   - 每项注明：用途 + 调用层级 + 缺失时影响或替代方案
   - 依赖检查与装配说明：指向 onboarding §3.E（检查时机）和 canonical §4b（记录位置）

（此步与 Task 1 Step 2 的 SKILL.md 创建合并执行时，可直接把这些纳入初版 SKILL.md；若 Task 1 已执行完毕则本步是追加更新。）

- [x] **Step 4: 验证**

```bash
ls skill/qa-methodology/onboarding.md
ls skill/qa-methodology/templates/qa-leader-canonical.template.md
```

检查：

- 两文件存在
- onboarding.md 的 7 组信息清单与 template 的占位符一一对应（无遗漏字段，无孤立占位符）
- SKILL.md 依赖节的 required/recommended 清单 ↔ onboarding §3.E 扫描依据 ↔ canonical §4b 状态表三方 1:1 对应

- [x] **Step 5: Commit**（在 QAleader repo）

```bash
git add skill/qa-methodology/onboarding.md skill/qa-methodology/templates/qa-leader-canonical.template.md skill/qa-methodology/SKILL.md
git commit -m "新增 onboarding 工作流、canonical 模板（含推荐执行骨架）、SKILL.md 外部依赖节，提供 skill 跨项目复用入口"
```

---

### Task 4: 更新 qa-leader-canonical.md

> 执行地：MathQuest repo（`E:\Projects\MathQuest\`）
>
> **前置条件**：本 Task 修改 MathQuest 的项目编排器，其中会引用方法论 skill。skill 的物理同步由 Task 7 Step 0 在验收门启动前执行；若仅做设计评审、不跑验收门，可先只写引用路径，Task 7 Step 0 届时再执行。

**Files:**
- Modify: `QA/qa-leader-canonical.md`

此任务是核心改动，在现有编排器中插入方法论引用。

- [ ] **Step 1: 在"步骤 0"和"第一层"之间插入"步骤 0.5"**

在 `## 步骤 0：测试用例设计规范` 章节末尾、`## 第一层：Code Review` 之前，插入新章节：

```markdown
---

## 步骤 0.5：确定 QA 情境与执行强度

在设计测试用例之后、执行测试之前，先确定本轮 QA 的两个独立维度。

### 维度一：情境模式（测什么方向）

根据当前任务判断（也可由用户显式指定）：

| 用户指令 / 任务上下文 | 映射情境 |
|----------------------|---------|
| "功能做完了，看看有没有问题" / 新功能首次验证 | `explore` |
| "这个 branch 改了 XXX，验一下" / PR 验证 | `diff-aware` |
| "跑一轮回归" / 封板前 / 版本收束 | `regression` |
| "体验测试" / "拟真 QA" / "看看手感" | `human-judgment` |
| "全量 QA" | `regression` + `human-judgment`（两轮） |

### 维度二：执行强度（测多深）

| 用户指令 / 任务上下文 | 映射强度 |
|----------------------|---------|
| "快速看一下" / 单个小修复后 | `quick` |
| "完整测试" / 阶段验收 / 默认 | `full` |

### 组合查表：情境 × 强度 → runner

两个维度独立判断后，组合查下表确定具体 runner：

> 📖 情境模式详细定义：`~/.cursor/skills/local/qa-methodology/context-modes.md`
> 📖 执行强度详细定义：`~/.cursor/skills/local/qa-methodology/execution-intensity.md`

### 情境 → runner 映射（本项目，Phase 1-2 降级方案）

| 情境 | quick | full |
|------|-------|------|
| `explore` | Playwright 导航首页 + 关键路径 | Playwright 逐页 + agent-as-user-qa 探索（Browser Agent 待 Phase 3） |
| `diff-aware` | Playwright 定向验证变更页面 | Playwright 变更页面 + 关联页面 |
| `regression` | Vitest 跑全量 + Playwright smoke | Vitest + Playwright 完整套件 |
| `human-judgment` | 目标页面拟真体验 | 全生命周期拟真体验 |
```

- [ ] **Step 2: 将"第二层：自动化测试"改名为"第二层：Runner 执行"**

修改章节标题和内容：

```markdown
## 第二层：Runner 执行

覆盖用例表中标记为"自动化"的部分。根据步骤 0.5 确定的情境和强度选择具体 runner/provider。

### Runner/Provider 清单（本项目）

| Runner | 覆盖范围 | 适用情境 |
|--------|---------|---------|
| Vitest | 单元测试：生成器正确性、数据模型、状态机 | regression |
| Playwright | 浏览器测试：用户旅程、交互验证、数据持久化 | explore, diff-aware, regression |
| visual-screenshot-qa | 视觉回归：token 一致性、设计稿对照、多视口 | diff-aware, regression |
| gstack qa-only（可选） | 浏览器通用扫描 | explore |

### 环境适配
（Phase 1 ~ Phase 4 主渠道为 Cursor；Claude Code 环境适配表保留为遗产，在 Claude Code 适配阶段重新核对）
```

- [ ] **Step 3: 扩展缺陷流转规范**

在"发现阶段"的 ISSUE 字段表中新增两个字段：

```markdown
| category | 是 | 分类（visual/functional/ux/content/performance/console/accessibility） |
| 分流类型 | 是 | `A`（客观可修）/ `B`（客观待评估）/ `C`（体验/产品判断） |
```

并在"发现阶段"末尾添加引用：

```markdown
> 📖 Category 和 Severity 定义：`~/.cursor/skills/local/qa-methodology/taxonomy.md`
> 📖 A/B/C 分流规则：`~/.cursor/skills/local/qa-methodology/issue-triage-rules.md`
```

在"产品裁决阶段"之前新增一段：

```markdown
### 自动分流

QA 发现问题后，先按 A/B/C 规则分流：

- **A 类**（客观 + 高置信度 + 可验证）：标注 `分流类型=A`。当前阶段仍走产品裁决流程；Phase 4 启用后可进入自动 fix loop。
- **B 类**（客观但低置信度）：标注 `分流类型=B`，走产品裁决。
- **C 类**（体验 / 产品判断）：标注 `分流类型=C`，走产品裁决。
```

- [ ] **Step 4: 在"执行编排"章节末尾新增汇总步骤**

在现有执行编排流程图之后追加：

```markdown
### 汇总：结构化报告

每轮 QA 完成后，除按现有规范回写文档外，还需产出：

1. **结构化 QA 报告**：按 `~/.cursor/skills/local/qa-methodology/templates/qa-report-template.md` 模板输出，存入 `ProjectManager/QA/<date>-<tag>/qa-report.md`
2. **Baseline JSON**：按 `~/.cursor/skills/local/qa-methodology/templates/baseline.schema.json` 输出，存入 `ProjectManager/QA/<date>-<tag>/baseline.json`
3. **Health Score**：按 `~/.cursor/skills/local/qa-methodology/health-score-rubric.md` 计算，写入报告和 baseline

> 📖 评分规则：`~/.cursor/skills/local/qa-methodology/health-score-rubric.md`
```

更新执行编排流程图为：

```
步骤 0: 设计/更新测试用例
    ↓
步骤 0.5: 确定 QA 情境 + 执行强度
    ↓
第一层: Code Review（可选）
    ↓
第二层: Runner 执行（按情境+强度选 runner）
    ↓
第三层: 拟真人工 QA（对应 human-judgment 情境）
    ↓
汇总: taxonomy 分类 → A/B/C 分流 → Health Score
    → 结构化报告 + baseline JSON
    → 缺陷写入 ISSUE_LIST → 产品裁决 → 文档回写
```

- [ ] **Step 5: 验证 canonical 文件结构完整**

通读修改后的 `QA/qa-leader-canonical.md`，检查：
- 步骤 0.5 位置正确（在步骤 0 和第一层之间）
- 第二层标题已改为"Runner 执行"
- 缺陷流转新增了 category 和分流类型字段
- 汇总步骤位于执行编排末尾
- 所有 methodology 引用路径正确（`~/.cursor/skills/local/qa-methodology/...`，Phase 1 主渠道路径）

- [ ] **Step 6: Commit**（在 MathQuest repo）

```bash
git add QA/qa-leader-canonical.md
git commit -m "更新 qa-leader 编排器：新增情境分流、runner 层抽象、A/B/C 分流和结构化报告"
```

---

### Task 5: 同步 .mdc（Cursor 渠道）

> 执行地：MathQuest repo
>
> **渠道说明**：Phase 1 主渠道为 Cursor，本 Task 只同步 `.cursor/rules/qa-leader.mdc`。MathQuest 侧 `.claude/skills/qa-leader/SKILL.md` 的同步延后到 **Claude Code 适配阶段**（Phase 5 之后）执行，内容模板见下方"[延后] Claude Code 渠道同步步骤"。

**Files:**
- Modify: `.cursor/rules/qa-leader.mdc`

- [ ] **Step 1: 更新 .cursor/rules/qa-leader.mdc**

从 `QA/qa-leader-canonical.md` 复制全部内容，保留现有 frontmatter 不变：

```yaml
---
description: "math-quest 项目 QA Leader 编排器：测试用例设计、三层 QA 流程（Code Review → Runner 执行 → 拟真人工）、缺陷分流与文档回写。触发词：QA、测试、视觉QA、体验测试、拟真QA"
alwaysApply: false
globs:
  - "test-results/**"
  - "ProjectManager/ISSUE_LIST.md"
  - "ProjectManager/Overview.md"
---
```

注意 description 中"自动化"已改为"Runner 执行"。

- [ ] **Step 2: 验证两处内容一致**

确认 `QA/qa-leader-canonical.md` 的正文内容与 `.cursor/rules/qa-leader.mdc` 的正文内容完全一致（仅 frontmatter 不同）。

- [ ] **Step 3: Commit**（在 MathQuest repo）

```bash
git add .cursor/rules/qa-leader.mdc
git commit -m "同步 qa-leader .mdc（Cursor 渠道）：对齐 canonical 新增的情境分流和方法论引用"
```

---

#### [延后] Claude Code 渠道同步步骤（Claude Code 适配阶段启动时回到此处执行）

> 触发时机：Phase 5 Task P5-1 完成后、Claude Code 适配阶段启动时。
> 执行地：MathQuest repo。

- [ ] **Step D1: 更新 `.claude/skills/qa-leader/SKILL.md`**

从 `QA/qa-leader-canonical.md` 复制全部内容，保留现有 YAML frontmatter 不变：

```yaml
---
name: qa-leader
description: |
  math-quest 项目 QA Leader 编排器：测试用例设计、三层 QA 流程
  （Code Review → Runner 执行 → 拟真人工）、缺陷分流与文档回写。
  触发词：QA、测试、视觉QA、体验测试、拟真QA、跑一轮QA、全量测试。
---
```

- [ ] **Step D2: 三方对齐校验**

确认 `QA/qa-leader-canonical.md`、`.cursor/rules/qa-leader.mdc`、`.claude/skills/qa-leader/SKILL.md` 三处正文完全一致（仅 frontmatter 不同）。若 Phase 1 ~ Phase 4 期间 canonical 有增量修改，需把所有增量补到 SKILL.md。

- [ ] **Step D3: Commit**（在 MathQuest repo）

```bash
git add .claude/skills/qa-leader/SKILL.md
git commit -m "同步 qa-leader SKILL.md（Claude Code 渠道）：追平 canonical 的情境分流与方法论引用"
```

---

### Task 6: 更新计划索引

> 执行地：MathQuest repo

**Files:**
- Modify: `ProjectManager/Plan/README.md`

- [ ] **Step 1: 在 Plan/README.md 的实施计划表中添加本计划**

在"Phase 1 优化迭代"区域的计划表中添加一行：

```markdown
| [2026-04-19-qa-methodology-skill-implementation.md](2026-04-19-qa-methodology-skill-implementation.md) | QA Methodology Skill + QA Leader 方法论升级（全 5 Phase 路线图）| ⬜ 待排期 |
```

- [ ] **Step 2: Commit**（在 MathQuest repo）

```bash
git add ProjectManager/Plan/README.md
git commit -m "在计划索引中登记 QA methodology skill 实施计划"
```

---

### Task 7: Phase 1 验收门

> 执行地：MathQuest repo（跑验证之前先执行 Step 0 把三个 skill 同步到 `~/.cursor/skills/local/`）

Phase 1 的所有文件就绪后，必须通过验收门才能进入 Phase 2。

- [ ] **Step 0: 跑 QA 前把三个 skill 从 QAleader repo 同步到 Cursor 全局目录**

> 背景：qa-methodology 还在 QAleader repo 里开发，尚未发布到全局（全局发布是 Phase 5 Task P5-1 做的事）。本 Step 是 Phase 1 ~ Phase 4 期间跑任何 QA 验证前的临时同步动作——让 Cursor 能从 `~/.cursor/skills/local/` 加载到最新的 skill 内容。
>
> **主渠道说明**：Phase 1 只走 Cursor 渠道，同步目标是 `~/.cursor/skills/local/`（用户级全局路径，不是 MathQuest 项目内路径）。Claude Code 渠道的适配延后到 Phase 5 发布前再做。
>
> **不封装脚本的说明**：当前不把下面三条 robocopy 命令封装成 PowerShell 脚本，每次改完 skill 就手动跑三条。未来若觉得手动跑太烦，再回头封装成 `sync-to-cursor-local.ps1`。

**Agent precheck（不可跳过）**：本 Task 的执行地是 MathQuest repo，**在 MathQuest workspace 内无法用 `git rev-parse` 自动查出 QAleader repo 位置**。agent 执行下面 robocopy 之前，必须先问用户确认本机上 QAleader repo 的绝对路径；若用户明确本机即 `E:\Projects\QALeader`，命令才能原样执行，否则把下面三条命令里的 `E:\Projects\QALeader` 全部替换为用户给的实际路径后再执行。详见本文开头"会话交接进度"节的"路径解析"条款。

在 PowerShell 里依次执行（`E:\Projects\QALeader` 按 precheck 结果替换）：

```powershell
robocopy E:\Projects\QALeader\skill\qa-methodology       $HOME\.cursor\skills\local\qa-methodology       /MIR
robocopy E:\Projects\QALeader\skill\agent-as-user-qa     $HOME\.cursor\skills\local\agent-as-user-qa     /MIR
robocopy E:\Projects\QALeader\skill\visual-screenshot-qa $HOME\.cursor\skills\local\visual-screenshot-qa /MIR
```

执行完毕后确认三个目标目录都有最新内容：

```powershell
Get-ChildItem $HOME\.cursor\skills\local\qa-methodology, $HOME\.cursor\skills\local\agent-as-user-qa, $HOME\.cursor\skills\local\visual-screenshot-qa
```

此 Step 不产生 commit。

- [ ] **Step 1: 执行一轮实际 QA session**

**情境选择约束**：Phase 1 期间 `explore` 情境的执行腿（Browser Agent）尚未交付（Phase 3 才补齐），因此验收门**必须选择 Playwright 可直接覆盖的情境**，避免用未交付的能力验证已交付的能力。可选组合：

| 组合 | 适用 | 成本 |
|------|------|------|
| `diff-aware + quick`（**推荐**） | 针对当前 branch 的实际变更走一轮 | 最低 |
| `regression + quick` | 对若干关键路径固化脚本跑一轮 | 低 |
| `human-judgment + quick` | 针对单个目标页面走剧本式体验 | 中（需预先写剧本） |

**不选 `explore`**：直到 Phase 3 Browser Agent 就绪后，Task 9（Phase 3 验收门）再用 `explore + full` 验证。

对 MathQuest 当前版本执行一轮所选情境的 QA：
- 使用 qa-report-template.md 模板输出报告
- 对每个发现的 issue 执行即时落盘（发现时立即写入 severity + category + triageClass + 简述 + 截图）
- 对每个 issue 按 A/B/C 规则分流
- 遵守源码读取三阶段纪律（发现阶段不读、归因阶段有限读、报告不承诺修法）
- 计算 Health Score
- 输出 baseline.json

- [ ] **Step 2: 验收检查清单**

| 检查项 | 通过标准 |
|--------|---------|
| qa-report-template.md 可操作 | 报告模板的每个区块都有内容填入，无"不知道该填什么"的情况 |
| taxonomy 分类可操作 | 每个 issue 都能归入 7 类 category 之一，无模糊地带 |
| severity 映射清晰 | P0-P3 判断无争议 |
| A/B/C 分流可判定 | 每个 issue 都能判定 A/B/C，判定理由可写出 |
| Health Score 可计算 | 加权公式可操作，分数合理 |
| baseline.json 合法 | 符合 baseline.schema.json，可被 JSON parser 解析 |
| 即时落盘纪律可执行 | session 中确实做到了发现时立即落盘，而非事后补写 |
| 源码读取纪律清晰 | 发现阶段确实未读源码；归因阶段读源码有助于分流判断 |

- [ ] **Step 3: 记录验收结论**

在 `ProjectManager/QA/<date>-phase1-gate/` 下存放：
- 验收 QA 报告
- baseline.json
- 验收检查清单结果
- 如有纪律/模板需调整，在此步修改后重新验收

- [ ] **Step 4: Commit**（在 MathQuest repo）

```bash
git add ProjectManager/QA/
git commit -m "Phase 1 验收门通过：首轮结构化 QA 验证方法论可操作性"
```

---

## 四、Phase 2：稳住默认 runner 适配新模式

> 前置条件：Phase 1 全部完成 + 至少 1 轮实际 QA session 验证新流程可操作
> 设计规格参考：Spec §6

### Task P2-1: Playwright 模式化改造

**Files:**
- Modify: 现有 Playwright 测试脚本
- Create: Playwright smoke 子集配置

- [ ] **Step 1: 拆分 Playwright 测试为 smoke / full 两个子集**

根据现有测试脚本，将用例分为：
- `smoke`：首页加载 + 主路径（注册→选题→答题→结算）+ 高风险页面
- `full`：全量用例

通过 Playwright 项目配置或测试标签（`test.describe` 或 `grep`）实现子集选择。

- [ ] **Step 2: 实现 diff-aware 自动范围识别**

创建工具函数或脚本：
1. 从 `git diff <base>...HEAD --name-only` 获取变更文件
2. 按路径映射到受影响页面（维护一份 component→page 映射表）
3. 输出应执行的 Playwright 用例子集

- [ ] **Step 3: 更新 qa-leader-canonical.md 的情境→runner 映射表**

将 Phase 1 的声明式映射表替换为可执行的编排指令：
- `regression + full` → `npx vitest run && npx playwright test`
- `regression + quick` → `npx vitest run && npx playwright test --grep @smoke`
- `diff-aware + full` → 运行 diff-aware 范围识别 → 只跑受影响用例
- `diff-aware + quick` → 只检查变更页面加载 + console

- [ ] **Step 4: 同步 `.cursor/rules/qa-leader.mdc`**（Claude Code 渠道的 `.claude/skills/qa-leader/SKILL.md` 延后到 Claude Code 适配阶段）

- [ ] **Step 5: Commit**

### Task P2-2: 首轮 regression baseline

- [ ] **Step 1: 使用新模板执行一轮完整 regression + full QA**

选择一个稳定版本（建议 master HEAD），执行完整 regression + full 模式 QA：
- 按 qa-report-template.md 模板输出报告
- 按 baseline.schema.json 输出 baseline.json
- 计算 Health Score
- 所有 Issue 标注 category + severity + triageClass

- [ ] **Step 2: 验证即时落盘纪律和源码读取纪律的可操作性**

复盘 session：
- 即时落盘是否做到？遇到什么阻碍？
- 源码读取三阶段规则是否清晰？哪些判断模糊？
- 必要时调整纪律描述

- [ ] **Step 3: 存档首轮 baseline**

```
ProjectManager/QA/<date>-regression-baseline/
├── qa-report.md
├── baseline.json
└── artifacts/
```

- [ ] **Step 4: Commit**

---

## 五、Phase 3：补第一条探索式 runner（Browser Agent）

> 前置条件：Phase 2 完成
> 设计规格参考：Spec §7

### Task P3-1: Browser Agent 技术选型与 PoC

- [ ] **Step 1: 评估实现方案**

对比三种方案（Spec §7.3）：
- A. Node.js + Playwright API 轻量 CLI（推荐）
- B. 移植 Gstack browse
- C. Gstack browse 远程模式

基于当前 Windows 环境和项目依赖，确认最终方案。

- [ ] **Step 2: PoC 验证核心能力**

实现最小 PoC 验证 6 项核心能力（Spec §7.2）：
1. 交互式导航（打开 URL + 点击 + 填写）
2. 页面快照（带标注截图）
3. Console 监控（JS error / network failure）
4. DOM 差异检测
5. 视口切换
6. 状态持久化

PoC 目标：在 MathQuest dev server 上走通"打开首页→点击关卡→答一道题→查 console→截图"的完整流程。

- [ ] **Step 3: Commit PoC**

### Task P3-2: Browser Agent 正式实现

- [ ] **Step 1: 基于 PoC 实现完整 CLI**

按最终选定方案开发。需满足：
- 命令行可调用（供 qa-leader 编排器自动调用）
- 输出格式与 qa-methodology 报告模板兼容
- Windows 原生兼容（不依赖 Bun）

- [ ] **Step 2: 集成到 qa-leader 编排器**

更新 `qa-leader-canonical.md`：
- explore 情境的 runner 从降级方案切换为 Browser Agent
- human-judgment 情境新增 Browser Agent 辅助
- 更新情境→runner 映射表（删除"Phase 1-2 降级方案"列）

- [ ] **Step 3: 更新 qa-methodology skill**

更新 `context-modes.md`：
- 删除"Phase 1-2 当前可用"列
- Browser Agent 成为 explore 和 human-judgment 的默认 runner

- [ ] **Step 4: 端到端验证**

使用 Browser Agent 执行一轮 `explore + full` QA：
- 验证交互式导航、console 监控、截图能力
- 输出结构化报告 + baseline
- 与 Phase 2 baseline 对比

- [ ] **Step 5: 同步 `.cursor/rules/qa-leader.mdc` + Commit**（Claude Code 渠道的 SKILL.md 延后到 Claude Code 适配阶段）

---

## 六、Phase 4：Objective Fix Loop（仅 A 类 Issue）

> 前置条件：Phase 2 完成（可与 Phase 3 并行）
> 设计规格参考：Spec §8

### Task P4-1: Fix Loop 规格落地

- [ ] **Step 1: 在 issue-triage-rules.md 中新增 Fix Loop 规格**

新增章节"A 类 Fix Loop 规格"，包含：
- Fix Loop 流程图（定位→修复→提交→验证→分类→回补测试）
- Fix 状态分类（verified / best-effort / reverted / deferred）
- 安全机制（WTF 启发式 + 15 个硬上限 + B/C 绝不自动修）
- before/after 证据强制要求

- [ ] **Step 2: 扩展 qa-report-template.md**

在报告模板中新增：
- "Fixes Applied" 区块（issue / fix status / commit / files changed）
- "Before/After Evidence" 区块（截图对比）
- "Ship Readiness" 区块（health score delta / fixes applied / deferred count）

- [ ] **Step 3: 扩展 baseline.schema.json**

baseline JSON 新增 `fixes` 数组字段：
```json
"fixes": [{
  "issueId": "ISSUE-NNN",
  "status": "verified|best-effort|reverted|deferred",
  "commit": "string",
  "filesChanged": ["string"]
}]
```

- [ ] **Step 4: Commit**

### Task P4-2: qa-leader 编排器集成 Fix Loop

- [ ] **Step 1: 在 qa-leader-canonical.md 新增"第三层半：A 类修复"**

在第三层（拟真人工 QA）和汇总之间插入：

```
第三层半: A 类修复（可选，仅当存在 A 类 Issue 且用户未指定 report-only 时）
    → 按 severity 降序逐条修复
    → 每个修复：定位→最小修复→原子提交→重新验证→分类
    → 每个 verified 修复回补回归测试
    → 每 5 个修复或每次 revert 后评估 WTF 风险
    → 超过阈值则停止，剩余 A 类降为 B 类
```

- [ ] **Step 2: 扩展缺陷流转规范**

A 类 Issue 的状态流转增加：
- `⬜ 待修复` → `🔧 自动修复中` → `✅ verified` / `⚠️ best-effort` / `↩️ reverted` / `⏸️ deferred`

- [ ] **Step 3: 同步 `.cursor/rules/qa-leader.mdc` + Commit**（Claude Code 渠道的 SKILL.md 延后到 Claude Code 适配阶段）

### Task P4-3: Fix Loop 端到端验证

- [ ] **Step 1: 在实际 QA session 中验证 Fix Loop**

刻意保留 2-3 个 A 类问题（如已知 console error），执行 Fix Loop：
- 验证原子提交、before/after 证据、回归测试回补
- 验证 WTF 启发式在 revert 场景下的表现
- 验证 B/C 类确实不会进入 Fix Loop

- [ ] **Step 2: 复盘调整 + Commit**

---

## 七、Phase 5：Provider 生态扩展

> 前置条件：Phase 3 完成 + qa-methodology skill 经至少 2 个项目验证
> 设计规格参考：Spec §9

### Task P5-1: 发布 qa-methodology 为全局 skill

> 执行地：QAleader repo → 用户机器全局目录
>
> **前提**：qa-methodology skill 经过 MathQuest 至少一轮完整 QA session 验证（spec §2.5 发布条件）。

- [ ] **Step 1: 发布到 Cursor 全局 skill 目录**（三个 skill 都发：qa-methodology、agent-as-user-qa、visual-screenshot-qa）

**Agent precheck（不可跳过）**：本 Task 执行地是 QAleader repo，agent 可以在 QAleader workspace 内用 `git rev-parse --show-toplevel` 自动查出 QAleader repo 绝对路径，把下面命令里的 `E:\Projects\QALeader` 替换为查到的值后再执行。若查出值即 `E:\Projects\QALeader`，命令可原样执行。详见本文开头"会话交接进度"节的"路径解析"条款。

```powershell
robocopy E:\Projects\QALeader\skill\qa-methodology $HOME\.cursor\skills\local\qa-methodology /MIR
robocopy E:\Projects\QALeader\skill\agent-as-user-qa $HOME\.cursor\skills\local\agent-as-user-qa /MIR
robocopy E:\Projects\QALeader\skill\visual-screenshot-qa $HOME\.cursor\skills\local\visual-screenshot-qa /MIR
```

- [ ] **Step 2: [延后] 发布到 Claude Code 全局 skill 目录**

> **本 Step 延后到 Claude Code 适配阶段执行。**
>
> 理由：Phase 1 ~ Phase 4 主渠道策略是"只走 Cursor"，Claude Code 渠道从未在开发/验收闭环内接受过测试，此时直接发布到 `~/.claude/skills/` 没有验收证据支撑。Claude Code 适配阶段启动时再执行。
>
> 适配阶段启动时执行：
>
> ```powershell
> robocopy E:\Projects\QALeader\skill\qa-methodology $HOME\.claude\skills\qa-methodology /MIR
> robocopy E:\Projects\QALeader\skill\agent-as-user-qa $HOME\.claude\skills\agent-as-user-qa /MIR
> robocopy E:\Projects\QALeader\skill\visual-screenshot-qa $HOME\.claude\skills\visual-screenshot-qa /MIR
> ```

- [ ] **Step 3: 过渡副本一致性核对**

> 历史背景：Phase 1 ~ Phase 4 期间，Task 7 Step 0 会反复把三个 skill 从 QAleader repo 手动同步到 `~/.cursor/skills/local/` 作为开发期过渡。Phase 5 Step 1 已经是 Cursor 渠道的正式发布（同一目标目录 `~/.cursor/skills/local/`），过渡副本和正式发布版内容天然一致，无需额外撤除。本 Step 只做一次对账校验即可。
>
> 校验命令：
>
> ```powershell
> robocopy E:\Projects\QALeader\skill\qa-methodology $HOME\.cursor\skills\local\qa-methodology /L /MIR
> ```
>
> （`/L` 只列差异不实际复制）预期输出无差异文件。
>
> 若 MathQuest 项目内部曾经手工放过 `.claude/skills/qa-methodology/` 副本（现行 plan 未涉及此做法，本 Step 默认不执行；仅作为兜底保留）：
>
> ```powershell
> if (Test-Path E:\Projects\MathQuest\.claude\skills\qa-methodology) {
>     Remove-Item E:\Projects\MathQuest\.claude\skills\qa-methodology -Recurse -Force
> }
> ```

- [ ] **Step 4: 验证 MathQuest 仍能引用 skill（走全局路径）**

在 MathQuest 运行一轮 quick QA session，确认 qa-leader 能正确找到 qa-methodology 的全局副本。

- [ ] **Step 5: 在第二个 webapp 项目中验证跨项目通用性**

选择一个非 MathQuest 的 webapp 项目，按 `skill/qa-methodology/onboarding.md` 的 7 步工作流产出该项目的 `qa-leader-canonical.md`（使用 `templates/qa-leader-canonical.template.md`），执行一轮 QA 验证方法论的通用性。

**验证重点**：

- 7 组必需输入是否在真实新项目上都能收集到（若某组卡住，回 Task 3.5 补 onboarding.md §3）
- 模板占位符是否覆盖了所有项目专属字段（若有遗漏字段被迫写到模板外，回 Task 3.5 补 template）
- 首轮 QA 情境选择遵守 Phase 1 验收门约束（不选 `explore`，见 Task 7 Step 1）
- §8b 三层执行骨架是否能套到新项目（整层沿用 / 整层标"本项目不使用本层"两种情况都应能顺畅落地；若结构本身不合身，回 Task 3.5 重评骨架）
- 依赖检查清单（SKILL.md required/recommended ↔ onboarding §3.E 扫描 ↔ canonical §4b 状态表）三方 1:1 对齐在真实环境成立；required 缺失能被正确识别并阻断生成

- [ ] **Step 6: Commit**（在 QAleader repo 记录发布事件）

```bash
git add .  # 若无文件变更可跳过
git commit --allow-empty -m "Phase 5 Task P5-1: 发布 qa-methodology v1.0 到全局 skill 目录"
```

### Task P5-2: 按需扩展 Provider

根据项目类型需求，逐个评估和实现新 provider（Spec §9.2）。每个新 provider 必须：
- 适配 qa-methodology 的情境模式
- 输出符合 qa-report-template.md 格式
- 产出 baseline.json 数据

具体 provider 的设计和实施由需求驱动，不在本计划中预定义。
