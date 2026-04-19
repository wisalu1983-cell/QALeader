# QA Leader 方法论升级设计规格

**日期**: 2026-04-19
**状态**: 生效
**范围**: 全 5 Phase 完整方案（Phase 1 先行落地，Phase 2-5 为后续阶段规格）
**研究来源**: `.research/2026-04-18-gstack-qa-absorption-plan.md`

---

## 1. 目标

吸收 Gstack QA 方法论的结构化能力，优化现有 `qa-leader` 编排器：

1. 引入 QA 情境模式（explore / diff-aware / regression / human-judgment）
2. 引入执行强度（quick / full）
3. 引入统一 Issue 分类体系（taxonomy）
4. 引入 Health Score 与 baseline 对比机制
5. 引入 A/B/C 三类 Issue 分流规则
6. 标准化 QA 报告模板

**不做的事**：不引入 Gstack browse 运行时本身；不直接 vendor Gstack 代码。

### 分阶段总览

| Phase | 目标 | 核心产出 | 前置条件 |
|-------|------|---------|---------|
| 1 | 架构骨架与规范 | qa-methodology skill + qa-leader 改造 | 无 |
| 2 | 稳住默认 runner 适配新模式 | Playwright 支持 quick/diff-aware/regression/full | Phase 1 完成 |
| 3 | 补第一条探索式 runner | Windows 可用的 Browser Agent（explore + human-judgment 执行腿） | Phase 2 完成 |
| 4 | Objective Fix Loop（仅 A 类） | 自动修复通道 + before/after 证据 + 回归测试回补 | Phase 2 完成 |
| 5 | Provider 生态扩展 | 更多 runner/provider；非浏览器项目支持 | Phase 3 完成 |

### Phase 验收门机制

每个 Phase 完成后必须通过验收门才能进入下一 Phase。验收门 = 执行一轮实际 QA session，验证该 Phase 引入的所有新能力可正常工作。

| Phase | 验收门内容 |
|-------|----------|
| 1 | 使用新 qa-report-template.md 执行一轮 QA（任意情境+强度），验证：taxonomy 分类可操作、Health Score 可计算、baseline.json 可输出、即时落盘纪律可执行、A/B/C 分流可判定 |
| 2 | 分别执行 regression+full 和 diff-aware+quick 各一轮，验证：Playwright 模式化切换正常、diff-aware 范围识别准确、baseline 对比可生成 |
| 3 | 使用 Browser Agent 执行 explore+full 一轮，验证：交互式导航、console 监控、截图、DOM 差异检测均可用；与 Phase 2 baseline 对比 |
| 4 | 刻意保留 2-3 个 A 类问题，执行 Fix Loop，验证：原子提交、before/after 证据、回归测试回补、WTF 启发式停止 |
| 5 | 在第二个项目中执行一轮 QA，验证 qa-methodology skill 的跨项目通用性 |

---

## 2. 架构：编排器 + 方法论 skill

### 2.1 分层设计

| 层 | 位置 | 职责 | 可复用性 |
|---|---|---|---|
| 方法论 skill | `.claude/skills/qa-methodology/` | 通用 QA 方法论：情境模式、taxonomy、评分规则、报告格式、分流规则 | **跨项目通用**（不含任何项目专属内容） |
| 项目编排器 | `QA/qa-leader-canonical.md` | 项目特有的测试模块(A-K)、用户画像、Spec 引用、产出物路径、文档回写规则；引用 qa-methodology skill | 项目专属 |
| SKILL 适配 | `.claude/skills/qa-leader/SKILL.md` / `.cursor/rules/qa-leader.mdc` | 合并编排器内容 + 环境专属 frontmatter | 环境专属 |

### 2.2 文件结构

