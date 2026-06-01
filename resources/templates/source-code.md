# Source Code Section Template

源码介绍模块，展示项目代码结构和关键文件说明。

## 模板

```html
<div style="display:grid;grid-template-columns:1fr 1fr;gap:24px;margin-bottom:48px">
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#1e293b),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:18px;padding:32px;box-shadow:light-dark(0 2px 12px rgba(0,0,0,0.05),none)">
<div style="font-weight:800;font-size:18px;color:light-dark(#0f0c29,#f1f5f9);margin-bottom:16px;display:flex;align-items:center;gap:10px"><span style="font-size:22px">📂</span>代码目录结构</div>
<div style="color:light-dark(#64748b,#94a3b8);font-size:14px;line-height:2;font-family:monospace">
{{DIRECTORY_TREE}}
</div>
</div>
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#1e293b),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:18px;padding:32px;box-shadow:light-dark(0 2px 12px rgba(0,0,0,0.05),none)">
<div style="font-weight:800;font-size:18px;color:light-dark(#0f0c29,#f1f5f9);margin-bottom:16px;display:flex;align-items:center;gap:10px"><span style="font-size:22px">📄</span>关键文件说明</div>
<div style="color:light-dark(#64748b,#94a3b8);font-size:14px;line-height:2">
{{KEY_FILES}}
</div>
</div>
</div>
```

## 占位符

| 占位符 | 说明 |
|--------|------|
| `{{DIRECTORY_TREE}}` | 目录树 HTML |
| `{{KEY_FILES}}` | 关键文件说明 HTML |

## 目录树条目模板

```html
<div style="display:flex;align-items:flex-start;gap:10px"><span style="display:inline-block;min-width:8px;height:8px;border-radius:50%;background:{{DOT_COLOR}};margin-top:7px"></span><div><strong style="color:light-dark(#1e293b,#e2e8f0)">{{DIR_NAME}}</strong><div style="font-size:12px;color:light-dark(#64748b,#94a3b8);margin-top:2px">{{DIR_DESC}}</div></div></div>
```

## 关键文件条目模板

```html
<div style="display:flex;align-items:flex-start;gap:10px"><span style="display:inline-block;min-width:8px;height:8px;border-radius:50%;background:#2563eb;margin-top:7px"></span><div><strong style="color:light-dark(#1e293b,#e2e8f0)">{{FILE_NAME}}</strong><div style="font-size:12px;color:light-dark(#64748b,#94a3b8);margin-top:2px">{{FILE_DESC}}</div></div></div>
```

## 构建说明模板

```html
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#1e293b),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:18px;padding:32px;margin-bottom:48px;box-shadow:light-dark(0 2px 12px rgba(0,0,0,0.05),none)">
<div style="font-weight:800;font-size:18px;color:light-dark(#0f0c29,#f1f5f9);margin-bottom:16px;display:flex;align-items:center;gap:10px"><span style="font-size:22px">⚙️</span>构建与运行</div>
<div style="color:light-dark(#64748b,#94a3b8);font-size:14px;line-height:2.2">
{{BUILD_STEPS}}
</div>
</div>
```

### 构建步骤条目模板

```html
<div style="display:flex;align-items:flex-start;gap:10px"><span style="display:inline-block;min-width:8px;height:8px;border-radius:50%;background:#059669;margin-top:7px"></span><div><strong style="color:light-dark(#1e293b,#e2e8f0)">{{STEP_NAME}}</strong><div style="font-size:13px;color:light-dark(#64748b,#94a3b8);margin-top:2px;font-family:monospace">{{STEP_CMD}}</div></div></div>
```
