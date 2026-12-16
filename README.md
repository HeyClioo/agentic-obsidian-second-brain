<h1 align="center"><a name="readme-top"></a><img src=".github/assets/cover.svg" width="100%" alt="Agentic Second Brain for Obsidian"></h1>

<p align="center"><b>English</b> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a></p>

<p align="center"><strong>Let AI build on your knowledge.<br>Keep your own thinking in view.</strong></p>

<p align="center"><strong><a href="https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip">Download ZIP</a></strong> · <a href="#install-with-ai">AI setup</a> · <a href="https://agentic-obsidian-second-brain.vercel.app/">Website</a></p>

**Agentic Second Brain** is a free, open-source Obsidian vault template for personal knowledge management and multi-agent workflows. Share selected notes as AI context. Keep drafts and results in separate task folders.

<p align="center"><a href="#whats-inside">Vault preview</a> · <a href="#folder-structure">Folder guide</a> · <a href="#faq">FAQ</a></p>

## Quick start

65 folders · Minimal theme · 6 optional plugins · English and Chinese guides

### Install with AI

Paste both lines into an AI assistant with web and local file access.

```
Set up this Obsidian vault.
https://raw.githubusercontent.com/HeyClioo/agentic-obsidian-second-brain/main/INSTALL.md
```

### Manual setup

1. [**Download the ZIP**](https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip) and extract it. Keep the hidden `.obsidian` folder.
2. In [Obsidian](https://obsidian.md/download), choose **Open folder as vault**. Select `Agentic Second Brain for Obsidian`.
3. Open [**Start Here**](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md). You can write notes in Restricted mode and enable plugins later.

## What's inside

[Explore the folders online](https://agentic-obsidian-second-brain.vercel.app/#vault) · [English guide](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md) · [Chinese guide](Agentic%20Second%20Brain%20for%20Obsidian/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)

[![Obsidian showing the task folders in the sidebar and the English guide in the editor.](.github/assets/vault-en.png)](https://agentic-obsidian-second-brain.vercel.app/#vault)

**Optional plugins** · Calendar, Tasks, Dataview, Outliner, Linter and Minimal Theme Settings

## Vision

> Years from now, I want to know why I made a decision and what changed my mind. Even as my tools change, I want to be able to trace that thinking in my own words.

## What this gives you

- **Organize by goal, area and project.** Link your daily notes to long-term goals and the decisions behind each project.
- **Reuse context.** Point agents to the same source notes when you switch tools or start a new conversation.
- **Work in parallel.** Give each task its own folder for drafts and deliverables.
- **Keep your judgment visible.** Save the original AI output alongside the task. Record what you agree with and why in `05-Note`.

## Folder structure

Start with these **10 top-level folders**. Personal notes live in `05-Note`. Agent tasks live in `06-Workspace`.

| Folder | What goes here |
| --- | --- |
| **00-Inbox** | New notes and ideas to sort later |
| **01-Calendar** | Daily notes, weekly reviews and plans |
| **02-Life** | Long-term goals, strategy and decisions |
| **03-Area** | Seven areas of life, from career to health |
| **04-Project** | Active projects, milestones and next steps |
| **05-Note** | Your own thinking and reusable knowledge |
| **06-Workspace** | One workspace per agent task |
| **07-System** | Agent instructions, procedures and skills |
| **08-Extras** | Attachments, note templates and clippings |
| **99-Archive** | Completed projects and inactive material |

<details>
<summary><strong>24 subfolders and 3 task folders</strong></summary>

**01-Calendar**

- `1-Daily` — Daily notes and observations
- `2-Weekly` — Weekly progress and obstacles
- `3-Plans` — Plans for the weeks or months ahead

**02-Life**

- `1-Vision` — The life you want to build
- `2-Goal` — Results you want to achieve and by when
- `3-Strategy` — Approaches and trade-offs for reaching your goals
- `4-Decision` — Key decisions, reasons and outcomes

**03-Area**

- `1-Career` — Employment, business and career resources
- `2-Finance` — Budgeting, investments and financial protection
- `3-Growth` — Learning, communication and self-management
- `4-Health` — Wellness and medical records
- `5-Relationship` — Family, friendships and other relationships
- `6-Daily Living` — Home, food and digital life
- `7-Leisure` — Hobbies, relaxation and travel

**06-Workspace**

- `Task Template` — Copy this folder and name it after the task
  - `Inputs` — Task-specific sources. Link existing notes by path
  - `Work` — Agent drafts, calculations and work in progress
  - `Outputs` — Agent deliverables for your review

**07-System**

- `Agents` — Agent roles, scope and instructions
- `SOP` — Repeatable procedures and checklists
- `Skills` — Reusable skill files and usage notes

**08-Extras**

- `00-Attachments` — Default destination for pasted images and attachments
- `01-Templates` — Note templates used by Obsidian’s Templates command
- `02-Fonts` — Font files
- `03-Others` — Other supporting files
- `04-Clippings` — Web clippings and excerpts
- `Excalidraw` — Reserved for drawings and scripts. Install the plugin separately

`00-Inbox`, `04-Project`, `05-Note` and `99-Archive` have no preset subfolders. Add your own as needed.

</details>

<details>
<summary><strong>Full tree of all 65 content folders</strong></summary>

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

## FAQ

### Can I use this with an existing vault?

Open the template as a separate vault first, then adopt only the folders and conventions you need. Before copying anything into your existing vault, back it up and compare folders with the same name. Keep your existing `.obsidian` settings; configure themes and plugins separately instead of replacing that folder.

If you use GitHub's **Use this template** or clone this repository, its [.gitignore](.gitignore) tracks only the files shipped with the template. New personal notes are ignored by default. Review those rules if you want to use Git for your own notes, and keep that repository private.

### Do I need an AI plugin for Obsidian?

No. You can write plain Markdown in Obsidian without an AI subscription or community plugins. The template includes no AI model or agent scheduler.

### How do I use my Obsidian notes as AI context?

Select the relevant Markdown notes and share their paths with each agent. In tools such as Claude Code or Codex, grant read-only access to the originals where possible. Folders alone do not enforce permissions.

### How do I keep AI-generated content separate from my own notes?

Copy `06-Workspace/Task Template` for each task and rename the copy. Place sources in `Inputs` and ask the agent to save drafts in `Work` and deliverables in `Outputs`. Only move reviewed ideas into `05-Note`.

---

Keep your working vault private. Check notes, attachments and settings before sharing a copy. Enable only plugins you trust.

**Feedback** · Share installation problems, folder suggestions or translation corrections in [GitHub Issues](https://github.com/HeyClioo/agentic-obsidian-second-brain/issues). For problems, include your operating system, Obsidian version and steps to reproduce.

[MIT license](LICENSE) · [Plugin and theme credits](THIRD-PARTY-NOTICES.md) · [Plugin safety](https://obsidian.md/help/plugin-security) · [↑ Back to top](#readme-top)
