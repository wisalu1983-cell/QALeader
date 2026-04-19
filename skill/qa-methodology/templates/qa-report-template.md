# QA Report: {APP_NAME}

| Field | Value |
|-------|-------|
| **Date** | {DATE} |
| **Scope** | {SCOPE} |
| **Context Mode** | explore / diff-aware / regression / human-judgment |
| **Intensity** | quick / full |
| **Branch** | {BRANCH} |
| **Commit** | {COMMIT_SHA} ({COMMIT_DATE}) |
| **Duration** | {DURATION} |
| **Pages visited** | {COUNT} |
| **Screenshots** | {COUNT} |

---

## Health Score: {SCORE}/100

| Category | Score | Weight |
|----------|-------|--------|
| Console | {0-100} | 15% |
| Functional | {0-100} | 20% |
| UX | {0-100} | 15% |
| Accessibility | {0-100} | 15% |
| Visual | {0-100} | 10% |
| Performance | {0-100} | 10% |
| Links | {0-100} | 10% |
| Content | {0-100} | 5% |

> 📖 评分规则见 `qa-methodology/health-score-rubric.md`

---

## Top 3 Things to Fix

1. **{ISSUE-NNN}: {title}** — {一句话描述} ({severity}, {category}, triage={A/B/C})
2. **{ISSUE-NNN}: {title}** — {一句话描述} ({severity}, {category}, triage={A/B/C})
3. **{ISSUE-NNN}: {title}** — {一句话描述} ({severity}, {category}, triage={A/B/C})

---

## Console Health

| Error 信息 | 出现次数 | 首次观察位置 |
|-----------|---------|-------------|
| {error message} | {N} | {URL / 路径} |

---

## Summary

按 severity 统计：

| Severity | Count |
|----------|-------|
| P0 (critical) | 0 |
| P1 (high) | 0 |
| P2 (medium) | 0 |
| P3 (low) | 0 |
| **Total** | **0** |

按 triage class 统计：

| Triage | Count |
|--------|-------|
| A (客观可修) | 0 |
| B (客观待评估) | 0 |
| C (体验/产品判断) | 0 |

---

## Issues

> 每个 issue 在发现时立即落盘。session 末尾只做补全与合并，不允许从零回忆。

### ISSUE-001: {短标题}

| Field | Value |
|-------|-------|
| **Severity** | P0 / P1 / P2 / P3 |
| **Category** | visual / functional / ux / content / performance / console / accessibility |
| **Triage Class** | A / B / C |
| **URL / 入口** | {path} |

**Description（描述）:**
{现象是什么；期望如何；实际如何。只写观察到的事实，不承诺修法。}

**Repro Steps（复现步骤）:**

1. Navigate to {URL}
   ![Step 1](screenshots/issue-001-step-1.png)
2. {Action}
   ![Step 2](screenshots/issue-001-step-2.png)
3. **Observe:** {问题现象}
   ![Result](screenshots/issue-001-result.png)

**Triage 判定理由:**
{为什么判为 A/B/C。A 类说明最小修改范围；B 类说明不确定性来源；C 类说明主观维度。}

---

### ISSUE-002: {...}
（重复以上结构）

---

## Regression Compare（仅 regression 情境填写）

| 指标 | Baseline | 本轮 | Delta |
|------|---------|------|-------|
| Health score | {N} | {N} | {+/-N} |
| Console errors | {N} | {N} | {+/-N} |
| P0 count | {N} | {N} | {+/-N} |
| P1 count | {N} | {N} | {+/-N} |
| 总 issue 数 | {N} | {N} | {+/-N} |

**Fixed since baseline（已消失的 issue）:**
- ISSUE-NNN (baseline) — {一句话说明为什么消失了}

**New since baseline（新增的 issue）:**
- ISSUE-NNN (本轮) — {一句话说明}

**Flipped（状态翻转的 issue）:**
- ISSUE-NNN — severity {X → Y} / triage {X → Y}，原因 {...}

---

## Ship Readiness（可选）

| 指标 | 值 |
|------|-----|
| Health score | {before} → {after} ({delta}) |
| Issues found | N |
| A 类（可自动修） | N |
| B 类（待评估） | N |
| C 类（产品裁决） | N |
| Deferred（本轮不处理） | N |

---

## Fixes Applied（Phase 4 启用后填写）

> Phase 1 阶段该章节保持空白或删除。

| Issue | Fix Status | Commit | Files Changed |
|-------|-----------|--------|---------------|
| ISSUE-NNN | verified / best-effort / reverted / deferred | {SHA} | {files} |

### Before/After Evidence

#### ISSUE-NNN: {title}

- **Before:** ![Before](screenshots/issue-NNN-before.png)
- **After:** ![After](screenshots/issue-NNN-after.png)

---

## 方法论引用

- 情境模式定义：`qa-methodology/context-modes.md`
- 执行强度定义：`qa-methodology/execution-intensity.md`
- 分类体系：`qa-methodology/taxonomy.md`
- 分流规则：`qa-methodology/issue-triage-rules.md`
- 评分规则：`qa-methodology/health-score-rubric.md`
- baseline schema：`qa-methodology/templates/baseline.schema.json`

---

## 说明

- 所有占位符 `{...}` 在使用时替换为实际值
- 不适用的章节（如 regression 对比、fixes applied）可整段删除
- 报告存放位置由项目编排器规定，不在本模板约束范围内