```
.claude/skills/qa-methodology/       # ← 新建：通用方法论 skill（项目级内测）
├── SKILL.md                         # skill 入口：方法论概述 + 术语表 + 使用指引
├── context-modes.md                 # 4 种 QA 情境模式定义
├── execution-intensity.md           # quick / full 执行强度
├── taxonomy.md                      # 7 类 category + 4 级 severity
├── issue-triage-rules.md            # A/B/C 三类 Issue 分流规则
├── health-score-rubric.md           # 分项评分 + 权重 + 计算公式
└── templates/
    ├── qa-report-template.md        # 结构化 QA 报告模板
    └── baseline.schema.json         # baseline JSON 约定

QA/
├── qa-leader-canonical.md           # 项目编排器（改：引用 qa-methodology skill）
├── qa-system-self-test.md           # 已有，不动
└── sync-qa-skills.ps1               # 已有，不动
```

### 2.3 skill 关系

```
qa-methodology skill（通用方法论，不含项目内容）
    ↑ 引用
qa-leader skill（项目编排器，引用 qa-methodology）
    ↓ 同步生成
.cursor/rules/qa-leader.mdc
```

qa-leader 的 SKILL.md 在触发条件中指导 agent：执行 QA 时先读 qa-methodology skill 获取方法论，再按 qa-leader 的项目编排执行。

### 2.4 解耦原则

qa-methodology skill 内**禁止**出现：
- 任何 MathQuest 专属内容（模块 A-K、用户画像、Spec 路径）
- 任何项目专属的产出物路径（`ProjectManager/`、`test-results/`）
- 任何项目专属的文档回写规则

这些全部留在 qa-leader-canonical.md 中。

### 2.5 演进路径

1. **当前**：`.claude/skills/qa-methodology/` 存放在项目 `.claude/` 下，跟随项目仓库
2. **验证通过后**：移至 `~/.claude/skills/qa-methodology/` 成为全局 skill
3. **成熟后**：可发布为独立 skill plugin

---

## 3. qa-methodology skill 各模块设计

### 3.1 context-modes.md — 四种 QA 情境模式

| 情境 | 目标 | 使用时机 |
|------|------|----------|
| `explore` | 发现问题、理解问题、快速试玩 | 功能刚完成、问题尚未成形 |
| `diff-aware` | 围绕本次变更做定向验证 | feature branch、局部修复后 |
| `regression` | 对比 baseline，识别新增/消失问题 | 版本收束、封板前 |
| `human-judgment` | 体验、节奏、表达、适龄性判断 | 拟真 QA、设计评审 |

设计原则：情境和 runner 解耦。文件定义情境语义和推荐 runner 类型，项目编排器可覆盖。

#### Web 项目推荐 Runner 映射

Web 项目有两类互补的 runner，按情境选择：

**Browser Agent（交互式浏览器）**：适合探索式、发现式、需要实时观察的场景
- 临时试玩新页面/新交互
- 复现"偶发""多步之后才出现"的问题
- 快速看版本有没有明显炸点
- 边操作边查 console / network / 页面状态变化

**自动化测试套件（Playwright / Cypress 等）**：适合固化检查、守住质量的场景
- 注册→答题→结算等主路径回归
- 历史 Issue 防回归
- 版本验收清单自动化
- CI 中的自动质量门

情境→推荐 runner 映射：

| 情境 | Phase 1-2 当前可用 | Phase 3+ 目标（Browser Agent 就绪后） |
|------|-------------------|---------------------------------------|
| `explore` | Playwright 手动导航 + agent-as-user-qa（能力受限：缺乏实时 console/network 观察） | Browser Agent：交互式导航，实时 console/network，多步状态保持 |
| `diff-aware` | Playwright 定向脚本 | Playwright 为主 + Browser Agent 辅助复杂交互 |
| `regression` | Playwright 回归套件 + Vitest | 同左（Playwright 是此情境的长期主力） |
| `human-judgment` | agent-as-user-qa + visual-screenshot-qa | Browser Agent + agent-as-user-qa |

**Browser Agent 定义**：基于 Playwright/Chromium 的交互式浏览器 agent，能维持会话状态、边操作边查 console/network/页面变化、支持多步骤探索。Gstack `/browse` 是参考实现，但本项目将在 Phase 3 独立实现 Windows 兼容版本，不直接依赖 Gstack 运行时。

