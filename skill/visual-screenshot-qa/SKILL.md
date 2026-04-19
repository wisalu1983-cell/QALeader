---
name: visual-screenshot-qa
description: |
  将应用的实际渲染结果与设计规格/token 逐条对照，输出结构化的视觉验证报告。
  触发词：视觉 QA、设计稿对照、UI 回归、token 验证、看看 UI 对不对、
  visual regression、design spec check、样式验证。
  与 gstack qa 的关系：gstack qa 的截图是发现 bug 后的取证手段，
  本 skill 是主动拿实现去和设计规格逐条比对。两者方向相反，互补。
  与 ui-design 插件的关系：ui-design 是设计创作指导，本 skill 是设计验证。
---

# Visual Screenshot QA：设计规格对照验证

## 适用场景

当需要验证"实现是否忠实还原了设计规格"时使用本 skill。
典型场景：UI 重设计后的全面验证、修复视觉 bug 后的回归检查、token 更新后的一致性确认。

## 核心流程

```
读取设计规格 → 确定校验点 → 截图/取值 → 逐条比对 → 输出报告
```

## 步骤 1：读取设计规格

执行视觉 QA 前，**必须**先读取设计规格来源。按优先级依次查找：

### 优先级 1：设计系统文档

```
.ui-design/design-system.md       # 设计系统完整规范
.ui-design/tokens/tokens.ts       # Token 定义（精确数值）
```

这是最精确的来源，包含所有颜色、间距、字号、圆角、动效的具体数值。

### 优先级 2：产品规格文档

```
ProjectManager/Specs/*-ui-redesign-spec.md    # UI 规格描述
ProjectManager/Specs/*-design.md              # 组件/交互设计文档
```

包含设计意图、视觉方向、组件行为的文字描述。当 token 文件不可用时作为参考。

### 优先级 3：CSS Token 落地

```
src/styles/globals.css             # CSS 变量（Tailwind @theme）
```

从实际代码中提取已落地的 token 值，用于确认 token 是否被正确引用。

### 优先级 4：已有视觉 QA 报告

```
ProjectManager/Reports/*-visual-qa-*.md       # 历史视觉 QA 报告
```

检查之前的视觉 QA 已发现哪些问题、哪些已修复，避免重复报告已知问题。

**如果以上来源都不存在**，告知用户缺少设计规格，无法执行设计稿对照，建议先建立设计规格再做视觉 QA。

## 步骤 2：确定校验点

从设计规格中提取可量化的校验点，按维度分类：

### Token 一致性

| 校验项 | spec 来源 | 实际取值方式 |
|-------|----------|------------|
| 主色值 | `--color-primary` 在 tokens.ts 中的定义 | `getComputedStyle` 取 CSS 变量实际值 |
| 功能色（成功/错误/警告） | tokens.ts | `getComputedStyle` |
| 背景色系 | tokens.ts | 截图 + `getComputedStyle` |
| 字号梯度 | tokens.ts 中的 fontSize scale | `getComputedStyle(el).fontSize` |
| 间距梯度 | tokens.ts 中的 spacing scale | `getComputedStyle(el).padding/margin/gap` |
| 圆角值 | tokens.ts | `getComputedStyle(el).borderRadius` |

### 视觉还原

| 校验项 | 预期 | 验证方式 |
|-------|------|---------|
| 布局结构 | spec 中的页面结构描述 | 截图对比 |
| 组件尺寸 | spec 中的宽高约束 | `getBoundingClientRect()` |
| 字体族 | spec 中指定的字体 | `getComputedStyle(el).fontFamily` |
| 图标一致性 | spec 中引用的图标集 | 截图对比 |

### 交互状态

| 校验项 | 预期 | 验证方式 |
|-------|------|---------|
| hover 样式 | spec 中的 hover 状态描述 | 模拟 hover → 截图 |
| focus-visible | spec 中的焦点样式 | Tab 导航 → 截图 |
| active/pressed | spec 中的按下状态 | mousedown → 截图 |
| disabled | spec 中的禁用样式 | 设置禁用状态 → 截图 |
| 动效时长 | spec 中的 timing token | 录制或逐帧截图 |

### 多视口适配

| 视口 | 宽度 | 典型设备 |
|------|------|---------|
| 移动端 | 375px | iPhone SE/12 |
| 平板 | 768px | iPad Mini |
| 桌面 | 1280px | 标准笔记本 |

每个视口下检查：布局是否切换、元素是否溢出、字号是否调整、交互区域是否足够大。

## 步骤 3：截图与取值

### Cursor 环境（Playwright）

