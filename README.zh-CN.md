<h1 align="center"><a name="readme-top"></a><img src=".github/assets/cover.svg" width="100%" alt="Agentic Second Brain for Obsidian"></h1>

<p align="center"><a href="README.md">English</a> · <b>简体中文</b> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a></p>

<p align="center"><strong>让 AI 用得上你的积累，<br>也让你看得清自己的思考。</strong></p>

<p align="center"><strong><a href="https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip">下载 ZIP</a></strong> · <a href="#让-ai-帮你安装">让 AI 安装</a> · <a href="https://agentic-obsidian-second-brain.vercel.app/zh/">官网</a></p>

**Agentic Second Brain** 是一套免费开源的 Obsidian 第二大脑模板。按目标、领域和项目整理个人笔记，让多个 AI Agent 共用你选定的笔记作为上下文。AI 的草稿和成果按任务单独存放。

<p align="center"><a href="#包含内容">界面预览</a> · <a href="#目录结构">目录速查</a> · <a href="#常见问题">常见问题</a></p>

## 快速开始

65 个文件夹 · Minimal 主题 · 6 个可选插件 · 中英文指南

### 让 AI 帮你安装

将下面两行发给能联网和读写文件的 AI。

```
帮我安装这套 Obsidian 第二大脑模板。
https://raw.githubusercontent.com/HeyClioo/agentic-obsidian-second-brain/main/INSTALL.md
```

### 手动安装

