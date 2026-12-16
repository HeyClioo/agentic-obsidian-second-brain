<h1 align="center"><img src=".github/assets/cover.svg" width="100%" alt="Agentic Second Brain for Obsidian"></h1>

<p align="center"><a href="README.md">English</a> · <b>简体中文</b> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a></p>

<p align="center"><strong>让 AI 用得上你的积累，<br>也让你看得清自己的思考。</strong></p>

<p align="center"><strong><a href="https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip">下载 ZIP</a></strong> · <a href="#快速开始">快速开始</a> · <a href="https://agentic-obsidian-second-brain.vercel.app/zh/">官网</a></p>

**Agentic Second Brain for Obsidian** 是一套免费开源、开箱即用的 Obsidian 第二大脑模板。你可以按目标、领域和项目整理个人知识库，让多个 AI Agent 共用选定的笔记作为上下文。每项任务的草稿和成果单独存放，与个人笔记分开。

<p align="center"><a href="#目录结构">65 个文件夹</a> · Minimal 主题 · 6 个插件<br>中英文独立指南 · <a href="#常见问题">常见问题</a></p>

[![Obsidian 实际界面，左侧是展开的任务目录，右侧是中文使用说明。点击浏览交互式目录。](.github/assets/vault-zh.png)](https://agentic-obsidian-second-brain.vercel.app/zh/#vault)

## 设计愿景

我希望多年后再打开这套知识库，依然看得清当初为什么做出一个决定，后来又是什么改变了我的判断。工具和模型会换，自己的思考过程值得长久保留。

**围绕长期目标和生活领域整理个人知识，按任务组织 Agent 的工作。**

## 这套设计的价值

- **有序积累。** 用日记保留时间线，用领域笔记沉淀经验，再把项目链接到目标和决策依据。
- **复用上下文。** 维护一份原文，换工具或开启新对话时，直接引用相关笔记，减少重复解释。
- **并行协作。** 每个任务有自己的工作区。多个 Agent 可以同时查阅同一份资料，分别保存草稿和成果。
- **保留独立判断。** 你可以回看 Agent 的原始结论，再用自己的话写下认同的部分和理由。

## 快速开始

### 让 AI 帮你安装

把下面这句话发给能联网并操作本地文件的 AI 助手。

```
请按这份指南帮我安装 Obsidian 第二大脑模板。
https://raw.githubusercontent.com/HeyClioo/agentic-obsidian-second-brain/main/INSTALL.md
```

### 手动安装

1. [**下载知识库 ZIP**](https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip) 并解压，保留隐藏文件夹 `.obsidian`。
2. 在 [Obsidian](https://obsidian.md/download) 选择「打开本地仓库」，选中 [**Agentic Second Brain for Obsidian**](Agentic%20Second%20Brain%20for%20Obsidian/) 文件夹。
3. 打开 [**使用说明**](Agentic%20Second%20Brain%20for%20Obsidian/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)。只用 Markdown 写笔记时，可以保留安全模式。如需使用社区插件，确认信任后再启用。

## 常见问题

### 如何把 Obsidian 笔记用作 AI 上下文？

选出与任务相关的 Markdown 文件，把路径提供给需要这些资料的 Agent。如果工具支持，建议只授予读取原文的权限。多个 Agent 可以共用一份原文，无需复制整套知识库。

### 多 Agent 协作时，怎么把 AI 生成的内容和个人笔记分开？

把自己的思考写在 `05-Note`。在 `06-Workspace` 中为每项任务复制一份 `Task Template`，把副本改成任务名称。把任务资料放入 `Inputs`，让 Agent 把草稿写进 `Work`，把待审阅的成果放进 `Outputs`。由你决定哪些内容值得写回笔记。

### 需要安装 AI 插件才能用吗？

不需要。你可以独立使用这套个人知识库。若使用 Claude Code 或 Codex 处理本地文件，请在对应工具中设置读写权限。目录本身不限制访问，模板也不提供模型或自动调度。

## 目录结构

10 个一级目录，24 个二级目录。粗体为一级目录，缩进表示所属关系。表中还列出了 `Task Template` 下的三个工作目录。

| 目录层级 | 放什么 |
| --- | --- |
| **00-Inbox** | 收件箱。默认接收新笔记，暂存待整理的想法 |
| **01-Calendar** | 按时间记录经历、回顾和计划 |
| ├─ `1-Daily` | 日记。记录当天发生的事和感受 |
| ├─ `2-Weekly` | 周回顾。总结进展，找出卡住的地方 |
| └─ `3-Plans` | 阶段计划。安排接下来要做的事 |
| **02-Life** | 人生方向。记录长期选择及其依据 |
| ├─ `1-Vision` | 愿景。你想过怎样的生活 |
| ├─ `2-Goal` | 目标。希望在何时取得什么结果 |
| ├─ `3-Strategy` | 策略。选择实现目标的路径和取舍 |
| └─ `4-Decision` | 决策。记录重要选择、理由和后续结果 |
| **03-Area** | 长期关注的生活领域，按主题持续积累 |
| ├─ `1-Career` | 事业。工作经历、经营经验和职业资源 |
| ├─ `2-Finance` | 财务。收支、投资和保障 |
| ├─ `3-Growth` | 成长。学习、沟通和自我管理 |
| ├─ `4-Health` | 健康。日常保健和就医记录 |
| ├─ `5-Relationship` | 关系。家庭、朋友和其他人际交往 |
| ├─ `6-Daily Living` | 日常生活。居家、饮食和数字生活 |
| └─ `7-Leisure` | 休闲。兴趣、放松和旅行 |
| **04-Project** | 有完成标准的项目。记录目标、进展和下一步 |
| **05-Note** | 个人笔记。保留自己的思考和可复用的知识 |
| **06-Workspace** | Agent 工作区。每项任务单独建一个文件夹 |
| └─ `Task Template` | 任务模板。复制后用任务名命名 |
| ├─ `Inputs` | 这次任务专用的资料。已有笔记可直接引用 |
| ├─ `Work` | Agent 生成的草稿、计算表等过程文件 |
| └─ `Outputs` | Agent 提交给你审阅的成果 |
| **07-System** | 管理这套知识库时反复用到的规则和方法 |
| ├─ `Agents` | Agent 的职责、工作范围和指令 |
| ├─ `SOP` | 可重复执行的操作步骤和检查清单 |
| └─ `Skills` | 可复用的技能文件和使用说明 |
| **08-Extras** | 笔记引用的素材和辅助文件 |
| ├─ `00-Attachments` | 附件。默认保存粘贴的图片等文件 |
| ├─ `01-Templates` | 笔记模板。Obsidian 从这里插入模板 |
| ├─ `02-Fonts` | 字体资源 |
| ├─ `03-Others` | 暂时不属于其他类别的辅助文件 |
| ├─ `04-Clippings` | 网页剪藏、文章摘录和原文资料 |
| └─ `Excalidraw` | 绘图资源预留目录。该插件需另装 |
| **99-Archive** | 归档。保存已结束的项目和不再活跃的资料 |

`00-Inbox`、`04-Project`、`05-Note` 和 `99-Archive` 没有预设子目录，可按需创建。

<details>
<summary>完整目录树（65 个内容文件夹）</summary>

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

隐藏目录 `.obsidian` 存放主题、插件和知识库设置。

</details>

## 包含内容

- **[分层空目录](#目录结构)**，含 7 个生活领域和可复制的任务工作区。
- **Minimal 主题和 6 个可选社区插件**，包括 Calendar、Tasks、Dataview、Outliner、Linter 和 Minimal Theme Settings。
- **[中文指南](Agentic%20Second%20Brain%20for%20Obsidian/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)和[英文指南](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md)**，分别介绍个人知识管理、多 Agent 协作、目录结构和插件设置。

请把日常使用的知识库保存在私人空间，公开分享前检查笔记、附件和配置。

[MIT 许可](LICENSE) · [插件和主题来源](THIRD-PARTY-NOTICES.md) · [插件安全说明](https://obsidian.md/help/plugin-security)