项目编排器可根据实际 runner 可用性覆盖上述默认映射。Phase 1-2 期间 explore 情境存在能力缺口（无 Browser Agent），Phase 3 的目标就是填补此缺口。

### 3.2 execution-intensity.md — 执行强度

| 强度 | 时间预期 | 覆盖范围 | 典型场景 |
|------|---------|---------|---------|
| `quick` | 30秒-2分钟 | smoke / spot check | 改了一个小 bug 后快速确认 |
| `full` | 5-15分钟 | 完整巡检 / 完整批次 | 阶段验收、版本封板 |

情境 × 强度 组合示例：`explore + quick` = 快速摸查；`regression + full` = 完整回归。

### 3.3 taxonomy.md — 分类体系

**7 类 Category**（项目无关）：

| Category | 典型子项 |
|----------|---------|
| `visual` | 布局异常、图片缺失、z-index 错误、字体颜色不一致、动画卡顿、对齐问题 |
| `functional` | 死链、死按钮、表单校验缺失、状态未持久化、竞态条件 |
| `ux` | 导航混乱、缺少加载指示器、交互延迟无反馈、错误信息不明确、死胡同 |
| `content` | 拼写语法错误、占位文本残留、文本截断、标签错误、空状态缺失 |
| `performance` | 页面加载 >3s、滚动卡顿、布局抖动、过多网络请求 |
| `console` | JS 异常、网络请求失败(4xx/5xx)、废弃警告、CORS 错误 |
| `accessibility` | 缺少 alt 文本、表单标签缺失、键盘导航不可用、焦点陷阱、对比度不足 |

**Severity 映射**（保留项目已有 P 系语言）：

| 项目表达 | 语义 | Gstack 等价 | 定义 |
|---------|------|-----------|------|
| P0 | 阻塞核心流程 | critical | 死按钮、崩溃、数据丢失 |
| P1 | 主要功能异常 | high | 功能不可用，无 workaround |
| P2 | 有问题但可绕过 | medium | 功能可用但体验差 |
| P3 | 细节瑕疵 | low | 对齐、拼写、微小视觉问题 |

### 3.4 issue-triage-rules.md — A/B/C 分流

| 类型 | 定义 | 判定条件 | 处理方式 |
|------|------|---------|---------|
| **A** | 客观 + 高置信度 + 可验证 | console error、死按钮、确定性状态 bug；agent 能明确定位根因 | 可进入自动 fix loop（Phase 4 启用后）；Phase 1 阶段仅标注，不执行 |
| **B** | 客观但低置信度 / 修复面大 | 根因不明、跨模块影响、可能是误判 | 记录 ISSUE，不自动修；等人工评估 |
| **C** | 体验 / 产品判断类 | 节奏、奖励感、视觉愉悦度、表达适龄性 | 记录 ISSUE，进入产品裁决 |

与现有缺陷流转的关系：当前"产品裁决"流程对应 B+C 类。A 类是新增的"可自动修复"通道（Phase 1 只定义规则）。

### 3.5 执行纪律（SKILL.md 或独立文件）

#### 3.5.1 即时落盘纪律

吸收自 Gstack qa-only 的核心纪律（研究方案 §7.5）：

> **Issue 发现时立即写入报告草稿，不要等 session 末尾再回忆。**

这条纪律防止三类信息退化：
- **证据遗漏**：截图/console 输出在后续操作中被覆盖
- **严重度漂移**：回忆时对问题严重程度的判断偏移
- **复现步骤失真**：多步操作的记忆随时间衰减

具体要求：每发现一个 issue，立即在报告文件中写入 severity + category + triageClass + 简述 + 截图引用，然后继续测试。不允许先记一个关键词、session 结束时再补全。

#### 3.5.2 源码读取纪律

改编自 Gstack qa-only 的 report-only 规则（研究方案 §8.3），适配为三阶段规则：

