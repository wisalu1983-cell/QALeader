# 健康度评分 health-score-rubric

一轮 QA 的**综合健康度**计算方法。目标：把散落的 issue 列表浓缩成一个 0-100 的单值，便于跨轮对比，但不把该分值作为硬 KPI。

---

## 权重表

本 skill 默认使用以下权重。总和 100%。项目编排器可在**声明并说明理由**的前提下调整权重，但应保持 console + functional + accessibility ≥ 50% 的基本盘。

| Category | 权重 |
|----------|-----|
| `console` | 15% |
| `functional` | 20% |
| `ux` | 15% |
| `accessibility` | 15% |
| `visual` | 10% |
| `performance` | 10% |
| `links` | 10% |
| `content` | 5% |

### 关于 `links`

链接健康度从 `functional` 类中抽离作为独立计分项。动机：

- 死链是最容易被机器客观识别的问题，单独计分避免被稀释
- 多数 QA runner 能独立产出"检查了多少个 link、多少个 broken"的确定性数据

若项目的 runner 暂不具备独立 link 检查能力，可将 `links` 权重并入 `functional`（变成 30%）并在报告中注明。

---

## 分项评分规则

每个 category 起始 100 分，按该 category 内的 issue 按 severity 扣分，最低 0 分。

### 通用扣分规则（适用于 6 类：functional / ux / accessibility / visual / performance / content）

| Severity | 扣分 |
|----------|------|
| P0 (critical) | -25 |
| P1 (high) | -15 |
| P2 (medium) | -8 |
| P3 (low) | -3 |

计算公式：`category_score = max(0, 100 - Σ per_issue_deduction)`

### 特殊扣分规则：`console`

console 类按"错误数量"阶梯式扣分，不按 severity 逐条扣（因为 console error 往往成串出现，逐条扣会双重惩罚）：

| Console error 数量 | 分值 |
|-------------------|------|
| 0 | 100 |
| 1-3 | 70 |
| 4-10 | 40 |
| 11+ | 10 |

注：只计 error，不计 warning（warning 若升级为 issue 归入其他 category）。

### 特殊扣分规则：`links`

links 类按"坏链数量"线性扣分：

- 起始 100 分
- 每个 broken link → -15 分
- 最低 0 分

计算公式：`links_score = max(0, 100 - 15 × broken_link_count)`

---

## 最终分计算

```
score = Σ (category_score × weight)
```

展开形式：

```
score = console × 0.15
      + functional × 0.20
      + ux × 0.15
      + accessibility × 0.15
      + visual × 0.10
      + performance × 0.10
      + links × 0.10
      + content × 0.05
```

结果四舍五入为整数。理论上限 100，下限 0。

---

## 示例

### 示例 1：小问题不少，但不阻塞

一轮 explore + full QA 发现：

- 3 条 console error
- 2 条 P2 functional issue（表单校验弱、状态未持久化）
- 1 条 P0 accessibility issue（modal 焦点陷阱）
- 4 条 P3 visual issue（对齐、间距）

分项分：

| Category | 计算 | 分 |
|----------|-----|---|
| console | 3 errors → 70 | 70 |
| functional | 100 - 2×8 | 84 |
| ux | 无 issue | 100 |
| accessibility | 100 - 25 | 75 |
| visual | 100 - 4×3 | 88 |
| performance | 无 issue | 100 |
| links | 无坏链 | 100 |
| content | 无 issue | 100 |

最终分：`70×0.15 + 84×0.20 + 100×0.15 + 75×0.15 + 88×0.10 + 100×0.10 + 100×0.10 + 100×0.05`
= `10.5 + 16.8 + 15 + 11.25 + 8.8 + 10 + 10 + 5`
= **87 分**

### 示例 2：核心流程坏了

一轮 regression + full 发现：

- 1 条 P0 functional（注册流程白屏）
- 1 条 P1 functional（支付提交后状态丢失）
- 8 条 console error

分项分：

| Category | 计算 | 分 |
|----------|-----|---|
| console | 8 errors → 40 | 40 |
| functional | 100 - 25 - 15 | 60 |
| 其余 | 无 issue 或按权重省略 | 100 |

最终分 ≈ `40×0.15 + 60×0.20 + 100×(0.15+0.15+0.10+0.10+0.10+0.05)`
= `6 + 12 + 65`
= **83 分**

对比：两轮的分数近似，但示例 2 的**核心流程崩了**，示例 1 的问题都可绕过。这是 health score 单值化的固有缺陷。

---

## Health Score 的正确用法

### 正确用法

- **跨轮对比**：同一 scope 下相邻两轮的分数差，用于观察质量趋势
- **分项趋势**：关注每个 category 的分数变化，而不只是总分
- **警示线**：如总分下降 >5、或任一 category 下降 >15，需要复盘这轮发生了什么

### 错误用法（反模式）

- **作为发版硬门槛**："必须 ≥85 才能发" —— 会驱动"调权重"或"避免记录 issue"的逆向行为
- **跨 scope 对比**：不同 scope 的 issue 密度天然不同，分值不可比
- **单次就下判断**：一轮 QA 的分数是快照，不是结论。需要 3-5 轮建立 baseline 趋势线后才有解读价值
- **替代 A/B/C 分流决策**：分数高不意味着"没问题不用修"，分数低也不意味着"必须全部修完"

### 与 baseline 的配合

Health score 与 baseline.json 配对使用：

- **首轮**：建立 baseline，分数只是一个参考值
- **第二轮起**：关注 `score_delta` 和 `per_category_delta`，比关注绝对值更重要
- **regression 情境下的特殊规则**：regression 报告必须列出"消失的 issue 数"和"新增的 issue 数"，仅看分数差会忽略 issue 的"此消彼长"

---

## 与其他评分体系的边界

本 skill 不包含：

- **性能分**的细分（FCP / LCP / CLS 等）— 这些是 Lighthouse / Web Vitals 的职责，可在 `performance` 类下通过 issue 记录，但不在本 skill 重新打分
- **可访问性分**的细分（axe-core 规则级别）— 同上，在 `accessibility` 类下通过 issue 记录
- **代码质量分** / **测试覆盖率** — 不属于 QA 结果，属于工程健康度，在本 skill 范围外
