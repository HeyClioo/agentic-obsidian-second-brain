<h1 align="center"><a name="readme-top"></a><img src=".github/assets/cover.svg" width="100%" alt="Agentic Second Brain for Obsidian"></h1>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <b>日本語</b> · <a href="README.ko.md">한국어</a></p>

<p align="center"><strong>AI に渡すのは、選んだノート。<br>自分の考えは、自分の言葉で。</strong></p>

<p align="center"><strong><a href="https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip">ZIPを入手</a></strong> · <a href="#ai-にセットアップを頼む">AI に頼む</a> · <a href="https://agentic-obsidian-second-brain.vercel.app/">サイト（英語）</a></p>

**Agentic Second Brain** は、Obsidian でセカンドブレインを作るための無料の保管庫テンプレートです。ノートは目標や分野ごとに整理し、必要なものだけを複数の AI エージェントと共有できます。下書きや成果物はタスク別に保存します。

<p align="center"><a href="#同梱内容">画面を見る</a> · <a href="#フォルダ構成">フォルダ構成</a> · <a href="#よくある質問">FAQ</a></p>

## 使い方

65 フォルダ · Minimal テーマ · プラグイン 6 種（任意） · 英語・中国語ガイド

### AI にセットアップを頼む

ファイルをダウンロードして保存できる AI に、次の 2 行をまとめて送ります。

```
この手順で保管庫を作ってください。
https://raw.githubusercontent.com/HeyClioo/agentic-obsidian-second-brain/main/INSTALL.md
```

### 手動でセットアップする

