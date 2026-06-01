# Quick Start Template

快速开始步骤卡片，3个步骤 + 注意事项提示框。

## 模板

```html
<div style="display:flex;flex-wrap:wrap;gap:24px;margin-bottom:40px;justify-content:center">
{{STEP_CARDS}}
</div>
{{NOTE_BOX}}
```

## 步骤卡片模板

```html
<div style="flex:1;min-width:240px;max-width:300px;background:linear-gradient(160deg,light-dark(#ffffff,#111827),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:18px;padding:32px 24px;text-align:center;box-shadow:light-dark(0 1px 3px rgba(0,0,0,0.06),none)"><div style="width:52px;height:52px;border-radius:50%;background:linear-gradient(135deg,{{GRADIENT_START}},{{GRADIENT_END}});color:#fff;display:flex;align-items:center;justify-content:center;margin:0 auto 16px;font-size:22px;font-weight:900">{{STEP_NUM}}</div><div style="font-size:17px;font-weight:800;color:light-dark(#0f0c29,#f1f5f9);margin-bottom:8px">{{STEP_TITLE}}</div><div style="color:light-dark(#64748b,#94a3b8);font-size:13px;line-height:1.8">{{STEP_DESC}}</div></div>
```

## 占位符

| 占位符 | 说明 |
|--------|------|
| `{{GRADIENT_START}}` | 数字圆圈渐变起始颜色 |
| `{{GRADIENT_END}}` | 数字圆圈渐变结束颜色 |
| `{{STEP_NUM}}` | 步骤编号（1/2/3） |
| `{{STEP_TITLE}}` | 步骤标题 |
| `{{STEP_DESC}}` | 步骤描述（支持 `<br>` 换行） |

## 步骤配色方案

| 步骤 | 渐变起始 | 渐变结束 |
|------|----------|----------|
| 1 | `#7c3aed` | `#a855f7` |
| 2 | `#059669` | `#34d399` |
| 3 | `#2563eb` | `#60a5fa` |

## 注意事项提示框模板

```html
<div style="background:linear-gradient(160deg,light-dark(#fef3c7,#78350f),light-dark(#fffbeb,#451a03));border:1px solid light-dark(#fde68a,#92400e);border-radius:14px;padding:24px 28px">
<div style="font-weight:800;color:light-dark(#92400e,#fde68a);margin-bottom:12px;font-size:15px">{{NOTE_TITLE}}</div>
<div style="color:light-dark(#a16207,#fbbf24);font-size:14px;line-height:2">{{NOTE_CONTENT}}</div>
</div>
```

### 注意事项占位符

| 占位符 | 说明 |
|--------|------|
| `{{NOTE_TITLE}}` | 提示标题，如"注意事项" |
| `{{NOTE_CONTENT}}` | 提示内容，每条用 `<br>` 分隔 |

## 示例步骤

### 环境准备
```
安装 PlatformIO<br />推荐 VS Code 开发板<br />准备 ESP32-S3 开发板
```

### 编译烧录
```
cd Hardware<br />pio run<br />pio run -t upload
```

### 验证功能
```
pio device monitor<br />查看串口日志<br />波特率 115200
```
