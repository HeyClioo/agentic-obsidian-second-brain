<h1 align="center"><img src=".github/assets/cover.svg" width="100%" alt="Agentic Second Brain for Obsidian"></h1>

<p align="center"><strong>Let AI build on your knowledge.<br>Keep your own thinking in view.</strong></p>

<p align="center"><b>English</b> · <a href="README.zh-CN.md">简体中文</a> &nbsp; | &nbsp; <a href="https://agentic-obsidian-second-brain.vercel.app/">Website</a> · <a href="#quick-start">Start</a> · <a href="#folder-structure">Folders</a> · <a href="#faq">FAQ</a></p>

**Agentic Second Brain for Obsidian** is a ready-to-use Obsidian vault template for personal knowledge management (PKM) and multi-agent workflows. Use selected Markdown notes as shared context for multiple AI agents and keep their work in separate task folders.

## Vision

Years from now, I want to open a note and understand why I made a decision and what changed my mind. Tools and models change. I want that record of my thinking to last.

**Organize personal knowledge around goals and areas of life. Organize agent work by task.**

## What this gives you

- **A record of your thinking.** Daily notes preserve the timeline. Organize what you learn by area and link projects to the goals and decisions behind them.
- **Reusable context.** Point a new agent or session to the same notes, so you spend less time explaining the background.
- **Parallel work.** Give each task its own workspace. Agents can consult the same sources and save their drafts and results independently.
- **Your own judgment.** Keep the original AI output for review. Write down what you accept and why, in your own words.

## Quick start

The vault includes the **Minimal theme, 6 community plugins and separate English and Chinese guides**. You can also use plain Markdown in Restricted Mode.

1. [**Download the vault ZIP**](https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip) and unzip it.
2. In [Obsidian](https://obsidian.md/download), choose **Open folder as vault**. Select the [**Agentic Second Brain for Obsidian**](Agentic%20Second%20Brain%20for%20Obsidian/) folder.
3. Open [**Start Here**](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md). Enable the bundled community plugins only if you trust them.

![Obsidian with the Minimal theme, the task workspace expanded, and the English guide open](.github/assets/vault-en.png)

## FAQ

### How do I use my Obsidian notes as AI context?

Choose the Markdown files relevant to the task. Point each agent to those paths and grant read-only access to the originals where your tool allows it. Multiple agents can use the same notes without copying the vault.

### How do I keep AI-generated content separate from my own notes?

Keep your reflections in `05-Note`. For each task, copy `Task Template` inside `06-Workspace`. Direct each agent to save drafts in its own `Work` folder and deliverables in `Outputs`. You decide what to bring back into your notes.

### Do I need an AI plugin for Obsidian?

No. You can use the vault without AI. If you use Claude Code or Codex, set file permissions in that tool. Folders alone cannot enforce access controls. The template includes no AI model or agent scheduler.

## Folder structure

The vault has 10 top-level folders in bold and 24 subfolders. The task template also shows its three working folders.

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
| 　├─ `Inputs` | Task-specific sources. Link existing notes by path |
| 　├─ `Work` | Agent drafts, calculations and work in progress |
| 　└─ `Outputs` | Agent deliverables for your review |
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

- **[An empty folder structure](#folder-structure)** with seven life areas and a reusable task workspace.
- **Minimal** theme and **6 community plugins**. Calendar, Tasks, Dataview, Outliner, Linter and Minimal Theme Settings.
- **[English guide](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md)** with instructions for organizing notes, working with agents, navigating folders and setting up plugins.

Keep your working vault private. Review your notes, attachments and settings before sharing a copy.

[MIT license](LICENSE) · [Plugin and theme credits](THIRD-PARTY-NOTICES.md) · [Plugin safety](https://obsidian.md/help/plugin-security)
