# Browser Agent 能力清单 browser-capabilities

本文件定义 qa-methodology skill 对 **Browser Agent 执行腿** 的能力要求。

- 参考来源：gstack `/browse` 的实战能力组
- 约束范围：webapp 类项目的 QA（见 CLAUDE.md 适用范围）
- 实现无关：本文件只规定"需要什么能力"，不规定"用什么技术实现"。实现方案在 `docs/specs/2026-04-19-qa-leader-methodology-upgrade-design.md` §7.3 讨论

---

## 1. 为什么需要单独的 Browser Agent 执行腿

Playwright 这类批量脚本 runner 适合**已知要测什么**的场景（回归、定向验证）：先写脚本，批量执行，一次性看结果。

而**"边试边看"**类探索场景的节奏不一样——需要持久浏览器会话、指令级反馈、agent 基于每步结果即时决策下一步。这在 gstack 里是 `/browse` 承担的事。

本 skill 把这组能力抽象为 "Browser Agent 执行腿"。两类 runner 互补，不是替代。

---

## 2. 必需能力（8 组）

下列能力组是 `explore` 和 `human-judgment` 情境所必需。`regression` / `diff-aware` 情境对这些能力依赖较弱，用 Playwright 即可覆盖（见 §4）。

### A. 导航与会话

- 打开 URL、刷新、后退
- 跨多次操作维持同一浏览器实例与页面状态
- 登录态保持（cookie / localStorage / storageState 跨命令延续）

> **不纳入**：handoff / resume（让真人接管浏览器处理 2FA / CAPTCHA / 线上 OAuth）。个人项目通常跑 localhost，不对接真实 OAuth 或 CAPTCHA 场景，此能力属于超出当前范围的工程成本。若未来某 webapp 项目对接线上 OAuth，再按需补入本清单。

### B. 页面结构扫描

- 列出当前页面的可交互元素（按 ref / label 引用，而非完整 selector）
- 查询当前 URL、title、viewport
- 让 agent 在一次调用里拿到"现在能做什么"的全貌，避免逐个试探 selector

### C. 交互操作

- 点击、填写、提交、键盘输入
- 通过 §B 得到的元素 ref 定位，便于 agent 基于扫描结果决策
- 每次操作返回即时反馈（是否成功、是否触发导航、是否弹层）

### D. 旁路状态查询

- 随时查询 console 日志（errors / warnings / info）
- 随时查询 network 请求（失败、慢请求、状态码）
- 与主操作流并行，不阻断操作节奏

### E. 截图与视觉

- 完整页面截图
- 带元素标注的截图（ref 框选，用于 AI 视觉分析）
- 视口切换（桌面 / 平板 / 手机）

> **注**：精细视觉比对（token 对照、设计稿回归）由 `visual-screenshot-qa` skill 承担，本执行腿只需能产出原始截图与标注图。两者边界由 skill-roles.md（Phase 1 待补）定义。

### F. 页面诊断

- 操作前后的 DOM 差异比对
- 发生变化的元素摘要（用于识别"按了按钮但页面没响应""弹层被挡住"类问题）

### G. 探索便利性（关键差异）

- 反复打开同一 URL 不重启整个 chromium 实例
- 命令级反馈：每条命令执行后立即返回结果，而非批量脚本跑完一次性看日志
- 允许 agent 按"试 → 看 → 决策 → 再试"的节奏循环，每步最多几百毫秒

> 这一组是与 Playwright 默认使用模式的核心区别。Playwright 理论上可以模拟，但启动/关闭开销大、无法自然保留状态、命令链写死在脚本里无法即时分支。

### H. 产出归档

- 每次截图、console 记录能导出到文件系统
- 执行轨迹（操作序列 + 截图 + console + network）可以整理进 QA 报告

---

## 3. Playwright 与 Browser Agent 的能力对比

| 能力组 | Playwright | Browser Agent（Phase 3） |
|--------|-----------|--------------------------|
| A. 导航与会话 | ✓ | ✓（持久实例上更顺手） |
| B. 结构扫描 | 可做，需自写 | ✓（默认返回） |
| C. 交互操作 | ✓ | ✓ |
| D. 旁路状态查询 | 批量读，非并行 | ✓（命令级） |
| E. 截图与视觉 | ✓ | ✓ |
| F. 页面诊断 | 需自写 | ✓（内建） |
| G. 探索便利性 | ✗（批量脚本模型不契合） | ✓（核心差异） |
| H. 产出归档 | 脚本自控 | ✓（自动） |

**关键结论**：G 是 `explore` 情境真正不能缺的能力。Phase 1-2 的 Playwright 降级方案只是权宜之计。

---

## 4. 情境 → 能力组依赖

| 情境 | 必需能力组 | 可降级到 Playwright？ |
|------|-----------|----------------------|
| `explore` | A / B / C / D / E / F / G / H | **否**。G 不可替代。Phase 1-2 的 Playwright 降级只是权宜。 |
| `human-judgment` | A / C / E / H（D / F 可选） | 部分可：A / C / E / H 在脚本化剧本里可用 Playwright |
| `regression` | A / C / E / H | **是**。Phase 1+ 一直用 Playwright |
| `diff-aware` | A / C / E / H | **是**。Phase 1+ 一直用 Playwright |

---

## 5. 与实现的关系

本文件不绑定任何具体实现。可选实现路线（Node.js + Playwright API CLI、移植 gstack browse、gstack browse 远程模式）在 spec §7.3 讨论。

**唯一硬要求**：无论选哪种实现，必须满足 §2 列出的 A-H 八组能力，其中 G 是决定性差异化项，不能以"Playwright 也能做"为由省略。
