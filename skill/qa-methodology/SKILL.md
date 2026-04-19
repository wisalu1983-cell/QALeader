---
name: qa-methodology
description: |
  通用 QA 方法论：情境模式、执行强度、分类体系、健康度评分、Issue 分流规则、
  结构化报告与 baseline。不含任何项目专属内容，设计为可跨项目复用。
  由项目级 QA 编排器（如 qa-leader）引用调用，不直接触发。
---

# qa-methodology

本 skill 定义一套与具体项目解耦的 QA 方法论。它不规定"在哪个项目的哪个目录下跑哪个命令"，只规定：

- 一轮 QA 要分几个维度来定位（情境 × 强度）
- 发现的问题怎么分类、怎么打分、怎么分流
- 报告和 baseline 产出成什么形状
- 在执行过程中必须守住哪些纪律

具体的 runner 选择、产出路径、文档回写规则由引用本 skill 的**项目编排器**决定（例如 `qa-leader-canonical.md`）。

---

## 何时使用本 skill

本 skill **不直接被 trigger 触发**。它作为方法论底座被项目级 QA 编排器引用：

- 当你在执行 QA 任务并需要确定情境与强度 → 读 [`context-modes.md`](context-modes.md) 与 [`execution-intensity.md`](execution-intensity.md)
- 当你要给一个已发现的问题分类 → 读 [`taxonomy.md`](taxonomy.md)
- 当你要决定一个问题是否能进入自动修复 → 读 [`issue-triage-rules.md`](issue-triage-rules.md)
- 当你要给一轮 QA 打健康分 → 读 [`health-score-rubric.md`](health-score-rubric.md)
- 当你要输出最终报告或 baseline → 读 [`templates/qa-report-template.md`](templates/qa-report-template.md) 与 [`templates/baseline.schema.json`](templates/baseline.schema.json)
- 当你要为**新 webapp 项目**生成它专属的 QA 编排器 → 读 [`onboarding.md`](onboarding.md) 与 [`templates/qa-leader-canonical.template.md`](templates/qa-leader-canonical.template.md)
- 当你要搞清 Browser Agent 执行腿需要哪些能力 → 读 [`browser-capabilities.md`](browser-capabilities.md)

---

## 术语表

| 术语 | 含义 |
|------|------|
| **context mode（情境模式）** | 本轮 QA 的方向。四选一：`explore` / `diff-aware` / `regression` / `human-judgment`。 |
| **execution intensity（执行强度）** | 本轮 QA 的深度。二选一：`quick` / `full`。与情境独立。 |
| **taxonomy（分类体系）** | 7 类 category（visual / functional / ux / content / performance / console / accessibility）+ 4 级 severity（P0 / P1 / P2 / P3）。 |
| **triage class（分流类型）** | A / B / C 三类。A = 客观+高置信度+可验证；B = 客观但低置信度；C = 体验/产品判断。 |
| **health score（健康分）** | 每个 category 0-100 分按权重加权得到总分 0-100。 |
| **baseline** | 一轮 QA 的结构化快照（JSON），包含 health score、分项分、issue 列表，用于与后续轮对比。 |

---

## 文件索引

| 文件 | 用途 |
|------|------|
| [`context-modes.md`](context-modes.md) | 4 种 QA 情境模式的定义、使用时机、与 runner 的关系 |
| [`execution-intensity.md`](execution-intensity.md) | quick / full 两种强度的定义 + 情境 × 强度矩阵 |
| [`browser-capabilities.md`](browser-capabilities.md) | Browser Agent 执行腿的 8 组必需能力（webapp 专用） |
| [`taxonomy.md`](taxonomy.md) | 7 类 category、4 级 severity、逐页检查清单 |
| [`issue-triage-rules.md`](issue-triage-rules.md) | A / B / C 三类 Issue 分流规则 + 判定流程 |
| [`health-score-rubric.md`](health-score-rubric.md) | 分项评分公式 + 权重 + 最终分计算 |
| [`onboarding.md`](onboarding.md) | 新 webapp 项目接入工作流：必需输入清单 + 生成步骤 |
| [`templates/qa-report-template.md`](templates/qa-report-template.md) | 结构化 QA 报告模板 |
| [`templates/qa-leader-canonical.template.md`](templates/qa-leader-canonical.template.md) | 项目编排器 canonical.md 模板（含占位符） |
| [`templates/baseline.schema.json`](templates/baseline.schema.json) | baseline JSON Schema |

---

## 执行纪律

