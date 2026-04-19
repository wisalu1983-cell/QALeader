# QALeader CLAUDE.md

独立于 MathQuest 的 QA Leader skill 优化项目。

---

## 项目目标

将 `qa-leader` 编排器的通用 QA 方法论部分提取为独立的 `qa-methodology` skill，实现跨项目复用。

## 适用范围

本 skill **只面向 webapp 类型项目的 QA**。即：

- 目标产物是浏览器中运行的 web 应用（SPA、MPA、移动端 web）
- 测试维度围绕 UI、交互、页面状态、console/network、视觉呈现展开
- Runner 生态限定在 Playwright、Browser Agent、visual-screenshot-qa 等 webapp 相关工具

**不在范围内**：API 契约测试、系统/Agent 类项目、CLI/后台服务、数据管道。这些项目有自己的 QA 方法论，不应被塞进本 skill。后续若要扩展到非 webapp 场景，必须另立 skill，而不是在本 skill 里加分支。

---

## 目录结构

```
QALeader/
├── CLAUDE.md                          # 本文件
├── docs/
│   ├── specs/                         # 设计规格
│   └── plans/                         # 实施计划
├── research/                          # 研究资料
│   └── GstackResource/               # Gstack 原始参考资源
├── reference/                         # MathQuest 当前态快照（只读参考）
│   ├── qa-leader-canonical.md         # 当前 MathQuest QA 编排器
│   ├── qa-leader-SKILL.md             # 当前 Claude Code skill
│   └── qa-leader.mdc                  # 当前 Cursor 规则
└── skill/                             # 开发工作区
    └── qa-methodology/                # 新建的通用方法论 skill
```

---

## 与 MathQuest 的关系

- `docs/` 和 `reference/` 下的文件是从 MathQuest 复制/移入的快照
- `research/` 下的文件已从 MathQuest `.research/` 目录移出
- MathQuest 中的 `Specs/_index.md`、`Plan/README.md` 仍保留对原文件的索引
- 开发完成后，产出物需要部署回：
  - MathQuest `.claude/skills/qa-methodology/` — 新 skill
  - MathQuest `QA/qa-leader-canonical.md` — 更新后的编排器
  - MathQuest `.claude/skills/qa-leader/SKILL.md` + `.cursor/rules/qa-leader.mdc` — 同步

---

## 开发指引

- 设计规格权威源：`docs/specs/2026-04-19-qa-leader-methodology-upgrade-design.md`
- 实施计划：`docs/plans/2026-04-19-qa-methodology-skill-implementation.md`
- 开发 skill 文件在 `skill/qa-methodology/` 下进行
- `reference/` 目录为只读参考，不要直接修改

---

## 语言

- 始终使用简体中文
