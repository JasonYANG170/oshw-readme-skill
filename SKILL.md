---
name: oshwhub-readme-skill
description: >-
  AI Skill for generating product showcase HTML pages for OSHWHUB (立创开源广场) hardware projects.
  Generates body-only HTML content with inline styles, product-style UI design, image placeholders,
  BOM tables, and technical documentation sections. Used when users need to create project showcase
  pages, README pages, or product introduction pages for hardware/electronics projects.
  Trigger words: "立创开源", "OSHWHUB", "项目展示", "产品介绍", "README生成", "开源项目页面",
  "硬件项目", "BOM", "原理图", "PCB", "3D外壳"
tags:
  - OSHWHUB
  - 立创开源
  - hardware
  - showcase
  - README
  - product-page
  - BOM
  - PCB
  - schematic
license: MIT
compatibility: Works with any AI Agent supporting skill loading; generates static HTML for browser rendering
metadata:
  author: Claude
  version: "1.0.0"
---

# oshwhub-readme-skill

AI Skill for generating beautiful product showcase HTML pages for OSHWHUB hardware projects. Follows the design style of professional product introduction pages with inline CSS, gradient backgrounds, card layouts, and responsive grids.

## Core Rules

1. **Body content only** — Generate only the HTML content that goes inside `<body>`. No `<!DOCTYPE>`, `<html>`, `<head>`, or `<body>` tags
2. **No `<style>` or `<script>` tags** — All styling must be inline `style=""` attributes
3. **No blank lines** — Output must be continuous HTML with no empty lines between elements
4. **Image placeholders** — For every image location, insert an `<img>` tag with `src="img/filename.png"` and list all required images for the user to prepare
5. **Image folder** — Create an `img/` folder in the project directory for user images
6. **Code folder** — Ask user to place project source code in a `code/` folder for source code introduction generation
7. **Project capabilities inquiry** — Ask user whether the project has: schematic, PCB, code, 3D shell. If schematic and PCB exist, provide LCEDA netlist and BOM in `SRC/` folder

## Workflow

### Step 1: Gather Project Information

Ask the user the following questions using AskUserQuestion:

1. **Project name** — The display name of the project
2. **Project subtitle** — A one-line description/tagline
3. **Project type** — What kind of hardware project (e.g., development board, sensor module, IoT device)
4. **Has schematic?** — Whether the project has a schematic design
5. **Has PCB?** — Whether the project has a PCB design
6. **Has code?** — Whether the project has firmware/software code
7. **Has 3D shell?** — Whether the project has a 3D printed enclosure
8. **Key features** — List of main features/modules (will be used for feature cards)
9. **Main MCU/chip** — The primary microcontroller or chip used
10. **BOM data** — Component list if available (or ask user to provide later)

### Step 2: Create Directory Structure

```
project-root/
├── img/          # User places images here
├── code/         # User places source code here
├── SRC/          # LCEDA netlist and BOM files (if schematic+PCB)
└── index.html    # Generated showcase page
```

Create the `img/` and `code/` folders. If user confirms schematic+PCB, also create `SRC/` folder.

### Step 3: Determine Required Images

Based on project type and features, determine which images are needed. Common image slots:

| Image ID | Filename | Description | When Needed |
|---|---|---|---|
| IMG_HERO | hero.png | Main product photo/renders | Always |
| IMG_COMPOSITION | composition.png | Composition/block diagram | Always |
| IMG_FEATURE_1 | feature_1.png | First feature screenshot/photo | Always |
| IMG_FEATURE_2 | feature_2.png | Second feature screenshot/photo | If 2+ features |
| IMG_FEATURE_3 | feature_3.png | Third feature screenshot/photo | If 3+ features |
| IMG_PCB | pcb.png | PCB design screenshot | If has PCB |
| IMG_SCHEMATIC | schematic.png | Schematic diagram | If has schematic |
| IMG_3D_FRONT | 3d_front.png | 3D model front view | If has 3D shell |
| IMG_3D_BACK | 3d_back.png | 3D model back view | If has 3D shell |
| IMG_3D_EXPLODED | 3d_exploded.png | 3D exploded view | If has 3D shell |
| IMG_ASSEMBLY | assembly.png | Assembly/real photo | If has 3D shell |
| IMG_PINOUT | pinout.png | Pin definition diagram | If MCU project |

### Step 4: Generate HTML

Use the template structure below to generate the HTML body content. Replace all `{{PLACEHOLDER}}` values with actual project data.

## HTML Template Structure

The page is organized into these sections (include only relevant sections based on project type):

### 1. Hero Section
Gradient background with project name and subtitle. Purple/blue theme.

### 2. Composition/Overview Section
Block diagram showing project architecture. Two-column layout for hardware vs software modules.

### 3. Feature Details Section
For each major feature module:
- Section header with colored accent bar
- Two-column grid: description card + image card
- Feature list with bullet points

### 4. Hardware Details Section (if has PCB)
- Hardware overview with 4-column module grid
- Detailed module descriptions with LCSC part numbers
- Pin definition table

