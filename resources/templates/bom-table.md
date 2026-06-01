# BOM Table Template

元器件清单表格，支持斑马纹和响应式滚动。

## 模板

```html
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#111827),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:16px;overflow:hidden;box-shadow:light-dark(0 1px 3px rgba(0,0,0,0.06),none)">
<div style="overflow-x:auto">
<div style="display:flex;background:light-dark(#e2e8f0,#1e293b);padding:12px 0;min-width:600px">
<div style="flex:0.4;text-align:center;font-size:12px;font-weight:600;color:light-dark(#64748b,#94a3b8)">#</div>
<div style="flex:1.5;font-size:12px;font-weight:600;color:light-dark(#64748b,#94a3b8)">名称/型号</div>
<div style="flex:1;font-size:12px;font-weight:600;color:light-dark(#64748b,#94a3b8)">说明</div>
<div style="flex:0.4;font-size:12px;font-weight:600;color:light-dark(#64748b,#94a3b8);text-align:center">数量</div>
<div style="flex:0.8;font-size:12px;font-weight:600;color:light-dark(#64748b,#94a3b8)">位号</div>
<div style="flex:0.8;font-size:12px;font-weight:600;color:light-dark(#64748b,#94a3b8)">LCSC</div>
</div>
{{BOM_ROWS}}
</div></div>
```

## 行模板（奇数行）

```html
<div style="display:flex;padding:10px 0;border-bottom:1px solid light-dark(#f1f5f9,#1e293b);min-width:600px;align-items:center"><div style="flex:0.4;text-align:center;font-size:13px;color:light-dark(#94a3b8,#475569)">{{INDEX}}</div><div style="flex:1.5;font-size:13px;font-weight:600;color:light-dark(#0f0c29,#f1f5f9)">{{NAME}}</div><div style="flex:1;font-size:13px;color:light-dark(#64748b,#94a3b8)">{{DESC}}</div><div style="flex:0.4;font-size:13px;color:light-dark(#0f0c29,#f1f5f9);text-align:center">{{QTY}}</div><div style="flex:0.8;font-size:13px;color:light-dark(#94a3b8,#475569);font-family:monospace">{{DESIGNATOR}}</div><div style="flex:0.8;font-size:13px;color:#7c3aed;font-weight:600">{{LCSC}}</div></div>
```

## 行模板（偶数行，带斑马纹）

```html
<div style="display:flex;padding:10px 0;border-bottom:1px solid light-dark(#f1f5f9,#1e293b);min-width:600px;align-items:center;background:light-dark(rgba(241,245,249,0.5),rgba(30,41,59,0.3))"><div style="flex:0.4;text-align:center;font-size:13px;color:light-dark(#94a3b8,#475569)">{{INDEX}}</div><div style="flex:1.5;font-size:13px;font-weight:600;color:light-dark(#0f0c29,#f1f5f9)">{{NAME}}</div><div style="flex:1;font-size:13px;color:light-dark(#64748b,#94a3b8)">{{DESC}}</div><div style="flex:0.4;font-size:13px;color:light-dark(#0f0c29,#f1f5f9);text-align:center">{{QTY}}</div><div style="flex:0.8;font-size:13px;color:light-dark(#94a3b8,#475569);font-family:monospace">{{DESIGNATOR}}</div><div style="flex:0.8;font-size:13px;color:#7c3aed;font-weight:600">{{LCSC}}</div></div>
```

## 末行模板（无底边框）

```html
<div style="display:flex;padding:10px 0;min-width:600px;align-items:center;background:light-dark(rgba(241,245,249,0.5),rgba(30,41,59,0.3))"><div style="flex:0.4;text-align:center;font-size:13px;color:light-dark(#94a3b8,#475569)">{{INDEX}}</div><div style="flex:1.5;font-size:13px;font-weight:600;color:light-dark(#0f0c29,#f1f5f9)">{{NAME}}</div><div style="flex:1;font-size:13px;color:light-dark(#64748b,#94a3b8)">{{DESC}}</div><div style="flex:0.4;font-size:13px;color:light-dark(#0f0c29,#f1f5f9);text-align:center">{{QTY}}</div><div style="flex:0.8;font-size:13px;color:light-dark(#94a3b8,#475569);font-family:monospace">{{DESIGNATOR}}</div><div style="flex:0.8;font-size:13px;color:#7c3aed;font-weight:600">{{LCSC}}</div></div>
```

## 占位符

| 占位符 | 说明 | 示例 |
|--------|------|------|
| `{{INDEX}}` | 序号 | 1 |
| `{{NAME}}` | 器件名称/型号 | LCKFB-ESP32S3R8N8 |
| `{{DESC}}` | 器件说明 | ESP32-S3主控 |
| `{{QTY}}` | 数量 | 1 |
| `{{DESIGNATOR}}` | 位号 | U22 |
| `{{LCSC}}` | LCSC编号 | C20626143 |

## 列宽比例

| 列 | flex值 | 说明 |
|----|--------|------|
| # | 0.4 | 序号，居中 |
| 名称/型号 | 1.5 | 器件名称 |
| 说明 | 1 | 简要描述 |
| 数量 | 0.4 | 数量，居中 |
| 位号 | 0.8 | 位号，等宽字体 |
| LCSC | 0.8 | LCSC编号，紫色高亮 |
