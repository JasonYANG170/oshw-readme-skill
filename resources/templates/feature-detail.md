# Feature Detail Template

功能详细说明卡片，左侧文字描述，右侧图片或另一张卡片。

## 模板（文字+图片）

```html
<h3 style="font-size:24px;font-weight:800;color:light-dark(#0f0c29,#f1f5f9);margin:0 0 24px;display:flex;align-items:center;gap:14px"><span style="display:inline-block;width:6px;height:28px;background:linear-gradient(180deg,{{ACCENT_START}},{{ACCENT_END}});border-radius:3px"></span>{{SECTION_TITLE}}</h3>
<div style="display:grid;grid-template-columns:1fr 1fr;gap:24px;margin-bottom:48px">
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#1e293b),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:18px;padding:32px;box-shadow:light-dark(0 2px 12px rgba(0,0,0,0.05),none)">
<div style="font-weight:800;font-size:18px;color:light-dark(#0f0c29,#f1f5f9);margin-bottom:16px;display:flex;align-items:center;gap:10px"><span style="font-size:22px">{{CARD_ICON}}</span>{{CARD_TITLE}}</div>
<div style="color:light-dark(#64748b,#94a3b8);font-size:14px;line-height:2">
{{FEATURE_LIST}}
</div>
{{LCSC_BADGE}}
</div>
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#1e293b),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:18px;padding:32px;box-shadow:light-dark(0 2px 12px rgba(0,0,0,0.05),none)">
{{SECOND_CARD_CONTENT}}
</div>
</div>
<img src="img/{{IMAGE_FILE}}" style="width:100%;border-radius:12px;margin-bottom:48px" />
```

## 占位符

| 占位符 | 说明 |
|--------|------|
| `{{ACCENT_START}}` | 标题色条渐变起始颜色 |
| `{{ACCENT_END}}` | 标题色条渐变结束颜色 |
| `{{SECTION_TITLE}}` | 子章节标题 |
| `{{CARD_ICON}}` | 卡片图标 emoji |
| `{{CARD_TITLE}}` | 卡片标题 |
| `{{FEATURE_LIST}}` | 功能列表 HTML |
| `{{LCSC_BADGE}}` | LCSC 编号徽章（可选） |
| `{{SECOND_CARD_CONTENT}}` | 第二张卡片内容 |
| `{{IMAGE_FILE}}` | 图片文件名 |

## LCSC 编号徽章模板

```html
<div style="margin-top:16px;padding:12px;border-radius:10px;background:light-dark({{BADGE_BG_DARK}},{{BADGE_BG_DARK_DARK}});border:1px solid light-dark({{BADGE_BORDER_DARK}},{{BADGE_BORDER_DARK_DARK}})">
<div style="font-size:12px;color:light-dark({{BADGE_TEXT_DARK}},{{BADGE_TEXT_DARK_DARK}});font-weight:700">LCSC编号：{{LCSC_ID}}</div>
</div>
```

### 徽章配色

| 主题 | 背景亮/暗 | 边框亮/暗 | 文字亮/暗 |
|------|-----------|-----------|-----------|
| 紫色 | `#f5f0ff` / `#1a0533` | `#e2d5f7` / `#3b1a6b` | `#722ed1` / `#c4b5fa` |
| 蓝色 | `#eff6ff` / `#1e3a5f` | `#bfdbfe` / `#1e40af` | `#2563eb` / `#60a5fa` |
| 黄色 | `#fefce8` / `#713f12` | `#fef08a` / `#a16207` | `#ca8a04` / `#fbbf24` |
| 橙色 | `#fef3c7` / `#78350f` | `#fde68a` / `#92400e` | `#d97706` / `#fbbf24` |
| 红色 | `#fef2f2` / `#450a0a` | `#fecaca` / `#991b1b` | `#dc2626` / `#f87171` |

## 第二张卡片内容模板（另一组功能）

```html
<div style="font-weight:800;font-size:18px;color:light-dark(#0f0c29,#f1f5f9);margin-bottom:16px;display:flex;align-items:center;gap:10px"><span style="font-size:22px">{{CARD2_ICON}}</span>{{CARD2_TITLE}}</div>
<div style="color:light-dark(#64748b,#94a3b8);font-size:14px;line-height:2">
{{CARD2_FEATURES}}
</div>
```