### 5. 3D Shell Section (if has 3D shell)
- Three-column part overview (bottom shell, top shell, button caps)
- Individual part details with images

### 6. BOM Section
- Responsive table with columns: #, Name, Description, Qty, Designator, LCSC

### 7. Quick Start Section
- Three-step numbered cards (environment setup, build/flash, verify)
- Notes/warnings box

### 8. Source Code Section (if has code)
- Code folder structure overview
- Key files description
- Build instructions

### 9. Related Links Section
- Link cards to related resources

## Design Style Reference

All inline styles must follow this design language:

### Color Palette
- Primary purple: `#7c3aed` / `#a855f7`
- Primary green: `#059669` / `#34d399`
- Primary blue: `#2563eb` / `#60a5fa`
- Primary orange: `#ea580c` / `#fb923c`
- Primary yellow: `#ca8a04` / `#fbbf24`
- Primary red: `#dc2626` / `#f87171`
- Text dark: `#0f0c29`
- Text muted: `#64748b`
- Light bg: `#ffffff` / `#f8fafc`
- Border: `#e2e8f0`

### Dark Mode Support
Use `light-dark()` CSS function for color values:
```
color: light-dark(#0f0c29, #ffffff)
background: light-dark(#ffffff, #1e293b)
```

### Card Style
```css
background: linear-gradient(160deg, light-dark(#ffffff,#1e293b), light-dark(#f8fafc,#0f172a));
border: 1px solid light-dark(#e2e8f0,#1e293b);
border-radius: 18px;
padding: 32px;
box-shadow: light-dark(0 2px 12px rgba(0,0,0,0.05), none);
```

### Section Header Badge
```css
display: inline-block;
font-size: 12px;
font-weight: 800;
color: light-dark(#722ed1,#a78bfa);
background: light-dark(rgba(114,46,209,0.08),rgba(114,46,209,0.12));
padding: 8px 20px;
border-radius: 20px;
margin-bottom: 16px;
letter-spacing: 2px;
```

### Section Title
```css
font-size: 38px;
font-weight: 900;
color: light-dark(#0f0c29,#f1f5f9);
margin: 0 0 12px;
```

### Accent Bar (before subsection titles)
```css
display: inline-block;
width: 6px;
height: 28px;
background: linear-gradient(180deg, #7c3aed, #a855f7);
border-radius: 3px;
```

### Feature Item Style
```css
display: flex;
align-items: flex-start;
gap: 10px;
```
With colored dot:
```css
display: inline-block;
min-width: 8px;
height: 8px;
border-radius: 50%;
background: #7c3aed;
margin-top: 7px;
```

### Image Style
```css
width: 100%;
border-radius: 12px;
margin-bottom: 48px;
```

### Container
```css
max-width: 1100px;
margin: 0 auto;
padding: 0 36px;
```

### Outer Wrapper
```css
color-scheme: light;
font-family: -apple-system, BlinkMacSystemFont, ...;
```

## Section Templates

### Hero Section Template
```html
<div style="background:linear-gradient(135deg,light-dark(#f5f0ff,#1a0533) 0%,light-dark(#e8dfff,#302b63) 40%,light-dark(#ffffff,#0a0a1a) 100%);padding:100px 40px 80px;text-align:center;overflow:hidden"><div style="top:-200px;right:-200px;width:600px;height:0px;border-radius:50%;background:radial-gradient(circle,rgba(114,46,209,light-dark(0.12,0.2)),transparent 60%);filter:blur(40px)"></div><div style="bottom:-150px;left:-100px;width:500px;height:0px;border-radius:50%;background:radial-gradient(circle,rgba(99,102,241,light-dark(0.08,0.15)),transparent 60%);filter:blur(40px)"></div><div style="z-index:1">
<h1 style="font-size:52px;font-weight:900;color:light-dark(#0f0c29,#ffffff);margin:0 0 16px;letter-spacing:-1px">{{PROJECT_NAME}}</h1><p style="font-size:15px;color:light-dark(#7a6a8a,rgba(255,255,255,0.45));margin:0">{{PROJECT_SUBTITLE}}</p></div></div>
```

### Section Wrapper Template
```html
<div style="padding:72px 0 48px;border-top:1px solid light-dark(#e2e8f0,#1e293b)">
<div style="text-align:center;margin-bottom:56px"><div style="display:inline-block;font-size:12px;font-weight:800;color:light-dark({{BADGE_COLOR_DARK}},{{BADGE_COLOR_LIGHT}});background:light-dark({{BADGE_BG_DARK}},{{BADGE_BG_LIGHT}});padding:8px 20px;border-radius:20px;margin-bottom:16px;letter-spacing:2px">{{BADGE_TEXT}}</div><h2 style="font-size:38px;font-weight:900;color:light-dark(#0f0c29,#f1f5f9);margin:0 0 12px">{{SECTION_TITLE}}</h2><p style="font-size:16px;color:light-dark(#64748b,#94a3b8);margin:0;max-width:640px;margin-left:auto;margin-right:auto;line-height:1.8">{{SECTION_DESC}}</p></div>
{{SECTION_CONTENT}}
</div>
```

