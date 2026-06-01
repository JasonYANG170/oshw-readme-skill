English | **[中文](README.md)**

# oshwhub-readme-skill

An AI Skill for generating product showcase HTML pages for [OSHWHUB](https://oshwhub.com/) hardware open-source projects. Enables AI Agents to automatically create professional product introduction pages with feature details, hardware documentation, BOM tables, and 3D enclosure showcases.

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

