# AGENTS.md — Supplementary Agent Guide

> 核心规则、模板结构、设计风格规范均在 `SKILL.md` 中。
> 本文件仅覆盖 `SKILL.md` 中未涉及的约定和工具使用指导，不重复内容。

## 项目上下文

**输出格式**: HTML body 内容（纯内联样式） · **运行环境**: 浏览器渲染（立创开源广场 README）

## HTML 生成规则

### 绝对禁止

| 禁止项 | 原因 |
|--------|------|
| `<style>` 标签 | 立创开源广场只支持内联样式 |
| `<script>` 标签 | 安全限制，不允许脚本执行 |
| 空行 | 输出必须是连续的 HTML，行间无空行 |
| `class` 属性 | 不支持外部样式表，class 无效 |
| 外部 CSS 引用 | 无法加载外部资源 |
| JavaScript 事件 | `onclick` 等事件属性无效 |

### 必须遵守

| 规则 | 说明 |
|------|------|
| 内联 style | 所有样式通过 `style=""` 属性设置 |
| light-dark() | 颜色值使用 `light-dark(亮色,暗色)` 函数 |
| 图片路径 | 统一使用 `img/filename.png` 相对路径 |
| 图片样式 | 每个 `<img>` 必须包含 `border-radius` 和 `margin-bottom` |
| 容器宽度 | 主内容区 `max-width:1100px` |
| 字体栈 | 外层 wrapper 使用 `-apple-system,BlinkMacSystemFont,` |

## 内联样式编写规范

### 简写属性无空格

```html
<!-- ✅ 正确 -->
<div style="display:flex;gap:24px;padding:32px">

<!-- ❌ 错误 -->
<div style="display: flex; gap: 24px; padding: 32px">
```

### 颜色值格式

```html
<!-- ✅ 正确 — 使用 light-dark() -->
color: light-dark(#0f0c29, #ffffff)
background: light-dark(#ffffff, #1e293b)

<!-- ✅ 正确 — 单一颜色（无需深色模式） -->
color: #7c3aed

<!-- ❌ 错误 — 不支持 CSS 变量 -->
color: var(--text-primary)
```

### 渐变语法

```html
<!-- ✅ 正确 -->
background: linear-gradient(135deg, #7c3aed, #a855f7)
background: linear-gradient(160deg, light-dark(#ffffff,#1e293b), light-dark(#f8fafc,#0f172a))

<!-- ❌ 错误 — 不支持 CSS 变量 -->
background: linear-gradient(135deg, var(--primary), var(--secondary))
```

## 图片占位符规范

### 命名规则

| 图片类型 | 文件名格式 | 示例 |
|----------|-----------|------|
| 主图/渲染图 | `hero.png` | hero.png |
| 组成图/架构图 | `composition.png` | composition.png |
| 功能截图 | `feature_N.png` | feature_1.png, feature_2.png |
| PCB 设计图 | `pcb.png` | pcb.png |
| 原理图 | `schematic.png` | schematic.png |
| 3D 正面 | `3d_front.png` | 3d_front.png |
| 3D 背面 | `3d_back.png` | 3d_back.png |
| 3D 爆炸图 | `3d_exploded.png` | 3d_exploded.png |
| 组装效果 | `assembly.png` | assembly.png |
| 引脚定义 | `pinout.png` | pinout.png |
| 底壳 | `shell_bottom.png` | shell_bottom.png |
| 顶壳 | `shell_top.png` | shell_top.png |
| 按键帽 | `button_cap.png` | button_cap.png |

### 占位符 img 标签格式

```html
<img src="img/hero.png" style="width:100%;border-radius:12px;margin-bottom:48px" />
<img src="img/feature_1.png" style="width:100%;border-radius:12px;margin-bottom:48px" />
<img src="img/3d_front.png" style="width:100%;border-radius:12px;margin-bottom:48px" />
```

### 双图并排格式

```html
<div style="display:grid;grid-template-columns:1fr 1fr;gap:16px">
<img src="img/shell_bottom_1.png" style="width:100%;border-radius:12px" />
<img src="img/shell_bottom_2.png" style="width:100%;border-radius:12px" />
</div>
```

## 文件夹创建规则

根据用户确认的项目能力，按以下规则创建文件夹：

| 条件 | 创建的文件夹 |
|------|-------------|
| 始终 | `img/` |
| 始终 | `code/` |
| 有原理图 AND 有 PCB | `SRC/` |

### SRC 文件夹说明

当用户确认项目有原理图和 PCB 时，提示用户：
- 将嘉立创EDA导出的网表文件放入 `SRC/` 文件夹
- 将嘉立创EDA导出的 BOM 文件放入 `SRC/` 文件夹
- 文件格式通常为 `.csv` 或 `.xlsx`

## 交互式信息收集流程

使用 AskUserQuestion 工具收集信息时，按以下顺序提问：

### 第一轮问题（必填）

1. 项目名称（文本输入）
2. 项目简介/一句话描述（文本输入）
3. 项目类型（单选：开发板/传感器模块/IoT设备/工具设备/其他）

### 第二轮问题（能力确认）

4. 项目包含哪些内容（多选：原理图/PCB/代码/3D外壳）

### 第三轮问题（根据能力确认结果）

5. 如果有代码：主控芯片是什么（文本输入）
6. 如果有 PCB：列出主要功能模块（文本输入，逗号分隔）

### 可选信息

7. BOM 数据（可稍后提供）
8. 特殊展示需求（文本输入）

## 输出流程

### 1. 生成 HTML

根据收集的信息和 SKILL.md 中的模板，生成完整的 HTML body 内容。

### 2. 写入文件

将 HTML 写入 `index.html` 文件。

### 3. 输出图片清单

向用户提供图片准备清单，格式如下：

```
请准备以下图片并放入 img/ 文件夹：

[必填]
1. hero.png — 产品主图/渲染图（建议尺寸 1200×600）
2. composition.png — 项目组成/架构图（建议尺寸 1200×400）
3. feature_1.png — 功能截图1（建议尺寸 600×400）

[有PCB时必填]
4. pcb.png — PCB设计截图（建议尺寸 1200×600）
5. schematic.png — 原理图截图（建议尺寸 1200×600）

[有3D外壳时必填]
6. 3d_front.png — 3D模型正面视图（建议尺寸 600×600）
7. 3d_back.png — 3D模型背面视图（建议尺寸 600×600）
8. assembly.png — 组装效果照片（建议尺寸 1200×600）

图片放入 img/ 文件夹后，刷新 index.html 即可看到效果。
```

### 4. 提示后续操作

告知用户：
- 将图片放入 `img/` 文件夹并按要求命名
- 将项目源码放入 `code/` 文件夹
- 如有原理图+PCB，将网表和 BOM 放入 `SRC/` 文件夹
- 等待用户确认图片准备好后，可以进一步调整页面

## 常见错误

| 错误 | 正确做法 |
|------|----------|
| 在 style 中使用 CSS 变量 | 使用具体颜色值或 light-dark() |
| 在 style 中使用 class 选择器 | 将样式直接写在元素的 style 属性中 |
| 图片路径使用绝对路径 | 使用 `img/filename.png` 相对路径 |
| 生成完整的 HTML 文档 | 只生成 body 内容 |
| 在 HTML 中留空行 | 移除所有空行 |
| 使用 `<br>` 标签换行 | 使用 `<div>` 或 `line-height` 控制行距 |

## 不要修改

- `SKILL.md` 前置元数据 — Skill 元数据
- `README.md` / `README_EN.md` — 除非用户明确要求更新