以下两条纪律是方法论的一部分，不是项目编排器的建议。任何基于本 skill 执行的 QA session 都必须遵守。

### 即时落盘纪律

**Issue 发现时立即写入报告草稿，不允许先记一个关键词、session 结束时再回忆补全。**

这条纪律防止三类信息退化：

- **证据遗漏**：截图 / console 输出在后续操作中被覆盖
- **严重度漂移**：回忆时对问题严重程度的判断会整体偏软
- **复现步骤失真**：多步操作的记忆随时间衰减

具体要求：

1. 每发现一个 issue，立即在报告文件中写入最小闭环的一行：`severity + category + triageClass + 一句话描述 + 截图引用`
2. 然后再继续下一步测试
3. session 末尾只做"补全细节、合并重复、打分"，不允许"从零回忆 issue 列表"

### 源码读取纪律（三阶段规则）

QA 的本质是用户视角验证，但分流判断需要开发视角辅助。按 QA 执行的三个阶段采用不同策略：

| 阶段 | 视角 | 是否读源码 | 原因 |
|------|------|-----------|------|
| **问题发现** | 用户视角 | 不读 | 以用户感知为准，避免"知道实现就不觉得是 bug"的偏见 |
| **分类与归因** | 有限开发视角 | 允许有限读取 | 辅助判断 A/B/C 分流的置信度（例如确认是否真的是 console error vs 已知 warning） |
| **报告输出** | 用户视角 | 不基于源码给修法承诺 | 报告记录"观察到什么"和"影响是什么"，不承诺"改哪行代码" |

修法承诺属于 Fix Loop（A 类修复通道）的职责，与 QA 报告分离。

---

## 外部 skill 依赖

本 skill 的方法论要完整落地，依赖以下外部 skill / plugin。**onboarding 时逐项检查；缺 required 时 skill 降级到不完整状态，缺 recommended 时 canonical 需给出替代方案**。

### Required（方法论必需）

| skill | 用途 | 在哪一层调用 | 缺失时影响 |
|-------|------|-------------|-----------|
| `agent-as-user-qa` | 拟真人工 QA 的四栏协议、PASS/FAIL/RISK 判定、执行纪律 | 第三层；情境 `human-judgment` | 无法执行 `human-judgment` 情境 |
| `visual-screenshot-qa` | 设计稿对照的视觉验证 | 第二层视觉回归 + 第三层视觉验证 | 视觉对照类 issue 无法验证，退化为主观判断 |
| Browser Agent（Phase 3+ 由本 repo 交付） | 可命令级反馈、持久化浏览器 session、元素引用 | 第二层；情境 `explore` | `explore` 情境降级为 Playwright 裸跑，失去交互式探索能力 |

### Recommended（canonical 默认调用）

| skill / plugin | 来源 | 用途 | 替代方案（缺失时） |
|----------------|------|------|-------------------|
| `requesting-code-review` | obra/superpowers | Cursor 侧第一层 CR | Claude Code 用下一行的 plugin；两个都缺则跳过第一层 |
| `code-review` plugin | Claude Code 官方 | Claude Code 侧第一层 CR | Cursor 用上一行的 skill；两个都缺则跳过第一层 |
| `webapp-testing` | Anthropic 官方 skills | Playwright 浏览器测试的规范封装 | Playwright 裸跑（失去规范约束） |
| `test-driven-development` | obra/superpowers | 第二层的测试纪律 | 沿用项目自定义测试纪律 |
| `verification-before-completion` | obra/superpowers | 第三层的证据纪律（每条判定附证据） | 沿用项目自定义证据规则 |

### 依赖检查与装配

- **onboarding 阶段**：新项目接入时，按本表逐项检查本机装配状态，填入项目 canonical §4b。参见 [`onboarding.md`](onboarding.md) §3.E。
- **运行时**：canonical §4b 的状态表决定每一层是否可执行；required 缺失时 agent 应明确告知用户，不应静默跳过。
- **版本升级**：本 skill 升级时若增删 required / recommended 项，需在依赖检查清单 + canonical 模板 §4b + onboarding §3.E 三处同步。

---

## 与项目编排器的边界

本 skill **不包含**：

- 任何具体项目的模块划分、用户画像、Spec 路径
- 任何产出物的绝对路径（如 `ProjectManager/QA/...` 或 `test-results/...`）
- 任何项目特定的文档回写规则

这些留在项目编排器（如 `qa-leader-canonical.md`）里。本 skill 只负责"方法论该是什么样"。

---

## 语言

本 skill 所有文件以简体中文书写。
