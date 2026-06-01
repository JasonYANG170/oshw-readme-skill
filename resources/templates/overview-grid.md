# Overview Grid Template

4列功能概览网格，用于硬件组成概览或模块总览。

## 模板（4列）

```html
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#111827),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:18px;padding:36px;margin-bottom:48px;box-shadow:light-dark(0 2px 12px rgba(0,0,0,0.04),none)">
<div style="display:grid;grid-template-columns:repeat(4,1fr);gap:20px;text-align:center">
{{GRID_ITEMS}}
</div>
</div>
```

## 单个网格项模板

```html
<div style="padding:20px;border-radius:14px;background:light-dark({{BG_LIGHT}},{{BG_DARK}});border:1px solid light-dark({{BORDER_LIGHT}},{{BORDER_DARK}})"><div style="font-size:32px;margin-bottom:10px">{{ICON}}</div><div style="font-weight:800;color:light-dark({{TEXT_LIGHT}},{{TEXT_DARK}});font-size:14px">{{TITLE}}</div><div style="font-size:12px;color:light-dark(#64748b,#94a3b8);margin-top:4px">{{SUBTITLE}}</div></div>
```

## 占位符

| 占位符 | 说明 |
|--------|------|
| `{{BG_LIGHT}}` | 背景色（亮色模式） |
| `{{BG_DARK}}` | 背景色（暗色模式） |
| `{{BORDER_LIGHT}}` | 边框色（亮色模式） |
| `{{BORDER_DARK}}` | 边框色（暗色模式） |
| `{{TEXT_LIGHT}}` | 文字色（亮色模式） |
| `{{TEXT_DARK}}` | 文字色（暗色模式） |
| `{{ICON}}` | 图标 emoji |
| `{{TITLE}}` | 标题文字 |
| `{{SUBTITLE}}` | 副标题文字 |

## 配色方案

见 design-reference.md 中的功能卡片配色表。

## 3列变体（3D外壳概览）

```html
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#1e293b),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:18px;padding:36px;margin-bottom:48px;box-shadow:light-dark(0 2px 12px rgba(0,0,0,0.05),none)">
<div style="display:grid;grid-template-columns:repeat(3,1fr);gap:24px;text-align:center">
{{GRID_ITEMS}}
</div>
</div>
```

### 3列网格项模板（带描述）

```html
<div style="padding:24px;border-radius:14px;background:light-dark({{BG_LIGHT}},{{BG_DARK}});border:1px solid light-dark({{BORDER_LIGHT}},{{BORDER_DARK}})"><div style="font-size:40px;margin-bottom:12px">{{ICON}}</div><div style="font-weight:800;color:light-dark({{TEXT_LIGHT}},{{TEXT_DARK}});font-size:16px">{{TITLE}}</div><div style="font-size:13px;color:light-dark(#64748b,#94a3b8);margin-top:8px">{{DESCRIPTION}}</div></div>
```
