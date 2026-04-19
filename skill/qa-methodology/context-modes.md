# 情境模式 context-modes

一轮 QA 的第一个维度：**测什么方向**。与执行强度（quick / full）独立判断。

四种情境互斥，只选一个；如用户要求"全量 QA"，通常拆成 `regression + human-judgment` 两轮分别执行。

---

## 1. `explore`（探索式）

**目标**：发现问题、理解问题、快速试玩，不预设答案。

**使用时机**：

- 新功能刚做完，还没人完整玩过
- 自己或队友提交的改动不清楚副作用范围
- 新接手一个项目，想建立对当前质量的直觉
- 有"感觉哪里不对但说不清"的模糊信号

**输入要求**：

- 要探索的入口（URL / 模块）
- 已知的既有问题清单（避免重复汇报）
- 不要求提供测试用例表

**输出要求**：

- 发现的所有 issue（按 taxonomy 分类）
- 对每个 issue 的**置信度和可复现性**判断（影响 A/B/C 分流）
- 覆盖到的页面/入口列表
- 即使没发现问题，也要输出"本轮走过哪些路径"

**与其他模式的关系**：

- 与 `regression` 正相反：regression 要求可对比、用例固定；explore 要求自由探索
- 与 `human-judgment` 正交：explore 看客观问题，human-judgment 看主观体验

---

## 2. `diff-aware`（变更感知）

**目标**：围绕本次变更做定向验证。

**使用时机**：

- feature branch 完工前的自测
- PR 验证
- 局部 bugfix 后的确认
- 明确知道改了什么，只想验证"改动本身 + 受影响的邻近区域"

**输入要求**：

- 变更范围（`git diff <base>...HEAD` 或具体文件列表）
- 映射关系（哪些源码文件对应哪些页面/模块），通常由项目编排器维护
- 期望的覆盖半径（只测变更页，还是测变更页+其所有引用方）

**输出要求**：

- 变更直接影响的页面/模块的验证结果
- 变更相邻区域（调用方、共享组件的其他使用点）的抽查结果
- 特别要标注"变更之前这里是什么状态"（必要时参考上轮 baseline）

**与其他模式的关系**：

- `diff-aware + quick` 是 PR 自测的默认形态
- `diff-aware + full` 适合"改了关键基础设施，要测一圈"的情况
- 不替代 `regression`：diff-aware 只看这次改动，不回看历史问题

---

## 3. `regression`（回归式）

**目标**：对比 baseline，识别新增问题、确认消失问题、守住已修 issue。

**使用时机**：

- 版本收束 / 封板前
- 定期的健康度巡检（每周 / 每迭代）
- 重大依赖升级、大范围重构之后
- 想回答"现在比上一轮更好还是更差"

**输入要求**：

- 上一轮的 baseline.json
- 固定的测试用例集（不允许临场自由发挥）
- 明确的对比维度（health score / issue 数 / 分类分布）

**输出要求**：

- 新 baseline.json
- 与上一轮的对比：health score 差值、新增 issue 列表、消失 issue 列表、状态翻转 issue 列表
- 每一条 issue 必须有明确的 category 和 severity（便于分项对比）

**与其他模式的关系**：

- 强依赖上一轮的 baseline。第一次跑时等于"建立 baseline"，无对比内容
- 与 `explore` 互补：regression 守底，explore 开疆
- 回归测试用例本身需要是可重放的，不依赖主观判断

---

## 4. `human-judgment`（人因判断）

**目标**：体验、节奏、表达、目标用户适配度判断——机器难以直接得分的维度。

**使用时机**：

- 拟真 QA / 角色扮演测试
- 设计评审 / 体验走查
- 关键节点的"手感"验收（首次进入、核心交互循环、完成反馈）
- 用户访谈前的自检，确认基本盘立得住

**输入要求**：

- 明确的用户画像或场景剧本（项目编排器提供，不在本 skill 定义）
- 设计意图或体验目标（例如"3 秒内理解游戏目标"）
- 不依赖测试用例表，依赖剧本

**输出要求**：

- 按剧本走完之后的**体验判断**，每条带明确的 severity 与 triageClass
- 几乎所有产出默认归 **C 类**（产品判断），不进自动修复
- 少量明显的客观问题（加载超时、按钮没反应）可归 A/B 类

**与其他模式的关系**：

- 与 `explore` 正交：explore 看客观功能，human-judgment 看主观体验
- 可以套在 `regression` 之上作为第二轮
- 是 A/B/C 分流中 C 类的主要来源

---

## Web 项目推荐 Runner 映射

情境与 runner 解耦，但对于浏览器型 Web 项目，有两类互补 runner：

**Browser Agent（交互式浏览器）** 适合的场景：

- 临时试玩新页面 / 新交互
- 复现"偶发""多步之后才出现"的问题
- 快速看版本有没有明显炸点
- 边操作边查 console / network / 页面状态变化

**自动化测试套件（Playwright / Cypress 等）** 适合的场景：

- 主路径回归（如注册 → 完成核心操作 → 结束反馈）
- 历史 Issue 防回归
- 版本验收清单自动化
- CI 中的自动质量门

### 情境 → 推荐 runner 映射（双列：当前可用 vs 目标）

| 情境 | Phase 1-2 当前可用（Browser Agent 缺位） | Phase 3+ 目标（Browser Agent 就绪后） |
|------|----------------------------------------|---------------------------------------|
| `explore` | Playwright 手动导航 + agent-as-user-qa；能力受限：缺乏实时 console/network 观察与多步状态保持 | **Browser Agent**：交互式导航、实时 console/network、多步状态保持 |
| `diff-aware` | Playwright 定向脚本 | Playwright 为主 + Browser Agent 辅助复杂交互 |
| `regression` | Playwright 回归套件 + Vitest | 同左（Playwright 是此情境的长期主力） |
| `human-judgment` | agent-as-user-qa + visual-screenshot-qa | Browser Agent + agent-as-user-qa |

### Browser Agent 定义

Browser Agent 的能力要求（8 组：导航与会话、页面结构扫描、交互操作、旁路状态查询、截图与视觉、页面诊断、探索便利性、产出归档）由 [`browser-capabilities.md`](./browser-capabilities.md) 单独规范，本文件不再重复列举。

核心要点：
- `explore` 情境必需全部 8 组能力，其中**探索便利性（G 组）**是 Playwright 无法替代的关键差异；
- Phase 1-2 期间 `explore` 情境的能力缺口就是缺少 Browser Agent，Phase 3 的目标是填补此缺口；
- 实现方案由项目自行决定（基于 Playwright API 的轻量 CLI、移植 gstack `/browse` 等），本 skill 不绑定具体实现。

### 项目编排器可覆盖

本表是默认建议。项目编排器（如 `qa-leader-canonical.md`）可根据实际 runner 可用性覆盖映射关系，但需在项目文档中显式说明偏离默认映射的理由。
