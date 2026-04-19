<!--
本文件是 qa-methodology skill 提供的项目编排器模板。

使用方式：
  1. 按 onboarding.md §3 收集 7 组项目信息
  2. 复制本文件到目标项目（建议路径：<project>/QA/qa-leader-canonical.md）
  3. 把所有 {{...}} 占位符替换为具体内容或显式标为 "N/A"
  4. 按 onboarding.md §5 的解耦要求评审，剔除方法论重复内容
  5. 按 onboarding.md §4 Step 5 同步生成 .mdc / SKILL.md 衍生文件

本注释块可以在生成后保留（便于后续维护者溯源），也可以删除。
-->

# {{项目名}} QA Leader 编排器

本文件是 **{{项目名}}** 项目 QA 体系的规范源（canonical source）。Cursor 侧和 Claude Code 侧各自加环境特定 frontmatter 后引用本文件内容。编辑请只改本文件。

> 📖 方法论（情境模式、分类体系、分流规则、评分规则、报告结构、Browser Agent 能力）由 `qa-methodology` skill 定义。本文件只承载项目信息与对 skill 的映射，不复写方法论。

---

## 触发条件

当用户要求以下操作时，启动本编排器：

- "跑一轮 QA" / "全量测试" / "QA 测试"
- "写测试用例" / "设计测试方案"
- "视觉 QA" / "体验测试" / "拟真 QA"
- {{项目特有的触发短语，如无则删除此行}}

---

## 1. 项目概况

| 字段 | 值 |
|------|-----|
| **项目类型** | {{SPA / MPA / 混合 / 移动 web}} |
| **代码仓路径** | {{path}} |
| **Overview 文档** | {{path}} |
| **Spec 目录** | {{path}} |
| **Issue 清单** | {{path}} |

---

## 2. 目标用户画像

- **一句话画像**：{{例如：6-12 岁小学生，数学能力中等}}
- **核心使用场景**：
  1. {{场景 1}}
  2. {{场景 2}}
  3. {{场景 3，如无则删除}}

> 本节供 `human-judgment` 情境剧本生成与 `agent-as-user-qa` 调用参考。

---

## 3. 模块划分

**划分维度**：{{代码模块 / 用户生命周期 / 业务流程 / 页面}}

| 缩写 | 模块名称 | 简述 |
|------|---------|------|
| {{A}} | {{模块名}} | {{一句话说明}} |
| {{B}} | {{...}} | {{...}} |
| ... | ... | ... |

> 用途：测试用例分组、按模块汇总报告、baseline 分模块对比。

---

## 4. 依赖可用性

### 4a. 项目运行时工具依赖（库）

| 工具 | 状态 | 位置 / 说明 |
|------|------|-------------|
| Playwright | {{available / missing}} | {{path or N/A}} |
| Vitest | {{available / missing}} | {{path or N/A}} |
| {{其他项目库}} | {{...}} | {{...}} |

### 4b. 方法论 skill 依赖

> 完整依赖清单见 `qa-methodology/SKILL.md §外部 skill 依赖`。本节只记录本项目的**实际装配状态**。

| skill | 类别 | 状态 | 缺失时影响 |
|-------|------|------|-----------|
| `agent-as-user-qa` | required | {{available / missing}} | `human-judgment` 情境不可执行 |
| `visual-screenshot-qa` | required | {{available / missing}} | 视觉对照类 issue 无法验证 |
| Browser Agent | required (Phase 3+) | {{ready / not-ready}} | `explore` 情境降级到 Playwright |
| `requesting-code-review` (obra) | recommended | {{available / missing}} | Cursor 侧第一层 CR 需替代或跳过 |
| `code-review` plugin (Claude Code 官方) | recommended | {{available / missing}} | Claude Code 侧第一层 CR 需替代或跳过 |
| `webapp-testing` (Anthropic) | recommended | {{available / missing}} | 第二层浏览器测试用 Playwright 裸跑 |
| `test-driven-development` (obra) | recommended | {{available / missing}} | 第二层测试纪律自定义 |
| `verification-before-completion` (obra) | recommended | {{available / missing}} | 第三层证据纪律自定义 |
| {{本项目额外使用的 skill}} | {{...}} | {{...}} | {{...}} |

