<h1 align="center"><img src=".github/assets/cover.svg" width="100%" alt="Agentic Second Brain for Obsidian"></h1>

<p align="center"><b>English</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a></p>

<p align="center"><strong>Let AI build on your knowledge.<br>Keep your own thinking in view.</strong></p>

<p align="center"><strong><a href="https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip">Download ZIP</a></strong> · <a href="#quick-start">Quick start</a> · <a href="https://agentic-obsidian-second-brain.vercel.app/">Website</a></p>

**Agentic Second Brain for Obsidian** is a free, open-source Obsidian vault template for personal knowledge management (PKM) and multi-agent workflows. Organize notes by goal, area and project. Choose which notes your AI agents share as context. Keep their drafts and results in a separate folder for each task.

<p align="center"><a href="#folder-structure">65 folders</a> · Minimal theme · 6 plugins<br>Guides in English and Chinese · <a href="#faq">FAQ</a></p>

[![Obsidian with the Minimal theme, an expanded task folder and the English guide. Open the interactive folder preview.](.github/assets/vault-en.png)](https://agentic-obsidian-second-brain.vercel.app/#vault)

## Vision

Years from now, I want to open a note and understand why I made a decision and what changed my mind. Tools and models change. I want that record of my thinking to last.

**Organize personal knowledge around long-term goals and areas of life. Organize agent work by task.**

## What this gives you

- **A record of your thinking.** Trace changes in your daily notes. Link projects to the goals and decisions behind them.
- **Reusable context.** Point a new agent or session to the same notes so you spend less time explaining the background.
- **Parallel work.** Give each task its own workspace. Agents can consult the same sources and save their work independently.
- **Your own judgment.** Keep the original AI output for review. Write down what you accept and why, in your own words.

## Quick start

### Install with AI

Paste this into an AI assistant that can download files and save them on your computer.

```
Set up a new Obsidian vault for me using this guide.
https://raw.githubusercontent.com/HeyClioo/agentic-obsidian-second-brain/main/INSTALL.md
```

### Manual setup

1. [**Download the vault ZIP**](https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip) and unzip it. Keep the hidden `.obsidian` folder.
2. In [Obsidian](https://obsidian.md/download), choose **Open folder as vault** and select the [**Agentic Second Brain for Obsidian**](Agentic%20Second%20Brain%20for%20Obsidian/) folder.
3. Open [**Start Here**](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md). You can write Markdown in Restricted mode. Enable community plugins only if you trust them.

## FAQ

### How do I use my Obsidian notes as AI context?

Choose the Markdown files relevant to the task. Give each agent the file paths and read-only access to the originals where your tool allows it. Multiple agents can use the same notes without copying the vault.

### How do I keep AI-generated content separate from my own notes?

Keep your reflections in `05-Note`. For each task, copy `Task Template` inside `06-Workspace` and name the copy after the task. Put task-specific sources in `Inputs`. Ask the agent to save drafts in `Work` and deliverables in `Outputs`. You decide what to bring back into your notes.

### Do I need an AI plugin for Obsidian?

No. You can use the vault without AI. If you use Claude Code or Codex, set file permissions in that tool. Folders alone cannot enforce access controls. The template includes no AI model or agent scheduler.

## Folder structure

The vault has 10 top-level folders in bold and 24 second-level folders. The table also shows the three folders inside `Task Template`.

| Folder | What goes here |
| --- | --- |
| **00-Inbox** | Inbox for new notes and unsorted ideas |
| **01-Calendar** | Journal entries, reviews and plans by date |
| ├─ `1-Daily` | Daily notes and observations |
| ├─ `2-Weekly` | Weekly progress and obstacles |
| └─ `3-Plans` | Plans for the weeks or months ahead |
| **02-Life** | Long-term direction and the reasons behind your choices |
| ├─ `1-Vision` | The life you want to build |
| ├─ `2-Goal` | Results you want to achieve and by when |
| ├─ `3-Strategy` | Approaches and trade-offs for reaching your goals |
| └─ `4-Decision` | Key decisions, reasons and outcomes |
| **03-Area** | Ongoing responsibilities across seven areas of life |
| ├─ `1-Career` | Employment, business and career resources |
| ├─ `2-Finance` | Budgeting, investments and financial protection |
| ├─ `3-Growth` | Learning, communication and self-management |
| ├─ `4-Health` | Wellness and medical records |
| ├─ `5-Relationship` | Family, friendships and other relationships |
| ├─ `6-Daily Living` | Home, food and digital life |
| └─ `7-Leisure` | Hobbies, relaxation and travel |
| **04-Project** | Projects with a finish line, milestones and next steps |
| **05-Note** | Your own reflections and reusable knowledge |
| **06-Workspace** | One workspace per agent task |
| └─ `Task Template` | Copy this folder and name it after the task |
| ├─ `Inputs` | Task-specific sources. Link existing notes by path |
| ├─ `Work` | Agent drafts, calculations and work in progress |
| └─ `Outputs` | Agent deliverables for your review |
| **07-System** | Reusable instructions for managing the vault |
| ├─ `Agents` | Agent roles, scope and instructions |
| ├─ `SOP` | Repeatable procedures and checklists |
| └─ `Skills` | Reusable skill files and usage notes |
| **08-Extras** | Supporting files and reference material |
| ├─ `00-Attachments` | Default destination for pasted images and attachments |
| ├─ `01-Templates` | Note templates used by Obsidian’s Templates command |
| ├─ `02-Fonts` | Font files |
| ├─ `03-Others` | Other supporting files |
| ├─ `04-Clippings` | Web clippings and excerpts |
| └─ `Excalidraw` | Reserved for drawings and scripts. Install the plugin separately |
| **99-Archive** | Completed projects and inactive material |

`00-Inbox`, `04-Project`, `05-Note` and `99-Archive` have no preset subfolders. Add your own as needed.

<details>
<summary>Full tree of all 65 content folders</summary>

```text
Agentic Second Brain for Obsidian/
├── 00-Inbox/
├── 01-Calendar/
│   ├── 1-Daily/
│   ├── 2-Weekly/
│   └── 3-Plans/
├── 02-Life/
│   ├── 1-Vision/
│   ├── 2-Goal/
│   ├── 3-Strategy/
│   └── 4-Decision/
├── 03-Area/
│   ├── 1-Career/
│   │   ├── Business/
│   │   ├── Employment/
│   │   └── Resources/
│   ├── 2-Finance/
│   │   ├── Investments/
│   │   ├── Money Management/
│   │   └── Protection/
│   ├── 3-Growth/
│   │   ├── Cognition/
│   │   ├── Communication/
│   │   ├── Language/
│   │   ├── Self-Management/
│   │   └── Values/
│   ├── 4-Health/
│   │   ├── Medical Care/
│   │   └── Wellness/
│   ├── 5-Relationship/
│   │   ├── Family/
│   │   ├── Friendship/
│   │   ├── Knowledge/
│   │   ├── Professional Relationships/
│   │   └── Romantic Relationships/
│   ├── 6-Daily Living/
│   │   ├── Appearance/
│   │   ├── Digital Life/
│   │   ├── Food/
│   │   ├── Home/
│   │   └── Pets/
│   └── 7-Leisure/
│       ├── Interests/
│       ├── Relaxation/
│       └── Travel/
├── 04-Project/
├── 05-Note/
├── 06-Workspace/
│   └── Task Template/
│       ├── Inputs/
│       ├── Work/
│       └── Outputs/
├── 07-System/
│   ├── Agents/
│   ├── SOP/
│   └── Skills/
├── 08-Extras/
│   ├── 00-Attachments/
│   ├── 01-Templates/
│   ├── 02-Fonts/
│   ├── 03-Others/
│   ├── 04-Clippings/
│   └── Excalidraw/
│       └── Scripts/
│           └── Downloaded/
└── 99-Archive/
```

The hidden `.obsidian` folder holds the theme, plugins and vault settings.

</details>

## What's inside

- **[An empty folder structure](#folder-structure)** covering seven areas of life, with a reusable task workspace.
- **The Minimal theme** comes with six optional community plugins. Choose from Calendar, Tasks, Dataview, Outliner, Linter and Minimal Theme Settings.
- **Separate guides in [English](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md) and [Simplified Chinese](Agentic%20Second%20Brain%20for%20Obsidian/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)** covering note organization, multi-agent workflows, folders and plugin settings.

Keep your working vault private. Review your notes, attachments and settings before sharing a copy.

[MIT license](LICENSE) · [Plugin and theme credits](THIRD-PARTY-NOTICES.md) · [Plugin safety](https://obsidian.md/help/plugin-security)
