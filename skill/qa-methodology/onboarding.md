# 新项目接入工作流 onboarding

本文件定义如何为一个新 webapp 项目生成它专属的 **QA 编排器**（`qa-leader-canonical.md` 或项目自选的等价文件名）。

- 输入 = 项目概况信息 + 本 skill（qa-methodology）
- 输出 = 项目专属编排器 + （可选）环境特定的衍生文件

onboarding 是 qa-methodology skill 的一部分：本 skill 不仅提供方法论，也提供"把方法论落到一个具体项目"的标准化入口。任何新 webapp 项目要使用本 skill，都应通过 onboarding 生成自己的编排器，而不是直接复制样本项目的 canonical 再改。

---

## 1. 何时使用本流程

- 要把 qa-methodology 方法论落到一个新 webapp 项目
- 要为既有项目重构一份更规范的 QA 编排器
- 要把现有样本项目（MathQuest）的 `qa-leader-canonical.md` 抽象迁移到新项目

---

## 2. 生成产物

**主产物**：项目编排器 canonical.md（建议命名 `qa-leader-canonical.md`，路径由项目自选），放在**项目仓库**内。

**衍生产物**（按环境需要）：

| 环境 | 衍生文件 | 生成方式 |
|------|---------|---------|
| Cursor | `.cursor/rules/qa-leader.mdc` | 从 canonical 同步生成 + 环境 frontmatter |
| Claude Code | `.claude/skills/qa-leader/SKILL.md` | 从 canonical 同步生成 + 环境 frontmatter |

衍生文件只是"壳"，正文来源于 canonical。**编辑只改 canonical**。

---

## 3. 必需收集的项目信息（输入清单）

以下 7 组信息是生成 canonical 的必需输入。**7 组里只有 C 组必须由用户主动输入**，其余大多可由 agent 自动探测后让用户确认，不需要逐项访谈。

每组下方用 **采集方式** 标注获取策略：

- **自动探测**：agent 扫描项目即可获得，一般无需用户确认即可进草稿
- **自动候选 + 用户确认**：agent 扫描给出候选，用户确认或修正
- **用户输入**：agent 无从探测，必须向用户提问
- **用户输入 + 默认空**：一般沿用默认，只有用户明确要改才填

### A. 项目基础识别

**采集方式**：自动探测

- 项目名 ← 读 `package.json` 的 `name` 或 `README.md` 标题
- 项目类型（SPA / MPA / 混合 / 移动 web）← 根据框架判断：`next.js` / `remix` → 可能 MPA 或混合；`vite + react/vue` + 无多入口 → SPA；等等
- 代码仓路径 ← 当前工作目录

### B. 设计/需求文档定位

**采集方式**：自动候选 + 用户确认

Agent 扫描以下路径作为候选，让用户确认是否正确或补充：

- Overview 文档 ← 候选：`README.md` / `docs/overview.md` / `docs/OVERVIEW.md` / `ProjectManager/Overview.md`
- Spec 目录 ← 候选：`docs/specs/` / `docs/` / `ProjectManager/Specs/`
- 已知 issue / bug 列表 ← 候选：`ISSUE_LIST.md` / `docs/issues.md` / `ProjectManager/ISSUE_LIST.md` / GitHub Issues（如有 `.github/`）

若无候选命中，直接列空并提示用户是否要创建。

### C. 目标用户画像

**采集方式**：用户输入（agent 无从探测）

- 一句话画像（例如 "6-12 岁小学生，数学能力中等"、"企业后台运维人员"）
- 核心使用场景（1–3 条）

> 用途：`human-judgment` 情境的剧本生成；`agent-as-user-qa` 调用时的角色定义。

### D. 项目模块划分

**采集方式**：自动候选 + 用户确认

Agent 推断候选划分（列出并让用户修正为合适的维度），推断依据：

- 路由表（`src/routes/` / `pages/` / `app/` 目录结构、`react-router` 路由配置）→ 页面维度候选
- `src/modules/` / `src/features/` / `src/components/` 目录结构 → 代码模块维度候选
- README 中功能清单 → 业务流程维度候选

Agent 给出的候选应包含：划分维度推荐 + 每个模块的缩写 + 简短描述草稿，用户只需修改缩写 / 合并 / 拆分 / 补说明。

> 用途：测试用例分组、报告按模块汇总。

### E. 依赖可用性

**采集方式**：自动探测

分两部分扫描：

**E1. 项目运行时工具依赖（库）**

- Playwright ← 查 `package.json` dependencies + 查 `playwright.config.*` 是否存在
- Vitest ← 查 `package.json` dependencies + 查 `vitest.config.*`
- 项目特有库 ← 按 agent 对项目的理解补充

**E2. 方法论 skill 依赖**

检查清单以 [`SKILL.md §外部 skill 依赖`](SKILL.md) 为准（required 3 项 + recommended 5 项）。扫描位置：

- Cursor 环境：`~/.cursor/skills/local/`、项目内 `.cursor/rules/`
- Claude Code 环境：`~/.claude/skills/`、项目内 `.claude/skills/`、`~/.claude/plugins/`（插件）

对每一项填 available / missing，与 canonical §4b 的状态列 1:1 对应。

**缺失处理**：

- **Required 缺失**：提示用户安装或指定替代 skill。未解决前不生成 canonical（或生成时在 §4b 显式标"能力缺口"+ 降级方案，并在 canonical §5 映射表标注相关情境不可执行）
- **Recommended 缺失**：按 SKILL.md 依赖节的"替代方案"列让用户选择沿用替代或延期补齐，记入 canonical §4b

### F. 产出物路径约定