| 阶段 | 视角 | 是否读源码 | 原因 |
|------|------|-----------|------|
| **问题发现** | 用户视角 | 不读 | 以用户感知为准，避免"知道实现就不觉得是 bug"的偏见 |
| **分类与归因** | 有限开发视角 | 允许有限读取 | 辅助判断 A/B/C 分流的置信度（例如确认是否真的是 console error vs 已知 warning） |
| **报告输出** | 用户视角 | 不基于源码给修法承诺 | 报告记录"观察到什么"和"影响是什么"，不承诺"改哪行代码"（修法属于 Phase 4 fix loop） |

### 3.6 health-score-rubric.md — 健康度评分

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

每个 category 起始 100 分，按 severity 扣分（P0: -25, P1: -15, P2: -8, P3: -3），最低 0。

最终分 = Σ (category_score × weight)。

### 3.7 templates/qa-report-template.md

固定结构：

```
元信息（日期、范围、情境模式、执行强度、环境、分支、提交）
Health Score 总分 + 分项表
Top 3 Things to Fix
Console Health 摘要
Summary 统计（severity × count）
Issues 详细条目（每条含 severity/category/描述/复现步骤/截图）
A/B/C 分类标注
Regression 对比区块（仅 regression 模式时填写）
```

与现有报告的关系：不取代现有批次报告，作为汇总层叠加。

**新旧报告并存规则**：已有报告（如 `full-qa-results.md`、`visual-qa-results.md`）保留原格式不改。本规格生效后的新 QA 产出统一使用 qa-report-template.md 格式。不要求回溯迁移历史报告。

### 3.8 templates/baseline.schema.json

```json
{
  "date": "YYYY-MM-DD",
  "scope": "string",
  "mode": "explore|diff-aware|regression|human-judgment",
  "intensity": "quick|full",
  "branch": "string",
  "commit": "string",
  "healthScore": "number (0-100)",
  "categoryScores": {
    "console": "number (0-100)",
    "links": "number (0-100)",
    "visual": "number (0-100)",
    "functional": "number (0-100)",
    "ux": "number (0-100)",
    "performance": "number (0-100)",
    "content": "number (0-100)",
    "accessibility": "number (0-100)"
  },
  "issues": [
    {
      "id": "ISSUE-NNN",
      "title": "string",
      "severity": "P0|P1|P2|P3",
      "category": "visual|functional|ux|content|performance|console|accessibility",
      "triageClass": "A|B|C"
    }
  ]
}
```

存放位置：`ProjectManager/QA/<date>-<tag>/baseline.json`。

---

## 4. qa-leader-canonical.md 改动

### 4.1 新增内容

在现有结构中插入：

**步骤 0.5：确定 QA 情境与执行强度**（新增，位于步骤 0 之后）
- 情境模式（测什么方向）和执行强度（测多深）是**两个独立维度**，分别判断后组合查 runner 映射表
- 引用 `qa-methodology/context-modes.md` 和 `qa-methodology/execution-intensity.md`

**第二层改名+扩展**：从"自动化测试"改为"runner 执行"
- 新增 runner/provider 分流矩阵（情境 → runner 映射表）
- 现有 Vitest/Playwright/visual-screenshot-qa 成为具体 provider

**缺陷分流扩展**：
- 在现有"发现阶段"中新增 category 和 triageClass 字段
- ISSUE 条目新增 `| category | ... |` 和 `| 分流类型 | A/B/C |`
- A 类标注"可自动修复"但 Phase 1 不执行

**新增汇总步骤**：
- 输出结构化报告（引用 `methodology/templates/qa-report-template.md`）
- 输出 baseline JSON（引用 `methodology/templates/baseline.schema.json`）
- 存入 `ProjectManager/QA/<date>-<tag>/`

### 4.2 不变的部分

- 步骤 0 的测试用例表结构（ID、模块划分 A-K、预期体验列）
- 第一层 Code Review 的环境适配和关注重点
- 第三层拟真人工 QA 的 skill 调用和执行要求
- 产品裁决的三种裁决类型（接受 / 修复 / 降级跟踪）
- 回写要求（Overview.md、ISSUE_LIST.md 等）
- 产出物目录结构 test-results/{phase}/

