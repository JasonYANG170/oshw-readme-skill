# Feature Grid Template

两列功能卡片网格，用于展示两个并列的功能模块。

## 模板

```html
<div style="display:grid;grid-template-columns:1fr 1fr;gap:24px;margin-bottom:48px">
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#1e293b),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:18px;padding:32px;box-shadow:light-dark(0 2px 12px rgba(0,0,0,0.05),none)">
<div style="font-weight:800;font-size:18px;color:light-dark(#0f0c29,#f1f5f9);margin-bottom:16px;display:flex;align-items:center;gap:10px"><span style="font-size:22px">{{CARD1_ICON}}</span>{{CARD1_TITLE}}</div>
<div style="color:light-dark(#64748b,#94a3b8);font-size:14px;line-height:2">
{{CARD1_FEATURES}}
</div>
</div>
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#1e293b),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:18px;padding:32px;box-shadow:light-dark(0 2px 12px rgba(0,0,0,0.05),none)">
<div style="font-weight:800;font-size:18px;color:light-dark(#0f0c29,#f1f5f9);margin-bottom:16px;display:flex;align-items:center;gap:10px"><span style="font-size:22px">{{CARD2_ICON}}</span>{{CARD2_TITLE}}</div>
<div style="color:light-dark(#64748b,#94a3b8);font-size:14px;line-height:2">
{{CARD2_FEATURES}}
</div>
</div>
</div>
```

## 占位符

| 占位符 | 说明 | 示例 |
|--------|------|------|
| `{{CARD1_ICON}}` | 第一张卡片图标 | 🔌 |
| `{{CARD1_TITLE}}` | 第一张卡片标题 | 嘉立创EDA插件 |
| `{{CARD1_FEATURES}}` | 第一张卡片功能列表 | 见下方 |
| `{{CARD2_ICON}}` | 第二张卡片图标 | 🔧 |
| `{{CARD2_TITLE}}` | 第二张卡片标题 | ESP32-S3硬件 |
| `{{CARD2_FEATURES}}` | 第二张卡片功能列表 | 见下方 |

## 功能列表条目模板

### 带子描述的条目

```html
<div style="display:flex;align-items:flex-start;gap:10px"><span style="display:inline-block;min-width:8px;height:8px;border-radius:50%;background:{{DOT_COLOR}};margin-top:7px"></span><div><strong style="color:light-dark(#1e293b,#e2e8f0)">{{FEATURE_NAME}}</strong><div style="font-size:12px;color:light-dark(#64748b,#94a3b8);margin-top:2px">{{FEATURE_DESC}}</div></div></div>
```

### 简单条目（无子描述）

```html
<div style="display:flex;align-items:flex-start;gap:10px"><span style="display:inline-block;min-width:8px;height:8px;border-radius:50%;background:{{DOT_COLOR}};margin-top:7px"></span><div><strong style="color:light-dark(#1e293b,#e2e8f0)">{{FEATURE_NAME}}</strong></div></div>
```

## 圆点颜色渐变

同一张卡片内的圆点颜色应有层次渐变：

### 紫色系
- `#7c3aed` → `#a855f7` → `#c084fc` → `#ddd6fe`

### 绿色系
- `#059669` → `#10b981` → `#34d399` → `#6ee7b7` → `#a7f3d0`
