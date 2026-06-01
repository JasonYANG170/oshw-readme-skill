# Hero Section Template

Hero 区域，渐变背景，居中显示项目名称和简介。

## 模板

```html
<div style="background:linear-gradient(135deg,light-dark(#f5f0ff,#1a0533) 0%,light-dark(#e8dfff,#302b63) 40%,light-dark(#ffffff,#0a0a1a) 100%);padding:100px 40px 80px;text-align:center;overflow:hidden"><div style="top:-200px;right:-200px;width:600px;height:0px;border-radius:50%;background:radial-gradient(circle,rgba(114,46,209,light-dark(0.12,0.2)),transparent 60%);filter:blur(40px)"></div><div style="bottom:-150px;left:-100px;width:500px;height:0px;border-radius:50%;background:radial-gradient(circle,rgba(99,102,241,light-dark(0.08,0.15)),transparent 60%);filter:blur(40px)"></div><div style="z-index:1">
<h1 style="font-size:52px;font-weight:900;color:light-dark(#0f0c29,#ffffff);margin:0 0 16px;letter-spacing:-1px">{{PROJECT_NAME}}</h1><p style="font-size:15px;color:light-dark(#7a6a8a,rgba(255,255,255,0.45));margin:0">{{PROJECT_SUBTITLE}}</p></div></div>
```

## 占位符

| 占位符 | 说明 | 示例 |
|--------|------|------|
| `{{PROJECT_NAME}}` | 项目名称 | EDA智能器件盒 |
| `{{PROJECT_SUBTITLE}}` | 项目简介 | 基于立创开发板ESP32S3R8N8，与嘉立创EDA扩展协同 |

## 说明

- 渐变背景从紫色到深蓝，适配亮色/暗色模式
- 两个模糊圆形光斑作为装饰
- 标题 52px 超大字号，副标题 15px 弱化显示
- 内边距上下 100px，左右 40px
