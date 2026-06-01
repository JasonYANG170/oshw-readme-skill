# Related Links Template

相关链接卡片网格，2列布局，每个链接包含图标、标题、描述和跳转按钮。

## 模板

```html
<div style="display:grid;grid-template-columns:repeat(2,1fr);gap:24px">
{{LINK_CARDS}}
</div>
```

## 单个链接卡片模板

```html
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#1e293b),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:18px;padding:28px;box-shadow:light-dark(0 2px 12px rgba(0,0,0,0.05),none);transition:transform 0.2s">
<div style="display:flex;align-items:center;gap:14px;margin-bottom:16px">
<div style="width:48px;height:48px;border-radius:12px;background:linear-gradient(135deg,{{ICON_GRADIENT_START}},{{ICON_GRADIENT_END}});display:flex;align-items:center;justify-content:center;font-size:24px">{{ICON}}</div>
<div>
<div style="font-weight:800;font-size:17px;color:light-dark(#0f0c29,#f1f5f9)">{{LINK_TITLE}}</div>
<div style="font-size:12px;color:light-dark(#64748b,#94a3b8)">{{LINK_SUBTITLE}}</div>
</div>
</div>
<div style="color:light-dark(#64748b,#94a3b8);font-size:14px;line-height:1.8;margin-bottom:16px">{{LINK_DESC}}</div>
<a href="{{LINK_URL}}" style="display:inline-flex;align-items:center;gap:6px;padding:10px 20px;border-radius:10px;background:light-dark({{BTN_BG_LIGHT}},{{BTN_BG_DARK}});border:1px solid light-dark({{BTN_BORDER_LIGHT}},{{BTN_BORDER_DARK}});color:light-dark({{BTN_TEXT_LIGHT}},{{BTN_TEXT_DARK}});font-size:13px;font-weight:700;text-decoration:none">
查看仓库
</a>
</div>
```

## 占位符

| 占位符 | 说明 |
|--------|------|
| `{{ICON_GRADIENT_START}}` | 图标背景渐变起始颜色 |
| `{{ICON_GRADIENT_END}}` | 图标背景渐变结束颜色 |
| `{{ICON}}` | 图标 emoji |
| `{{LINK_TITLE}}` | 链接标题 |
| `{{LINK_SUBTITLE}}` | 链接副标题/标识 |
| `{{LINK_DESC}}` | 链接描述 |
| `{{LINK_URL}}` | 链接地址 |
| `{{BTN_BG_LIGHT}}` | 按钮背景（亮色） |
| `{{BTN_BG_DARK}}` | 按钮背景（暗色） |
| `{{BTN_BORDER_LIGHT}}` | 按钮边框（亮色） |
| `{{BTN_BORDER_DARK}}` | 按钮边框（暗色） |
| `{{BTN_TEXT_LIGHT}}` | 按钮文字（亮色） |
| `{{BTN_TEXT_DARK}}` | 按钮文字（暗色） |

## 配色方案

| 主题 | 图标渐变 | 按钮背景亮/暗 | 按钮边框亮/暗 | 按钮文字亮/暗 |
|------|----------|---------------|---------------|---------------|
| 绿色 | `#10b981` → `#34d399` | `#f0fdf4` / `#064e3b` | `#bbf7d0` / `#166534` | `#059669` / `#34d399` |
| 蓝色 | `#2563eb` → `#60a5fa` | `#eff6ff` / `#1e3a5f` | `#bfdbfe` / `#1e40af` | `#2563eb` / `#60a5fa` |
| 紫色 | `#7c3aed` → `#a855f7` | `#f5f0ff` / `#1a0533` | `#e2d5f7` / `#3b1a6b` | `#7c3aed` / `#a855f7` |
| 橙色 | `#ea580c` → `#fb923c` | `#fff7ed` / `#431407` | `#fed7aa` / `#9a3412` | `#ea580c` / `#fb923c` |