### 4.3 改动后的执行编排

```
步骤 0: 设计/更新测试用例
    ↓
步骤 0.5: 确定 QA 情境（explore/diff-aware/regression/human-judgment）
         + 执行强度（quick/full）                               ← 新增
    ↓
第一层: Code Review（可选）
    ↓
第二层: runner 执行                                             ← 改名
    → 按情境+强度选择 runner/provider
    → Vitest / Playwright / visual-screenshot-qa 等作为 provider
    ↓
第三层: 拟真人工 QA（对应 human-judgment 情境）
    ↓
汇总: 
    → 按 taxonomy 分类每个发现（category + severity）          ← 新增
    → 按 A/B/C 分流规则标注每个 Issue                         ← 新增
    → 计算 Health Score                                       ← 新增
    → 输出结构化报告 + baseline JSON                          ← 新增
    → 缺陷写入 ISSUE_LIST → 产品裁决 → 文档回写（不变）
```

---

## 5. 影响范围

### 5.1 需要修改的文件

| 文件 | 改动类型 |
|------|---------|
| `QA/qa-leader-canonical.md` | 扩展：新增步骤 0.5、第二层改名、缺陷分流扩展、汇总步骤 |
| `.claude/skills/qa-leader/SKILL.md` | 同步：从 canonical 重新生成 |
| `.cursor/rules/qa-leader.mdc` | 同步：从 canonical 重新生成 |
| `ProjectManager/Specs/_index.md` | 登记本 Spec |

### 5.2 需要新建的文件

| 文件 | 用途 |
|------|------|
| `.claude/skills/qa-methodology/SKILL.md` | skill 入口：方法论概述 + 使用指引 |
| `.claude/skills/qa-methodology/context-modes.md` | 情境模式定义 |
| `.claude/skills/qa-methodology/execution-intensity.md` | 执行强度定义 |
| `.claude/skills/qa-methodology/taxonomy.md` | Issue 分类体系 |
| `.claude/skills/qa-methodology/issue-triage-rules.md` | A/B/C 分流规则 |
| `.claude/skills/qa-methodology/health-score-rubric.md` | 健康度评分规则 |
| `.claude/skills/qa-methodology/templates/qa-report-template.md` | 报告模板 |
| `.claude/skills/qa-methodology/templates/baseline.schema.json` | baseline JSON schema |

### 5.3 不需要改动的文件（Phase 1）

- 所有 `src/` 源代码
- 所有 `test-results/` 已有产物
- `ProjectManager/QA/` 下已有 QA 报告
- `QA/qa-system-self-test.md`
- `QA/sync-qa-skills.ps1`

---

## 6. Phase 2：稳住默认 runner 适配新模式

### 6.1 目标

让现有 Playwright + Vitest 流程支持 Phase 1 定义的 4 种情境模式和 2 种执行强度。不引入新 runner，只调整现有 runner 的使用方式。

### 6.2 产出

| 产出 | 说明 |
|------|------|
| Playwright 脚本模式化 | 现有 Playwright 脚本按 quick/full 拆分；diff-aware 模式根据 `git diff` 自动确定测试范围 |
| qa-leader 情境→runner 映射表落地 | `qa-leader-canonical.md` 中的映射表从规范描述变为可执行编排逻辑 |
| 首轮 regression baseline | 使用新报告模板和 baseline schema 完成至少 1 轮完整 QA，产出首份 baseline.json |
| 即时落盘纪律验证 | 在实际 QA session 中验证落盘纪律的可操作性，必要时调整 |

### 6.3 核心改动

**Playwright 模式适配**：