**能力缺口说明**：{{如有 required skill 未就绪，明确影响；如有 recommended 未装配，说明选择了什么替代方案}}

---

## 5. 情境 → Runner 映射（项目级覆盖）

> 默认映射见 `qa-methodology/context-modes.md` §Web 项目推荐 Runner 映射。本节**只列偏离默认的条目**，与默认一致的不重复。

| 情境 | skill 默认 | 本项目映射 | 偏离理由 |
|------|-----------|-----------|---------|
| {{例：explore}} | {{Browser Agent}} | {{Playwright 手动导航 + agent-as-user-qa}} | {{Phase 1-2 Browser Agent 未就绪}} |

若无偏离，本节写 "沿用 skill 默认映射" 即可。

---

## 6. 产出物路径约定

| 产出 | 路径 |
|------|------|
| QA 报告 | {{path，例：`ProjectManager/QA/<date>/` 或 `test-results/<phase>/`}} |
| Issue 清单更新 | {{path}} |
| baseline.json | {{path}} |
| 截图证据 | {{path}} |
| 测试用例表（若项目使用） | {{path or N/A}} |

---

## 7. 缺陷流转规则

### 7a. 发现阶段

QA 发现问题后，按 skill 的 [`issue-triage-rules.md`](../../qa-methodology/issue-triage-rules.md) 分流并立即落盘到 {{Issue 清单路径}}。每条 issue 至少包含：

| 字段 | 说明 |
|------|------|
| 编号 | `ISSUE-{NNN}`，递增 |
| severity | P0 / P1 / P2 / P3（见 skill taxonomy） |
| category | 7 类之一（见 skill taxonomy） |
| triageClass | A / B / C（见 skill issue-triage-rules） |
| 来源 | 哪一层发现的（CR / Auto / Manual）+ 用例 ID（如适用） |
| 现象 | 客观描述看到了什么 |
| 用户感知 | 对用户体验的影响 |
| 状态 | 见 §7b |

### 7b. 产品裁决阶段

本骨架提供三种标准裁决类型，项目可直接沿用或扩展：

| 裁决类型 | 状态变更 | 后续动作 |
|---------|---------|---------|
| **接受**（产品决策不修复） | `✅ 按产品决策接受` | 记录产品结论；下轮用例移除该场景的 FAIL 预期 |
| **修复** | `⬜ 待修复` → 修复后改为 `✅ 已修复` | 进入修复排期；下轮用例添加回归验证 |
| **降级 / 跟踪** | 调整优先级，保持 `⬜ 待评估` | 保留为增强项持续跟踪 |

**项目特有的裁决扩展**：{{如本项目有额外裁决类型（例如"延期到下版本""转交给第三方处理"等），在此添加；否则删除本段}}

### 7c. 回写要求

裁决后同步更新：{{Overview 路径}}、{{Issue 清单}}、{{QA 计划文件}}、{{QA 结果报告}}。

---

## 8. 执行编排

### 8a. 情境 × 强度 × runner（方法论层）

情境 × 强度 × runner 的选择由 skill 方法论决定（见 `qa-methodology/context-modes.md` 与 `execution-intensity.md`）。agent 按用户指令判定情境与强度，再按 §5 的映射选 runner。

### 8b. 三层执行结构（推荐骨架，可选）

> **状态**：本骨架是 qa-methodology 从 MathQuest 实战抽出的推荐执行结构，对**典型 webapp 项目**有跨项目复用价值。项目可整层沿用、整层替换或整层删除（在下方标 "本项目不使用本层" 即可）。

```
第一层: Code Review（可选）
    ↓
第二层: Runner 执行（必选）
    ↓
第三层: 拟真人工 QA（可选）
    ↓
汇总: 缺陷分流 → Issue 清单 → 产品裁决 → 回写文档
```