### Two-Column Feature Grid Template
```html
<div style="display:grid;grid-template-columns:1fr 1fr;gap:24px;margin-bottom:48px">
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#1e293b),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:18px;padding:32px;box-shadow:light-dark(0 2px 12px rgba(0,0,0,0.05),none)">
<div style="font-weight:800;font-size:18px;color:light-dark(#0f0c29,#f1f5f9);margin-bottom:16px;display:flex;align-items:center;gap:10px"><span style="font-size:22px">{{ICON}}</span>{{CARD_TITLE}}</div>
<div style="color:light-dark(#64748b,#94a3b8);font-size:14px;line-height:2">
{{FEATURE_LIST}}
</div>
</div>
<div style="background:linear-gradient(160deg,light-dark(#ffffff,#1e293b),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:18px;padding:32px;box-shadow:light-dark(0 2px 12px rgba(0,0,0,0.05),none)">
{{SECOND_CARD_CONTENT}}
</div>
</div>
```

### BOM Table Row Template
```html
<div style="display:flex;padding:10px 0;border-bottom:1px solid light-dark(#f1f5f9,#1e293b);min-width:600px;align-items:center{{ROW_BG}}"><div style="flex:0.4;text-align:center;font-size:13px;color:light-dark(#94a3b8,#475569)">{{INDEX}}</div><div style="flex:1.5;font-size:13px;font-weight:600;color:light-dark(#0f0c29,#f1f5f9)">{{NAME}}</div><div style="flex:1;font-size:13px;color:light-dark(#64748b,#94a3b8)">{{DESC}}</div><div style="flex:0.4;font-size:13px;color:light-dark(#0f0c29,#f1f5f9);text-align:center">{{QTY}}</div><div style="flex:0.8;font-size:13px;color:light-dark(#94a3b8,#475569);font-family:monospace">{{DESIGNATOR}}</div><div style="flex:0.8;font-size:13px;color:#7c3aed;font-weight:600">{{LCSC}}</div></div>
```

### Quick Start Step Template
```html
<div style="flex:1;min-width:240px;max-width:300px;background:linear-gradient(160deg,light-dark(#ffffff,#111827),light-dark(#f8fafc,#0f172a));border:1px solid light-dark(#e2e8f0,#1e293b);border-radius:18px;padding:32px 24px;text-align:center;box-shadow:light-dark(0 1px 3px rgba(0,0,0,0.06),none)"><div style="width:52px;height:52px;border-radius:50%;background:linear-gradient(135deg,{{GRADIENT_START}},{{GRADIENT_END}});color:#fff;display:flex;align-items:center;justify-content:center;margin:0 auto 16px;font-size:22px;font-weight:900">{{STEP_NUM}}</div><div style="font-size:17px;font-weight:800;color:light-dark(#0f0c29,#f1f5f9);margin-bottom:8px">{{STEP_TITLE}}</div><div style="color:light-dark(#64748b,#94a3b8);font-size:13px;line-height:1.8">{{STEP_DESC}}</div></div>
```

### Note/Warning Box Template
```html
<div style="background:linear-gradient(160deg,light-dark(#fef3c7,#78350f),light-dark(#fffbeb,#451a03));border:1px solid light-dark(#fde68a,#92400e);border-radius:14px;padding:24px 28px">
<div style="font-weight:800;color:light-dark(#92400e,#fde68a);margin-bottom:12px;font-size:15px">{{NOTE_TITLE}}</div>
<div style="color:light-dark(#a16207,#fbbf24);font-size:14px;line-height:2">{{NOTE_CONTENT}}</div>
</div>
```

## Output Requirements

1. The generated HTML must be a single continuous block with no blank lines
2. All `style` attributes must use the exact syntax from the templates (no spaces after colons in shorthand properties)
3. Every `<img>` tag must have `style="width:100%;border-radius:12px;margin-bottom:48px"` or similar appropriate styling
4. The outermost wrapper must include `color-scheme:light;font-family:-apple-system,BlinkMacSystemFont,`
5. Section separators use `border-top:1px solid light-dark(#e2e8f0,#1e293b)`

## Example Usage

User: "帮我生成一个开源项目的展示页面，项目名称是ESP32智能小车"

1. Ask project details via AskUserQuestion
2. Create `img/` and `code/` folders
3. List required images with descriptions
4. Generate HTML body content
5. Write to `index.html`
6. Provide image checklist to user

## Image Checklist Format

After generating HTML, provide this checklist to the user:

```
请准备以下图片并放入 img/ 文件夹：

1. hero.png — 产品主图/渲染图（建议尺寸 1200×600）
2. composition.png — 项目组成/架构图（建议尺寸 1200×400）
3. feature_1.png — 功能截图1（建议尺寸 600×400）
...
```