**采集方式**：自动候选 + 用户确认

- 优先沿用项目已存在的目录结构：若已有 `test-results/` / `ProjectManager/QA/` → 沿用
- 否则按默认建议：`QA/reports/`、`QA/baseline.json`、`QA/screenshots/`、`QA/ISSUE_LIST.md`

向用户展示候选方案，确认或指定其他路径。

### G. 偏离默认的规则

**采集方式**：用户输入 + 默认空

默认为"沿用 skill 标准配置、无项目特有扩展"。仅在以下时机询问用户：

- 用户自己提及"这个项目和标准流程不一样"
- Agent 在 §E 扫描到明显异常（例如有 Playwright 但没有 Vitest，且项目不像纯前端）
- 用户在评审 canonical 草稿时主动要求增补

> 原则：**宁缺勿造**。不要为了显得"完整"而凭空编造偏离条目；空表比错表更好维护。

---

## 4. 工作流（agent 引导）

### Step 1: 预检

- 确认项目是 webapp（见 CLAUDE.md 适用范围）。非 webapp 项目拒绝接入。
- 确认本地或全局已能访问 `qa-methodology` skill。

### Step 2: 自动扫描 + 形成草稿

Agent 按 §3 的采集方式自动扫描项目，形成 **onboarding 草稿文件**（`<project>/qa-onboarding-draft.md` 或等价路径）。草稿应包含：

- A / E：agent 直接写入探测结果
- B / D / F：agent 列出 2–3 个候选（从项目结构推断），打上 `【候选，待确认】` 标记
- C：留空并标 `【待用户输入】`
- G：默认空表 + 注释说明"如无偏离沿用默认"

草稿文件是 session 内的持久载体，避免信息丢失。

### Step 3: 与用户交互补齐

把草稿拿给用户，只针对以下三类条目请求用户输入：

1. **C 组**（画像与场景）：纯提问
2. **B / D / F 的候选**：让用户选择 / 修正 / 补充
3. **G 组**：问一句"和标准流程有没有偏离？"，无则跳过

**不要逐项复述 A / E**——它们是自动探测结果，只在用户主动质疑或 agent 探测失败时才需要确认。

若某组必需信息仍无法补齐：
- A / B / F 缺 → 卡住，不生成 canonical
- C / D 缺 → 允许暂填 TBD + 在 canonical 里标记，但 `human-judgment` 情境（依赖 C）在 TBD 状态下不可执行
- E / G 缺 → 默认走 skill 标准配置

### Step 4: 套用模板

读取 [`templates/qa-leader-canonical.template.md`](templates/qa-leader-canonical.template.md)，把草稿中确认过的内容填入对应占位符。所有 `{{...}}` 占位符必须被替换或显式标为"N/A"，不允许遗留原始占位符。

### Step 5: 评审与裁剪

- 对**项目未配备的 runner 能力**，canonical 里应**显式标注"能力缺口"并说明降级方案**，而不是删除对应章节
- 偏离 skill 默认映射的条目，必须写明**偏离理由**（否则未来维护者无法判断是刻意还是遗漏）
- canonical 本身不应重复方法论内容（见 §5 解耦要求）

### Step 6: 同步生成衍生物

按项目使用的 agent 环境生成对应的 `.mdc` 或 `.claude/skills/.../SKILL.md`。衍生物的 frontmatter 声明触发词与 description，正文建议用 `> 📖 规范源：...` 一行引用 canonical 并粘贴 canonical 正文。

如果项目已经有同步脚本（例如 MathQuest 的 `sync-qa-skills.ps1`），复用它。

### Step 7: 首轮验收 QA

按 Phase 1 验收门要求（见 spec §Phase 验收门机制）在新项目上跑一轮 QA。

**情境约束**：Phase 1-2 期间不用 `explore`（执行腿未交付），选 `diff-aware` / `regression` / `human-judgment` 之一。详见 [`browser-capabilities.md`](browser-capabilities.md) §4。

---

## 5. 与方法论 skill 的解耦要求

生成出来的 canonical **只含项目信息**：

- 仓库路径、模块划分、用户画像、产出物约定、runner 可用性
- 对 skill 默认映射的覆盖及理由
- 项目特有的额外执行步骤

canonical **不应含**（这些在 skill 里、canonical 应引用而非复写）：

- 情境模式的完整定义
- 分类体系（taxonomy）的完整定义
- A/B/C 分流规则的完整条目
- Health Score 的评分公式
- 报告结构与 baseline.json schema
- Browser Agent 能力列表

若从样本项目迁移过来时发现 canonical 中混入了方法论内容（例如 MathQuest 早期版本），应在迁移时把这部分外提到 skill，保持新项目 canonical 纯项目化。

---

## 6. 当前可用样本

截至本 skill v1，唯一完整 canonical 样本是 MathQuest 项目的 `QA/qa-leader-canonical.md`。阅读样本时必须区分：

- **项目信息段落**（模块 A–K、用户画像、`ProjectManager/` 路径、"步骤 0：测试用例设计规范"）→ 作为该项目的专属配置
- **方法论段落**（情境模式、triage、评分、报告结构）→ **不应**在新项目 canonical 中复制，应引用 skill

迁移新项目时，先对样本做上述分离，再把项目信息段落重写为新项目对应的内容。

---

## 7. onboarding 自身的迭代

本文件也随 skill 迭代。版本变化时：

- 新增必需信息 → 更新 §3 清单 + template 占位符
- 变更工作流 → 更新 §4 步骤
- 对既有已接入项目，一般不回改其 canonical；若变更涉及"新增必需字段"，在 skill 发布日志中标注，让项目方决定是否补全