1. [**下载 ZIP**](https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip) 并解压，保留隐藏文件夹 `.obsidian`。
2. 在 [Obsidian](https://obsidian.md/download) 选择「**打开本地仓库**」，选中 `Agentic Second Brain for Obsidian` 文件夹。
3. 打开[**使用说明**](Agentic%20Second%20Brain%20for%20Obsidian/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)。可以先在安全模式下写笔记，之后按需启用插件。

## 包含内容

[在线浏览目录](https://agentic-obsidian-second-brain.vercel.app/zh/#vault) · [中文指南](Agentic%20Second%20Brain%20for%20Obsidian/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md) · [英文指南](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md)

[![Obsidian 实际界面。左侧是展开的任务目录，右侧是中文使用说明。](.github/assets/vault-zh.png)](https://agentic-obsidian-second-brain.vercel.app/zh/#vault)

**Minimal 主题**已配好。可选插件包括 Calendar、Tasks、Dataview、Outliner、Linter 和 Minimal Theme Settings。

## 设计愿景

> 我希望多年后再打开一篇笔记，依然看得清当时为什么做出那个决定，后来又是什么改变了我的判断。工具和模型会换，自己的思考过程值得长久保留。

## 这套设计的价值

- **有序积累。** 用日记串起时间线，把项目与长期目标、决策依据关联起来。
- **复用上下文。** 换工具或开新对话时，直接指定已有笔记，减少重复解释。
- **并行协作。** 多个 Agent 可以读同一份资料，各项任务的草稿和成果分开保存。
- **独立判断。** 把 AI 原稿留在任务目录，在 `05-Note` 用自己的话写下认同的观点和理由。

## 目录结构

先看 **10 个一级目录**。自己的思考写进 `05-Note`，交给 Agent 的任务放在 `06-Workspace`。

| 目录层级 | 放什么 |
| --- | --- |
| **00-Inbox** | 新笔记和待整理的想法 |
| **01-Calendar** | 日记、周回顾、阶段计划 |
| **02-Life** | 长期目标、策略和决策 |
| **03-Area** | 事业、健康等七个领域 |
| **04-Project** | 项目进展和下一步行动 |
| **05-Note** | 个人思考和可复用的知识 |
| **06-Workspace** | 按任务分开的 AI 工作区 |
| **07-System** | Agent 指令、流程和技能 |
| **08-Extras** | 附件、模板和网页剪藏 |
| **99-Archive** | 已结束的项目和旧资料 |

<details>
<summary><strong>24 个二级目录和 3 个任务子目录</strong></summary>

**01-Calendar**

- `1-Daily` — 日记。记录当天发生的事和感受
- `2-Weekly` — 周回顾。总结进展，找出卡住的地方
- `3-Plans` — 阶段计划。安排接下来要做的事

**02-Life**

- `1-Vision` — 愿景。你想过怎样的生活
- `2-Goal` — 目标。希望在何时取得什么结果
- `3-Strategy` — 策略。选择实现目标的路径和取舍
- `4-Decision` — 决策。记录重要选择、理由和后续结果

**03-Area**

- `1-Career` — 事业。工作经历、经营经验和职业资源
- `2-Finance` — 财务。收支、投资和保障
- `3-Growth` — 成长。学习、沟通和自我管理
- `4-Health` — 健康。日常保健和就医记录
- `5-Relationship` — 关系。家庭、朋友和其他人际交往
- `6-Daily Living` — 日常生活。居家、饮食和数字生活
- `7-Leisure` — 休闲。兴趣、放松和旅行

**06-Workspace**

- `Task Template` — 任务模板。复制后用任务名命名
  - `Inputs` — 这次任务专用的资料。已有笔记可直接引用
  - `Work` — Agent 生成的草稿、计算表等过程文件
  - `Outputs` — Agent 提交给你审阅的成果

**07-System**

- `Agents` — Agent 的职责、工作范围和指令
- `SOP` — 可重复执行的操作步骤和检查清单
- `Skills` — 可复用的技能文件和使用说明

**08-Extras**

- `00-Attachments` — 附件。默认保存粘贴的图片等文件
- `01-Templates` — 笔记模板。Obsidian 从这里插入模板
- `02-Fonts` — 字体资源
- `03-Others` — 暂时不属于其他类别的辅助文件
- `04-Clippings` — 网页剪藏、文章摘录和原文资料
- `Excalidraw` — 绘图资源预留目录。该插件需另装

`00-Inbox`、`04-Project`、`05-Note` 和 `99-Archive` 没有预设子目录，可按需创建。

</details>

<details>
<summary><strong>完整目录树（65 个内容文件夹）</strong></summary>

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

## 常见问题

### 已经有 Obsidian 知识库，怎么接入？

先把模板作为独立知识库打开，再按需采用其中的目录和组织方式。向现有知识库复制内容前，先备份并比较同名目录。保留原有的 `.obsidian` 设置，主题和插件单独配置，不要直接覆盖该文件夹。

如果通过 GitHub 的 **Use this template** 或克隆仓库开始使用，本仓库的 [.gitignore](.gitignore) 只跟踪模板随附的文件，新增个人笔记默认会被忽略。如需用 Git 管理自己的笔记，请先检查这些规则，并保持该仓库私密。

### 需要安装 AI 插件才能用吗？

不需要。直接用 Obsidian 就能写 Markdown 笔记，无需订阅 AI 服务或开启社区插件。模板不含 AI 模型或自动调度功能。

### 如何把 Obsidian 笔记用作 AI 上下文？

选择与任务相关的 Markdown 笔记，把文件路径告诉各个 Agent。使用 Claude Code、Codex 等工具时，尽量将原始笔记设为只读。文件夹本身不限制访问。

### 多 Agent 协作时，怎么把 AI 生成的内容和个人笔记分开？

为每项任务复制一份 `06-Workspace/Task Template`，将副本改成任务名。资料放入 `Inputs`，让 Agent 把草稿写进 `Work`，把成果存到 `Outputs`。审阅后，再把自己的判断写进 `05-Note`。

---

日常使用的知识库请保持私密。分享副本前检查笔记、附件和设置，只启用你信任的插件。

**提交反馈** · 安装问题、目录使用建议和翻译纠错请提交 [GitHub Issue](https://github.com/HeyClioo/agentic-obsidian-second-brain/issues)。反馈问题时，请附上操作系统、Obsidian 版本和复现步骤。

[MIT 许可](LICENSE) · [插件和主题来源](THIRD-PARTY-NOTICES.md) · [插件安全说明](https://obsidian.md/help/plugin-security) · [↑ 返回顶部](#readme-top)