| 模式组合 | Playwright 行为 |
|---------|----------------|
| `regression + full` | 跑全量 Playwright 测试套件 + Vitest；输出 baseline.json；与上轮 baseline 对比 |
| `regression + quick` | 仅跑 smoke 子集（首页 + 主路径 + 已知高风险页面） |
| `diff-aware + full` | 从 `git diff` 提取变更文件 → 映射到受影响页面 → 只跑这些页面的 Playwright 用例 |
| `diff-aware + quick` | 仅检查变更页面能否正常加载 + console 无新增 error |
| `explore + full` | Playwright 逐页导航 + agent-as-user-qa 完整探索（Phase 1-2 的 explore 降级方案） |
| `explore + quick` | Playwright 导航首页 + 5 个关键入口 + console 检查 |
| `human-judgment + full` | 直接调用 agent-as-user-qa + visual-screenshot-qa（不改变） |
| `human-judgment + quick` | 目标页面定向体验（不改变） |

**diff-aware 自动范围识别**：
1. `git diff <base>...HEAD --name-only` 获取变更文件列表
2. 按文件路径映射到受影响页面（组件→页面映射表由 qa-leader 维护）
3. 只对受影响页面执行测试

### 6.4 前置条件

- Phase 1 全部完成
- 至少经过 1 轮使用新模板的手工 QA 验证新流程可操作

### 6.5 启动条件

Phase 1 完成且 qa-methodology skill 经过至少一次实际 QA session 验证。

---

## 7. Phase 3：补第一条探索式 runner（Browser Agent）

### 7.1 目标

为 `explore` 和 `human-judgment` 情境补上独立的执行能力。Phase 1-2 期间这两个情境使用 Playwright 手动导航作为降级方案，Phase 3 补上真正的交互式浏览器 agent。

### 7.2 Browser Agent 能力定义

Browser Agent 需要支持以下能力（参考 Gstack `/browse`，但不直接依赖 Gstack 运行时）：

| 能力 | 说明 | Gstack 对应 |
|------|------|------------|
| 交互式导航 | 打开 URL、点击元素、填写表单、维持会话状态 | `goto`, `click`, `fill` |
| 页面快照 | 带元素标注的截图，用于 AI 视觉分析 | `snapshot -i -a` |
| Console 监控 | 实时查看 JS error / warning / network failure | `console --errors` |
| DOM 差异检测 | 操作前后 DOM 变化比对 | `snapshot -D` |
| 视口切换 | 桌面/平板/手机视口 | `viewport` |
| 状态持久化 | 跨操作维持登录态和页面状态 | session 机制 |

### 7.3 实现策略

| 方案 | 优劣 | 推荐 |
|------|------|------|
| A. 基于 Playwright API 封装轻量 CLI | 不引入新运行时；Windows 原生兼容；功能子集足够 | **推荐** |
| B. 移植 Gstack browse 到 Windows | 功能完整；但 Bun 依赖 + 跨平台适配成本高 | 备选 |
| C. 使用 gstack browse 远程模式 | 需要额外服务器；增加架构复杂度 | 不推荐 |

推荐方案 A：用 Node.js + Playwright API 写一个轻量 CLI，提供上述 6 项核心能力。不需要完整复现 Gstack browse 的全部功能，只需满足 explore 和 human-judgment 情境的最低要求。

### 7.4 与 qa-methodology skill 的关系

Phase 3 完成后：
- `context-modes.md` 中 explore 和 human-judgment 的"Phase 1-2 当前可用"列可删除
- `qa-leader-canonical.md` 的情境→runner 映射表更新为使用 Browser Agent
- 新增 Browser Agent 的使用文档（可作为 methodology skill 的扩展或独立 skill）

### 7.5 前置条件

- Phase 2 完成（Playwright 模式化已稳定）
- 项目仍为浏览器产品型（若转为 API/系统型项目，此 Phase 替换为 state-log-protocol explorer）

---

## 8. Phase 4：Objective Fix Loop（仅 A 类 Issue）

### 8.1 目标

将 Gstack `/qa` 的 fix loop 思想引入，但严格限定在 **A 类 Issue**（客观 + 高置信度 + 可验证）上。

### 8.2 Fix Loop 流程

```
发现 A 类 Issue
    ↓
定位源码（允许读源码，因为已过分类阶段）
    ↓
最小修复（只改直接相关文件）
    ↓
原子提交：fix(qa): ISSUE-NNN — 简述
    ↓
重新验证（导航到受影响页面，截取 before/after 证据）
    ↓
分类修复结果
    ↓
回补回归测试（仅 verified 状态）
```

