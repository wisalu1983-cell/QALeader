# QALeader CLAUDE.md

独立于 MathQuest 的 QA Leader skill 优化项目。

---

## 项目目标

将 `qa-leader` 编排器的通用 QA 方法论部分提取为独立的 `qa-methodology` skill，实现跨项目复用。

---

## 目录结构

```
QALeader/
├── CLAUDE.md                          # 本文件
├── docs/
│   ├── specs/                         # 设计规格（从 MathQuest 复制）
│   │   └── 2026-04-19-qa-leader-methodology-upgrade-design.md
│   └── plans/                         # 实施计划（从 MathQuest 复制）
│       └── 2026-04-19-qa-methodology-skill-implementation.md
├── research/                          # 研究资料（从 MathQuest 移入）
│   ├── 2026-04-18-gstack-qa-absorption-plan.md
│   └── GstackResource/               # Gstack 原始参考资源
├── reference/                         # MathQuest 当前态快照（只读参考）
│   ├── qa-leader-canonical.md         # 当前 MathQuest QA 编排器
│   ├── qa-leader-SKILL.md             # 当前 Claude Code skill
│   └── qa-leader.mdc                  # 当前 Cursor 规则
└── skill/                             # 开发工作区
    └── qa-methodology/                # 新建的通用方法论 skill
        ├── SKILL.md
        ├── context-modes.md
        ├── execution-intensity.md
        ├── taxonomy.md
        ├── issue-triage-rules.md
        ├── health-score-rubric.md
        └── templates/
            ├── qa-report-template.md
            └── baseline.schema.json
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