#### 第一层：Code Review

**目的**：写测试之前先过一遍静态代码质量，降低后两层的无效用例。

**环境适配**：

| 环境 | 调用 skill / plugin |
|------|---------------------|
| Cursor | `requesting-code-review`（obra/superpowers） |
| Claude Code | `code-review` plugin（官方） |

**关注重点（项目填）**：{{例如：架构合规、死代码、类型安全、命名一致性；若本项目第一层不跑，写 "本项目不使用本层"}}

#### 第二层：Runner 执行

**目的**：覆盖自动化可达的用例（对应情境 `diff-aware` / `regression`，或 `explore` 在 Phase 3 Browser Agent 就绪后）。

**Runner / skill 组合**：

| 维度 | Runner / skill | 备注 |
|------|----------------|------|
| 单元测试 | Vitest | |
| 浏览器测试 | Playwright（引用 `webapp-testing`） 或 Browser Agent（Phase 3+） | 选其一 |
| 视觉回归 | `visual-screenshot-qa` | required |
| 测试纪律 | `test-driven-development`（obra） | recommended |

**本项目的覆盖范围（项目填）**：

- Vitest：{{例如：生成器正确性、数据模型、状态机；若不用 Vitest，写 "N/A"}}
- 浏览器测试：{{例如：用户旅程、交互验证、数据持久化}}
- 视觉回归：{{例如：UI 修复后的 token 一致性、设计稿对照}}

#### 第三层：拟真人工 QA

**目的**：覆盖机器难以打分的维度（对应情境 `human-judgment`）。

**skill 组合**：

| skill | 用途 |
|-------|------|
| `agent-as-user-qa` | 四栏协议、PASS/FAIL/RISK 判定、执行纪律 |
| `visual-screenshot-qa` | 设计稿对照的视觉验证场景 |
| `verification-before-completion`（obra） | 证据纪律：每条判定必须附带证据 |

**本项目的执行要求（项目填）**：

1. 目标用户画像（见 §2）
2. 批次大小：{{例如：每批 10–20 条用例}}
3. {{其他项目特定约定；若本项目第三层不跑，写 "本项目不使用本层"}}

#### 层间切片规则

用户可指定跳过某层，例如：

- "只跑自动化" = 跳过第一层 + 第三层
- "只做体验测试" = 跳过第一层 + 第二层
- "全量 QA" = 三层依次执行
- "视觉回归" = 只跑第二层的视觉回归部分

### 8c. 项目特有的额外步骤

{{如项目在 8b 骨架之外还需要额外步骤（例如 MathQuest 的 "步骤 0：测试用例设计规范"、某些项目的 "数据准备"），在此添加。

每条额外步骤须说明：
- 它在标准流程的哪一步之前/之后执行
- 它的输入和输出
- 为什么不是方法论层面的步骤（= 为什么不进 skill）

如无项目特有步骤，本节写 "无"}}

---

## 9. 用户可指定的执行范围

除 §8b 的层间切片（只跑自动化 / 只做体验测试 / 全量 QA）外，本项目还支持以下切片维度：

- **按模块切片**：例如 "只测模块 {{X}}" / "只测模块 {{A, B}}"
- **按情境切片**：例如 "只跑回归" / "只做 diff-aware 验证本次改动"
- **按强度切片**：例如 "quick 扫一下" / "full 巡检"
- {{本项目特有的切片维度；若无则删除此行}}

agent 按用户指令映射到 `(情境, 强度, 层级, 模块)` 四元组后执行。

---

## 10. 版本与维护

- **本 canonical 的生成时间**：{{date}}
- **基于的 qa-methodology skill 版本**：{{version，如 v1.0}}
- **首轮验收 QA 报告**：{{path or "待执行"}}
- **最近一次 canonical 调整**：{{date + reason，或 "无"}}

> skill 升级时按 `qa-methodology/onboarding.md` §7 处理本 canonical 的兼容性。
