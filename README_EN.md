[简体中文](README.md) | [English](README_EN.md)

# oshwhub-readme-skill

An AI Skill for generating product showcase HTML pages for [OSHWHUB](https://oshwhub.com/) hardware open-source projects. Enables AI Agents to automatically create professional product introduction pages with feature details, hardware documentation, BOM tables, and 3D enclosure showcases.

## Preparation Before Use

Before using this Skill, please prepare the following files in your project folder:

### 1. Image Files (place in `img/` folder)

Name your images with **descriptive text** (in Chinese or English). The Skill automatically matches images to the corresponding page sections based on the text in the filename — no fixed naming convention required.

Naming examples:
```
img/
├── ESP32 Smart Car Front Render.png    → Auto-matched to Hero section
├── Project Architecture Diagram.png    → Auto-matched to Composition section
├── Bluetooth Remote Control Demo.png   → Auto-matched to Feature Details
├── PCB Design Layout.png               → Auto-matched to Hardware Details
├── Schematic Diagram.png               → Auto-matched to Hardware Details
├── 3D Enclosure Front.png              → Auto-matched to 3D Shell section
├── BOM Component List Screenshot.png   → Auto-matched to BOM section
└── Pin Definition Diagram.png          → Auto-matched to Pin Description
```

> 💡 Naming tip: Use descriptive text that reflects the image content, such as "Product Main Photo", "PCB Layout", "Feature Demo", etc.

### 2. Source Code (place in `code/` folder)

Place your project source code files in the `code/` folder. The Skill will automatically read the source structure and generate a directory tree and key file descriptions in the "Source Code" module.

```
code/
├── src/
│   ├── main.cpp
│   └── config.h
├── platformio.ini
└── README.md
```

### 3. EasyEDA Export Files (place in `SRC/` folder)

If your project has a schematic and PCB, export the following files from EasyEDA and place them in the `SRC/` folder:

- **BOM Table**: EasyEDA → Schematic → Export BOM (`.csv` or `.xlsx` format)
- **Netlist File**: EasyEDA → PCB → Export Netlist (`.enet` format, EasyEDA proprietary JSON netlist)

The Skill will automatically read the BOM file and generate a component list table on the page.

```
SRC/
├── BOM_ProjectName.csv
└── Netlist_ProjectName.enet
```

### 4. After Preparation

Launch the AI Agent in your project root directory, load the Skill, and start generating the showcase page. The Skill will automatically scan the above folders, read and process all prepared files.

## Features

- Professional product showcase UI design with inline CSS styles
- Generates body-only HTML content — no `<style>` or `<script>` tags
- Automatically reserves `<img>` placeholders and generates an image checklist
- Creates `img/`, `code/`, and `SRC/` folder structures automatically
- Dark mode support using `light-dark()` CSS function
- Modular design: selects relevant sections based on project type

## Installation

### 1. Clone the Repository to the Skills Directory

Find or create the skills directory according to your AI Agent's documentation:

```bash
git clone https://github.com/easyeda/oshwhub-readme-skill
```

For example:

> **Claude Code**
> **User scope**: `~/.claude/skills`, applies to all projects on this machine
> Navigate to the corresponding skills folder and run `git clone https://github.com/easyeda/oshwhub-readme-skill`

> **QwenCode**
> **Project scope**: `.qwen/skills` under the project root
> **User scope**: `~/.qwen/skills`, applies to all projects on this machine
> Navigate to the corresponding skills folder and run `git clone https://github.com/easyeda/oshwhub-readme-skill`

### 2. Use the Skill

Confirm the skill is loaded in your AI Agent, then specify it via command.

For example:

> **Claude Code**
> Type `/oshwhub-readme-skill` in the conversation or say "Generate a project showcase page for me"

> **QwenCode**
> **1. Open terminal**: Type `qwen` and press Enter
> **2. Specify skill and send request**: Type `/skills` in the QwenCode CLI and press Enter
> Select `oshwhub-readme-skill`, press Enter, then type your request

## How It Works

The Skill defines a workflow that AI Agents follow when generating showcase pages:

| Step | Name | Description |
|------|------|-------------|
| 1 | Gather Info | Collect project name, type, features via interactive Q&A |
| 2 | Confirm Capabilities | Check if project has schematic, PCB, code, 3D shell |
| 3 | Create Directories | Create img/, code/ folders; SRC/ if schematic+PCB |
| 4 | Determine Images | Identify required images and naming based on project type |
| 5 | Generate Page | Generate HTML body content with image placeholders |
| 6 | Output Checklist | Provide image preparation checklist with requirements |

## Page Modules

Modules are included based on project type:

| Module | Description | When Included |
|--------|-------------|---------------|
| Hero Section | Gradient background, project name and tagline | Always |
| Composition | Project architecture/block diagram overview | Always |
| Feature Details | Detailed description of each feature module | Always |
| Hardware Details | Hardware modules, pin definitions, specs | When PCB exists |
| 3D Shell | Bottom shell, top shell, button cap showcase | When 3D shell exists |
| BOM Table | Bill of materials table | Always |
| Quick Start | Environment setup, build/flash steps | When code exists |
| Source Code | Code structure and key file descriptions | When code in code/ |
| Related Links | Development resources and documentation | Always |

## Design Style

- Purple/green/blue multi-color theme
- Gradient hero background
- Card-based feature layout with rounded corners and shadows
- `light-dark()` dark mode support
- Responsive grid layouts
- Continuous HTML output with no blank lines

## Directory Structure

Generated project directory structure:

```
project-root/
├── img/              # User places images here
│   ├── hero.png
│   ├── composition.png
│   ├── feature_1.png
│   └── ...
├── code/             # User places source code here
├── SRC/              # LCEDA netlist and BOM (when schematic+PCB)
└── index.html        # Generated showcase page
```

## Tested Platforms

| Platform | Model |
|----------|-------|
| Claude Code | Claude Opus 4.7 |
| QwenCode | Qwen3-Coder |
| Kiro | Claude Opus4.6 |

