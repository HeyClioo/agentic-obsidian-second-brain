[简体中文](%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)　 ·　[Notes](#notes)　 [Agents](#agents)　 [Folders](#folders)　 [Plugins](#plugins)　 [Basics](#basics)

## Design

Organize your knowledge around goals and areas of life. Give each agent task its own workspace. Agents can use the same notes as context and save their drafts and results separately. You decide what belongs in your long-term notes.

## Notes

- **Capture.** New notes go to `00-Inbox` by default. Keep daily notes, weekly reviews and plans in `01-Calendar`.
- **Organize.** Set long-term goals in `02-Life`, organize ongoing interests in `03-Area` and track progress in `04-Project`. Link each project to its goal.
- **Reflect.** Keep your reflections and reusable knowledge in `05-Note`. Move completed projects and inactive material to `99-Archive`.

## Agents

1. **Choose the context.** Give each agent the paths to the notes it needs. Multiple agents can read the same source files.
2. **Create workspaces.** In your file manager, duplicate `Task Template` inside `06-Workspace` and name the copy after the task. Give each parallel task a separate copy.
3. **Set file boundaries.** Treat original notes as read-only. Tell each agent where to save its work using the folders below.
4. **Review the results.** Keep the original deliverables. Record accepted conclusions in the project note and your own insights in personal notes. Link to the supporting material as needed.

| Folder | Contents |
| --- | --- |
| `Inputs` | Task-specific sources |
| `Work` | Drafts and work in progress |
| `Outputs` | Deliverables for review |

> **File permissions**　Set file permissions in your agent tool. This template organizes files. It does not provide an AI model, schedule tasks or enforce access controls.

## Folders

The 10 top-level folders appear in bold, with 24 subfolders beneath them. The task template also shows its three working folders.

| Folder structure | What goes here |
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

> [!info]- Show all 65 folders
> ```text
> Agentic Second Brain for Obsidian/
> ├── 00-Inbox/
> ├── 01-Calendar/
> │   ├── 1-Daily/
> │   ├── 2-Weekly/
> │   └── 3-Plans/
> ├── 02-Life/
> │   ├── 1-Vision/
> │   ├── 2-Goal/
> │   ├── 3-Strategy/
> │   └── 4-Decision/
> ├── 03-Area/
> │   ├── 1-Career/
> │   │   ├── Business/
> │   │   ├── Employment/
> │   │   └── Resources/
> │   ├── 2-Finance/
> │   │   ├── Investments/
> │   │   ├── Money Management/
> │   │   └── Protection/
> │   ├── 3-Growth/
> │   │   ├── Cognition/
> │   │   ├── Communication/
> │   │   ├── Language/
> │   │   ├── Self-Management/
> │   │   └── Values/
> │   ├── 4-Health/
> │   │   ├── Medical Care/
> │   │   └── Wellness/
> │   ├── 5-Relationship/
> │   │   ├── Family/
> │   │   ├── Friendship/
> │   │   ├── Knowledge/
> │   │   ├── Professional Relationships/
> │   │   └── Romantic Relationships/
> │   ├── 6-Daily Living/
> │   │   ├── Appearance/
> │   │   ├── Digital Life/
> │   │   ├── Food/
> │   │   ├── Home/
> │   │   └── Pets/
> │   └── 7-Leisure/
> │       ├── Interests/
> │       ├── Relaxation/
> │       └── Travel/
> ├── 04-Project/
> ├── 05-Note/
> ├── 06-Workspace/
> │   └── Task Template/
> │       ├── Inputs/
> │       ├── Work/
> │       └── Outputs/
> ├── 07-System/
> │   ├── Agents/
> │   ├── SOP/
> │   └── Skills/
> ├── 08-Extras/
> │   ├── 00-Attachments/
> │   ├── 01-Templates/
> │   ├── 02-Fonts/
> │   ├── 03-Others/
> │   ├── 04-Clippings/
> │   └── Excalidraw/
> │       └── Scripts/
> │           └── Downloaded/
> └── 99-Archive/
> ```
>
> The hidden `.obsidian` folder stores the theme, plugins and settings.

## Plugins

**Minimal** is the default theme. If you trust the six bundled plugins, enable them in **Settings → Community plugins**. You can keep Restricted Mode on for plain Markdown.

| Plugin | Purpose |
| --- | --- |
| Calendar | Open daily notes by date |
| Tasks | Track tasks and their status |
| Dataview | Query note properties |
| Outliner | Edit nested lists |
| Linter | Format Markdown consistently |
| Minimal Theme Settings | Adjust typography and colors |

## Basics

- **Daily notes.** Search for “Daily notes” in the command palette to open today’s note. Daily notes are stored in `01-Calendar/1-Daily`.
- **Attachments.** Images pasted into notes are saved in `08-Extras/00-Attachments` by default.
- **Privacy.** Keep your working copy private. Check file contents and access permissions before sharing material with an online service.
