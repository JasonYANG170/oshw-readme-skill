# Tech Stack Template

技术栈/参数表格，用于展示插件技术栈、引脚定义等结构化数据。

## 模板（2列参数表）

```html
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#111827),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:16px;overflow:hidden;margin-bottom:0;box-shadow:light-dark(0 1px 3px rgba(0,0,0,0.06),none)">
{{TABLE_ROWS}}
</div>
```

## 行模板（2列，带右边框）

```html
<div style="display:flex;border-bottom:1px solid light-dark(#e2e8f0,#1e293b)"><div style="flex:1;padding:14px 20px;border-right:1px solid light-dark(#e2e8f0,#1e293b)"><div style="font-size:11px;color:light-dark(#64748b,#94a3b8)">{{LABEL1}}</div><div style="font-size:14px;font-weight:700;color:light-dark(#0f0c29,#f1f5f9);margin-top:4px">{{VALUE1}}</div></div><div style="flex:1;padding:14px 20px"><div style="font-size:11px;color:light-dark(#64748b,#94a3b8)">{{LABEL2}}</div><div style="font-size:14px;font-weight:700;color:light-dark(#0f0c29,#f1f5f9);margin-top:4px">{{VALUE2}}</div></div></div>
```

## 末行模板（无底边框）

```html
<div style="display:flex"><div style="flex:1;padding:14px 20px;border-right:1px solid light-dark(#e2e8f0,#1e293b)"><div style="font-size:11px;color:light-dark(#64748b,#94a3b8)">{{LABEL1}}</div><div style="font-size:14px;font-weight:700;color:light-dark(#0f0c29,#f1f5f9);margin-top:4px">{{VALUE1}}</div></div><div style="flex:1;padding:14px 20px"><div style="font-size:11px;color:light-dark(#64748b,#94a3b8)">{{LABEL2}}</div><div style="font-size:14px;font-weight:700;color:light-dark(#0f0c29,#f1f5f9);margin-top:4px">{{VALUE2}}</div></div></div>
```

## 引脚定义表模板（3列）

```html
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#111827),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:16px;overflow:hidden;margin-bottom:48px;box-shadow:light-dark(0 1px 3px rgba(0,0,0,0.06),none)">
{{PIN_ROWS}}
</div>
```

### 引脚行模板

```html
<div style="display:flex;border-bottom:1px solid light-dark(#e2e8f0,#1e293b)"><div style="flex:1;padding:12px 20px;border-right:1px solid light-dark(#e2e8f0,#1e293b)"><div style="font-size:11px;color:light-dark(#64748b,#94a3b8)">功能</div><div style="font-size:14px;font-weight:700;color:{{FUNC_COLOR}};margin-top:4px">{{FUNCTION}}</div></div><div style="flex:0.6;padding:12px 20px;border-right:1px solid light-dark(#e2e8f0,#1e293b)"><div style="font-size:11px;color:light-dark(#64748b,#94a3b8)">GPIO</div><div style="font-size:14px;font-weight:700;color:light-dark(#0f0c29,#f1f5f9);margin-top:4px;font-family:monospace">{{GPIO}}</div></div><div style="flex:1.4;padding:12px 20px"><div style="font-size:11px;color:light-dark(#64748b,#94a3b8)">说明</div><div style="font-size:14px;color:light-dark(#0f0c29,#f1f5f9);margin-top:4px">{{DESCRIPTION}}</div></div></div>
```

### 引脚功能颜色

| 功能类型 | 颜色 |
|----------|------|
| LED 数据 | `#059669` |
| OLED I2C | `#2563eb` |
| 方向键 | `#d97706` |
| SPI | `#7c3aed` |
| UART | `#dc2626` |