### 8.3 Fix 状态分类

| 状态 | 定义 | 后续动作 |
|------|------|---------|
| `verified` | 重新验证确认修复生效，无新增问题 | 保留提交；回补回归测试 |
| `best-effort` | 修复已应用但无法完全验证（如需特定 auth 状态） | 保留提交；标注风险 |
| `reverted` | 修复引入回归 → `git revert HEAD` | 恢复原状；Issue 标记为 deferred |
| `deferred` | 无法在当前 session 修复（跨模块/需架构改动） | 不动代码；Issue 保留为 B 类待评估 |

### 8.4 安全机制

- **WTF 启发式**（吸收自 Gstack /qa §8f）：每 5 个修复或每次 revert 后评估风险指数
- **硬上限**：单次 QA session 最多 15 个 A 类修复（本项目规模较小，Gstack 的 50 上限过高）
- **B/C 类绝不自动修**：即使 agent 有信心，B/C 类问题必须走产品裁决
- **before/after 证据强制**：每个 verified 修复必须附带截图对比

### 8.5 回归测试回补

每个 `verified` 修复必须回补一条回归测试：
- 匹配项目现有测试风格（Vitest 或 Playwright）
- 测试文件命名：`{module}.regression-{NNN}.test.ts`
- 包含归因注释：`// Regression: ISSUE-NNN — {描述} // Found by /qa on {日期}`

### 8.6 对 qa-methodology skill 的影响

- `issue-triage-rules.md` 新增 "A 类 Fix Loop 规格" 章节
- `templates/qa-report-template.md` 新增 "Fixes Applied" 和 "Before/After Evidence" 区块
- `health-score-rubric.md` 新增 baseline → final 对比规则

### 8.7 前置条件

- Phase 2 完成（runner 模式化已稳定）
- Phase 3 不是硬前置（Fix Loop 不依赖 Browser Agent，可与 Phase 3 并行）

---

## 9. Phase 5：Provider 生态扩展

### 9.1 目标

在情境分流骨架和第一条 explorer runner 稳定后，扩展更多 provider 以支持更多项目类型和更深的测试覆盖。

### 9.2 潜在扩展方向

| Provider | 适用项目类型 | 覆盖情境 |
|----------|------------|---------|
| Playwright（当前） | 浏览器产品 | regression, diff-aware |
| Browser Agent（Phase 3） | 浏览器产品 | explore, human-judgment |
| State-log-protocol explorer | 系统/Agent 项目 | explore（通过状态/日志/协议替代浏览器） |
| API contract tester | API 服务 | regression, diff-aware |
| Visual regression（Chromatic 等） | 设计系统/组件库 | regression |
| Performance profiler | 性能敏感应用 | explore（性能维度） |

### 9.3 设计原则

- 新 provider 必须适配 qa-methodology 的情境模式和 taxonomy
- 报告输出必须符合 qa-report-template.md 格式
- baseline.json 格式不变，新 provider 只是提供数据的来源不同
- qa-leader（项目编排器）通过 runner 映射表选择 provider，qa-methodology skill 本身不绑定

### 9.4 前置条件

- Phase 3 完成（至少有一条 explorer runner 经过验证）
- qa-methodology skill 经过至少 2 个项目的验证

---

## 10. 风险与边界

### 10.1 风险

- 如果过早把 fix loop 扩大到 B/C 类问题，容易引入误修
- 如果 Browser Agent 实现与 Gstack runtime 强耦合，Windows 环境会放大维护成本
- 如果 health score 过早被当作硬 KPI，可能遮蔽项目真正重视的体验判断

### 10.2 边界

本方案明确不主张：
- 直接 vendor Gstack 进项目主流程
- 当前就在 Windows 环境里部署 Gstack browse 作为正式依赖
- 把所有 Issue 都改造成自动修复驱动

本方案主张的核心路线：
- **先立分情境 QA 的骨架，再按项目类型补不同的探索式执行腿**