1. [**ZIP をダウンロード**](https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip)して展開します。隠しフォルダ `.obsidian` は残してください。
2. [Obsidian](https://obsidian.md/download) で「**保管庫としてフォルダを開く**」を選び、`Agentic Second Brain for Obsidian` を指定します。
3. [英語版](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md) または [中国語版（簡体字）](Agentic%20Second%20Brain%20for%20Obsidian/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md) のガイドを開きます。制限モードのままでもノートを書けます。

## 同梱内容

[フォルダを見てみる（英語）](https://agentic-obsidian-second-brain.vercel.app/#vault) · [英語版ガイド](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md) · [中国語版ガイド](Agentic%20Second%20Brain%20for%20Obsidian/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)

[![Obsidian のサイドバーにタスク用フォルダ、エディタに英語版ガイドを表示した画面。](.github/assets/vault-en.png)](https://agentic-obsidian-second-brain.vercel.app/#vault)

**必要に応じて使えるプラグイン** · Calendar、Tasks、Dataview、Outliner、Linter、Minimal Theme Settings。

## このテンプレートに込めた思い

> 何年かたってノートを開いたとき、なぜそう決めたのか、その後何をきっかけに考えが変わったのかをたどりたい。ツールや AI モデルが変わっても、自分の考えの軌跡は手元に残しておきたいと思っています。

## この仕組みでできること

- **考えの変化をたどる。** 日々の記録を残し、プロジェクトに目標や判断の根拠をリンクします。
- **背景を共有する。** ツールや会話が変わっても、元のノートを指定すれば説明の手間が省けます。
- **並行して作業する。** 同じ資料を参照しながら、タスクごとに下書きと成果物を保存できます。
- **自分で判断する。** AI の出力は作業フォルダに残し、採用した内容と理由を `05-Note` に自分の言葉で書きます。

## フォルダ構成

まずは **10 個の最上位フォルダ** から。自分の考えは `05-Note` に、エージェントの作業は `06-Workspace` にまとめます。

| フォルダ | 保存するもの |
| --- | --- |
| **00-Inbox** | 新しいノートや整理前のアイデア |
| **01-Calendar** | 日記、週の振り返り、予定 |
| **02-Life** | 長期目標、方針、重要な判断 |
| **03-Area** | 仕事や健康など、生活の 7 分野の資料 |
| **04-Project** | 進行中のプロジェクトと次にやること |
| **05-Note** | 自分の考えや再利用したい知識 |
| **06-Workspace** | エージェントに依頼するタスク別の作業場所 |
| **07-System** | エージェントへの指示、手順書、スキル |
| **08-Extras** | 添付ファイル、テンプレート、ウェブの切り抜き |
| **99-Archive** | 完了したプロジェクトや過去の資料 |

<details>
<summary><strong>第 2 階層の 24 フォルダとタスク用の 3 フォルダ</strong></summary>

**01-Calendar**

- `1-Daily` — その日の出来事や感じたこと
- `2-Weekly` — 1 週間の進捗とつまずいた点
- `3-Plans` — これからの数週間や数か月の計画

**02-Life**

- `1-Vision` — これからどんな暮らしをしたいか
- `2-Goal` — いつまでに何を達成したいか
- `3-Strategy` — 目標を達成するための方針と優先順位
- `4-Decision` — 重要な判断とその理由、後から分かった結果

**03-Area**

- `1-Career` — 仕事の経験、事業の記録、キャリアに役立つ資料
- `2-Finance` — 家計、投資、保険などの記録
- `3-Growth` — 学習、コミュニケーション、自己管理
- `4-Health` — 日々の体調管理と受診記録
- `5-Relationship` — 家族や友人など、人との関わり
- `6-Daily Living` — 住まい、食事、デジタル環境の管理
- `7-Leisure` — 趣味、休息、旅行

**06-Workspace**

- `Task Template` — 複製してタスク名を付けるひな形
  - `Inputs` — そのタスク専用の資料。既存のノートはパスで参照
  - `Work` — エージェントの下書き、計算結果、作業中のファイル
  - `Outputs` — 自分で確認するためにエージェントが提出した成果物

**07-System**

- `Agents` — エージェントの役割、担当範囲、指示
- `SOP` — 定型作業の手順書やチェックリスト
- `Skills` — 再利用できるスキルファイルと使い方

**08-Extras**

- `00-Attachments` — 貼り付けた画像や添付ファイルの既定の保存先
- `01-Templates` — Obsidian のテンプレート機能で挿入するノートのひな形
- `02-Fonts` — フォントファイル
- `03-Others` — 他の分類に当てはまらない補助ファイル
- `04-Clippings` — ウェブページの切り抜き、記事の抜粋、原文
- `Excalidraw` — 図やスクリプト用の場所。プラグインは別途インストール

`00-Inbox`、`04-Project`、`05-Note`、`99-Archive` には、あらかじめサブフォルダを設けていません。必要に応じて追加してください。

</details>

<details>
<summary><strong>全 65 フォルダのツリーを表示</strong></summary>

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

隠しフォルダ `.obsidian` には、テーマ、プラグイン、保管庫の設定が入っています。

</details>

## よくある質問

### すでに使っている保管庫にも取り入れられますか？

まずテンプレートを別の保管庫として開き、必要なフォルダや整理方法だけを取り入れてください。既存の保管庫にコピーする前に、バックアップを取り、同名のフォルダを比較します。既存の `.obsidian` フォルダは上書きせず、テーマやプラグインは個別に設定してください。

GitHub の **Use this template** やクローンを使う場合、このリポジトリの [.gitignore](.gitignore) はテンプレートに同梱されたファイルだけを追跡対象にしています。新しい個人ノートは初期状態では追跡されません。自分のノートを Git で管理する場合は、このルールを確認し、リポジトリを非公開にしてください。

### Obsidian に AI プラグインを入れる必要はありますか？

いいえ。AI の契約やコミュニティプラグインがなくても、Obsidian で Markdown ノートを書けます。AI モデルやエージェントの自動実行機能は含まれていません。

### Obsidian のノートを AI のコンテキストとして使うには？

必要な Markdown ファイルを選び、各エージェントにパスを伝えます。Claude Code や Codex などのツール側で、可能な限り元のノートを読み取り専用にしてください。フォルダを分けるだけではアクセスを制限できません。

### AI が生成したファイルと自分のノートを分けるには？

タスクごとに `06-Workspace/Task Template` を複製し、タスク名を付けます。資料は `Inputs` に置き、下書きは `Work`、成果物は `Outputs` に保存するよう指示します。確認後、自分の考えを `05-Note` に書きます。

---

普段使う保管庫は非公開にし、共有前にノートや添付ファイル、設定を確認してください。信頼できるプラグインだけを有効にしましょう。

**フィードバック** · インストールの問題、フォルダ構成への提案、翻訳の修正は [GitHub Issues](https://github.com/HeyClioo/agentic-obsidian-second-brain/issues) にお寄せください。問題を報告する際は、OS、Obsidian のバージョン、再現手順を添えてください。

[MIT ライセンス](LICENSE) · [プラグインとテーマのクレジット](THIRD-PARTY-NOTICES.md) · [プラグインの安全性](https://obsidian.md/help/plugin-security) · [↑ 先頭に戻る](#readme-top)
