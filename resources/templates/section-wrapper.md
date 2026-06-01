# Section Wrapper Template

通用章节容器，包含顶部边框、徽章、标题、描述文字。

## 模板

```html
<div style="padding:72px 0 48px;border-top:1px solid light-dark(#e2e8f0,#1e293b)">
<div style="text-align:center;margin-bottom:56px"><div style="display:inline-block;font-size:12px;font-weight:800;color:light-dark({{BADGE_TEXT_DARK}},{{BADGE_TEXT_LIGHT}});background:light-dark({{BADGE_BG_DARK}},{{BADGE_BG_LIGHT}});padding:8px 20px;border-radius:20px;margin-bottom:16px;letter-spacing:2px">{{BADGE_TEXT}}</div><h2 style="font-size:38px;font-weight:900;color:light-dark(#0f0c29,#f1f5f9);margin:0 0 12px">{{SECTION_TITLE}}</h2><p style="font-size:16px;color:light-dark(#64748b,#94a3b8);margin:0;max-width:640px;margin-left:auto;margin-right:auto;line-height:1.8">{{SECTION_DESC}}</p></div>
{{SECTION_CONTENT}}
</div>
```

## 占位符

| 占位符 | 说明 |
|--------|------|
| `{{BADGE_TEXT_DARK}}` | 徽章文字颜色（亮色模式） |
| `{{BADGE_TEXT_LIGHT}}` | 徽章文字颜色（暗色模式） |
| `{{BADGE_BG_DARK}}` | 徽章背景颜色（亮色模式） |
| `{{BADGE_BG_LIGHT}}` | 徽章背景颜色（暗色模式） |
| `{{BADGE_TEXT}}` | 徽章文字 |
| `{{SECTION_TITLE}}` | 章节标题 |
| `{{SECTION_DESC}}` | 章节描述 |
| `{{SECTION_CONTENT}}` | 章节内容 |

## 徽章配色方案

| 主题 | 文字亮/暗 | 背景亮/暗 |
|------|-----------|-----------|
| FEATURES | `#722ed1` / `#a78bfa` | `rgba(114,46,209,0.08)` / `rgba(114,46,209,0.12)` |
| PLUGIN | `#722ed1` / `#a78bfa` | `rgba(114,46,209,0.08)` / `rgba(114,46,209,0.12)` |
| HARDWARE | `#059669` / `#34d399` | `rgba(5,150,105,0.08)` / `rgba(5,150,105,0.12)` |
| 3D PRINTING | `#ea580c` / `#fb923c` | `rgba(234,88,12,0.08)` / `rgba(234,88,12,0.12)` |
| BOM | `#64748b` / `#94a3b8` | `rgba(100,116,139,0.08)` / `rgba(100,116,139,0.12)` |
| QUICK START | `#d97706` / `#fbbf24` | `rgba(217,119,6,0.08)` / `rgba(217,119,6,0.12)` |
| LINKS | `#6366f1` / `#818cf8` | `rgba(99,102,241,0.08)` / `rgba(99,102,241,0.12)` |
| SOURCE CODE | `#2563eb` / `#60a5fa` | `rgba(37,99,235,0.08)` / `rgba(37,99,235,0.12)` |