```typescript
// 全页截图
await page.screenshot({ path: 'full-page.png', fullPage: true });

// 特定元素截图
const el = page.locator('.target-component');
await el.screenshot({ path: 'component.png' });

// 取 CSS 变量值
const primaryColor = await page.evaluate(() =>
  getComputedStyle(document.documentElement).getPropertyValue('--color-primary').trim()
);

// 取元素计算样式
const fontSize = await page.evaluate(() =>
  getComputedStyle(document.querySelector('.heading')).fontSize
);

// 取元素尺寸
const rect = await page.evaluate(() => {
  const el = document.querySelector('.target');
  const r = el.getBoundingClientRect();
  return { width: r.width, height: r.height, x: r.x, y: r.y };
});

// 模拟 hover
await page.locator('.button').hover();
await page.screenshot({ path: 'button-hover.png' });

// 多视口
for (const vp of [{ width: 375, height: 812 }, { width: 768, height: 1024 }, { width: 1280, height: 720 }]) {
  await page.setViewportSize(vp);
  await page.screenshot({ path: `viewport-${vp.width}.png` });
}
```

### Claude Code 环境（gstack browse）

```bash
# 全页截图
$B screenshot "full-page.png"

# 带标注的快照
$B snapshot -i -a -o "annotated.png"

# 取 CSS 变量
$B js "getComputedStyle(document.documentElement).getPropertyValue('--color-primary').trim()"

# 取元素样式
$B js "getComputedStyle(document.querySelector('.heading')).fontSize"

# 多视口
$B viewport 375x812
$B screenshot "viewport-375.png"
$B viewport 768x1024
$B screenshot "viewport-768.png"
$B viewport 1280x720
$B screenshot "viewport-1280.png"
```

## 步骤 4：逐条比对

对每个校验点，记录：

| 校验点 | Spec 值 | 实际值 | 判定 | 证据 |
|-------|---------|-------|------|------|
| `--color-primary` | `#F59E0B` | `#F59E0B` | PASS | — |
| `.heading` font-size | `24px` | `20px` | FAIL | `heading-fontsize.png` |
| 移动端布局 | 单列堆叠 | 元素溢出右侧 | FAIL | `viewport-375.png` |
| hover 按钮色 | `--color-primary-dark` | 无 hover 效果 | FAIL | `button-hover.png` |

### 判定规则

- **PASS**：实际值与 spec 值一致（颜色允许 +-2 的 RGB 偏差，尺寸允许 +-1px）
- **FAIL**：实际值与 spec 值不一致，超出允许偏差
- **WARN**：spec 中未明确定义但实现看起来不一致（如两个同级标题字号不同）
- **SKIP**：该校验点的 spec 来源不可用，无法判定

## 步骤 5：输出报告

### 报告模板

```markdown
# 视觉 QA 报告

**执行日期**: YYYY-MM-DD
**设计规格来源**: {使用了哪些 spec 文件}
**校验页面**: {测试了哪些页面/组件}
**工具**: Playwright / gstack browse

## 摘要

| 维度 | 校验点数 | PASS | FAIL | WARN | SKIP |
|------|---------|------|------|------|------|
| Token 一致性 | N | n | n | n | n |
| 视觉还原 | N | n | n | n | n |
| 交互状态 | N | n | n | n | n |
| 多视口适配 | N | n | n | n | n |
| **总计** | **N** | **n** | **n** | **n** | **n** |

## 详细结果

### Token 一致性

| 校验点 | Spec 值 | 实际值 | 判定 | 证据 |
|-------|---------|-------|------|------|
| ... | ... | ... | ... | ... |

### 视觉还原

(同上格式)

### 交互状态

(同上格式)

### 多视口适配

(同上格式)

## FAIL 项汇总

| # | 校验点 | 预期 | 实际 | 建议修复方向 |
|---|-------|------|------|------------|
| 1 | ... | ... | ... | ... |

## 与上轮视觉 QA 的对比

(如果存在历史报告，列出：已修复项、新增 FAIL 项、持续未修项)
```

### 输出目录

```
test-results/{phase}/
  visual-qa-report.md              # 结构化报告
  visual-qa-artifacts/
    token-{name}.png               # Token 相关截图
    viewport-{width}.png           # 多视口截图
    state-{component}-{state}.png  # 交互状态截图
```

## 与其他 skill 的协作

| 协作 skill | 关系 | 何时调用 |
|-----------|------|---------|
| `agent-as-user-qa` | 体验测试中涉及视觉判定时委托给本 skill | 视觉相关的 RISK/FAIL 用例 |
| `webapp-testing` (Cursor) | 提供 Playwright 工具使用指南 | 需要浏览器操作时 |
| gstack `qa-only` (Claude Code) | 可选的前置通用浏览器扫描 | 开始视觉 QA 前 |
| `verification-before-completion` | 每条判定必须有证据 | 撰写报告时 |
