<h1 align="center"><img src=".github/assets/cover.svg" width="100%" alt="Agentic Second Brain for Obsidian"></h1>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <b>日本語</b> · <a href="README.ko.md">한국어</a></p>

<p align="center"><strong>AI に渡すのは、選んだノート。<br>自分の考えは、自分の言葉で。</strong></p>

<p align="center"><strong><a href="https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip">ZIPを入手</a></strong> · <a href="#使い方">使い方</a> · <a href="https://agentic-obsidian-second-brain.vercel.app/">公式サイト（英語）</a></p>

**Agentic Second Brain for Obsidian** は、Obsidian で「セカンドブレイン」を作るための保管庫テンプレートです。無料で使え、ソースも公開しています。目標・生活分野・プロジェクトごとにノートを整理し、必要なものだけを選んで複数の AI エージェントと共有できます。AI の下書きや成果物はタスクごとにまとめ、自分の考えを記したノートと分けて保存します。

<p align="center"><a href="#フォルダ構成">65 フォルダ</a> · Minimal · プラグイン 6 種<br>英語・中国語のガイド · <a href="#よくある質問">FAQ</a></p>

[![Minimal テーマを適用した Obsidian。左にタスクのフォルダ、右に英語版ガイド。クリックすると英語のフォルダ一覧を開きます。](.github/assets/vault-en.png)](https://agentic-obsidian-second-brain.vercel.app/#vault)

## このテンプレートに込めた思い

何年か経ってノートを開いたとき、あのときなぜそう決めたのか、その後何をきっかけに考えが変わったのかをたどれるようにしたい。ツールや AI モデルが変わっても、考えてきた過程は手元に残しておきたいと思っています。

**自分の知識は長期的な目標や生活の分野ごとに、エージェントの作業はタスクごとに整理します。**

## この仕組みでできること

- **考えの変化をたどる。** 日々の記録を時系列で残し、分野ごとに学びをまとめます。プロジェクトには、目標や判断の根拠を記したノートをリンクします。
- **同じノートを何度でも活用する。** ツールを替えたり、新しい会話を始めたりしても、元のノートを参照先に指定すれば、背景を説明し直す手間が省けます。
- **複数の作業を並行して進める。** エージェントは同じ資料を参照しながら、タスク別の作業フォルダに下書きと成果物を保存できます。
- **自分で判断する。** AI の出力をそのまま残しておくと、後から読み返し、何を採用したか、その理由とともに自分の言葉で書き留められます。

## 使い方

### AI にセットアップを頼む

ファイルをダウンロードしてパソコンに保存できる AI アシスタントに、次の文を送ってください。

```
この手順で Obsidian に新しい保管庫を作ってください。
https://raw.githubusercontent.com/HeyClioo/agentic-obsidian-second-brain/main/INSTALL.md
```

### 手動でセットアップする

1. [**保管庫の ZIP をダウンロード**](https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip)して展開します。隠しフォルダ `.obsidian` もそのまま残してください。
2. [Obsidian](https://obsidian.md/download) で「**保管庫としてフォルダを開く**」を選び、展開した [**Agentic Second Brain for Obsidian**](Agentic%20Second%20Brain%20for%20Obsidian/) フォルダを指定します。
3. 同梱のガイドは [**英語版**](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md) と [**中国語版（簡体字）**](Agentic%20Second%20Brain%20for%20Obsidian/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md) の 2 種類です。Markdown ノートは制限モードのままでも書けます。コミュニティプラグインは信頼できるものだけを有効にしてください。

## よくある質問

### Obsidian のノートを AI のコンテキストとして使うには？

タスクに関係する Markdown ファイルを選び、各エージェントにファイルのパスを伝えます。ツール側で設定できる場合は、元のノートへのアクセスを読み取り専用にします。保管庫全体をコピーせずに、複数のエージェントが同じノートを参照できます。

### AI が生成したファイルと自分のノートを分けるには？

自分の考えは `05-Note` に書きます。タスクごとに `06-Workspace` 内の `Task Template` を複製し、タスク名を付けます。専用の資料は `Inputs` に入れ、下書きは `Work`、確認用の成果物は `Outputs` に保存するようエージェントに指示します。自分のノートに何を取り入れるかは、内容を確認してから決められます。

### Obsidian に AI プラグインを入れる必要はありますか？

いいえ。AI を使わずに保管庫だけでも利用できます。Claude Code や Codex を使う場合は、各ツールで読み書きの権限を設定してください。フォルダを分けるだけではアクセスを制限できません。AI モデルやエージェントの自動実行機能は含まれていません。

## フォルダ構成

第 1 階層に 10 個、第 2 階層に 24 個のフォルダがあります。太字は第 1 階層です。`Task Template` の中にある 3 個の作業用フォルダも表に載せています。

| フォルダ | 保存するもの |
| --- | --- |
| **00-Inbox** | 新しいノートの既定の保存先。整理する前のアイデアを一時的に置く場所 |
| **01-Calendar** | 日々の記録、振り返り、予定 |
| ├─ `1-Daily` | その日の出来事や感じたこと |
| ├─ `2-Weekly` | 1 週間の進捗とつまずいた点 |
| └─ `3-Plans` | これからの数週間や数か月の計画 |
| **02-Life** | 人生の方向性や、長期的な選択の根拠 |
| ├─ `1-Vision` | これからどんな暮らしをしたいか |
| ├─ `2-Goal` | いつまでに何を達成したいか |
| ├─ `3-Strategy` | 目標を達成するための方針と優先順位 |
| └─ `4-Decision` | 重要な判断とその理由、後から分かった結果 |
| **03-Area** | 継続して取り組む 7 つの生活分野 |
| ├─ `1-Career` | 仕事の経験、事業の記録、キャリアに役立つ資料 |
| ├─ `2-Finance` | 家計、投資、保険などの記録 |
| ├─ `3-Growth` | 学習、コミュニケーション、自己管理 |
| ├─ `4-Health` | 日々の体調管理と受診記録 |
| ├─ `5-Relationship` | 家族や友人など、人との関わり |
| ├─ `6-Daily Living` | 住まい、食事、デジタル環境の管理 |
| └─ `7-Leisure` | 趣味、休息、旅行 |
| **04-Project** | 完了条件のあるプロジェクトの目標、進捗、次にやること |
| **05-Note** | 自分で考えたことや、後で活用したい知識 |
| **06-Workspace** | エージェントに依頼するタスクごとの作業場所 |
| └─ `Task Template` | 複製してタスク名を付けるひな形 |
| ├─ `Inputs` | そのタスク専用の資料。既存のノートはパスで参照 |
| ├─ `Work` | エージェントの下書き、計算結果、作業中のファイル |
| └─ `Outputs` | 自分で確認するためにエージェントが提出した成果物 |
| **07-System** | 保管庫の運用に繰り返し使うルールや手順 |
| ├─ `Agents` | エージェントの役割、担当範囲、指示 |
| ├─ `SOP` | 定型作業の手順書やチェックリスト |
| └─ `Skills` | 再利用できるスキルファイルと使い方 |
| **08-Extras** | ノートに添える素材や参考資料 |
| ├─ `00-Attachments` | 貼り付けた画像や添付ファイルの既定の保存先 |
| ├─ `01-Templates` | Obsidian のテンプレート機能で挿入するノートのひな形 |
| ├─ `02-Fonts` | フォントファイル |
| ├─ `03-Others` | 他の分類に当てはまらない補助ファイル |
| ├─ `04-Clippings` | ウェブページの切り抜き、記事の抜粋、原文 |
| └─ `Excalidraw` | 図やスクリプト用の場所。プラグインは別途インストール |
| **99-Archive** | 完了したプロジェクトや、使わなくなった資料 |

`00-Inbox`、`04-Project`、`05-Note`、`99-Archive` には、あらかじめサブフォルダを設けていません。必要に応じて追加してください。

<details>
<summary>全 65 フォルダのツリーを表示</summary>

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

## 同梱内容

- **[空のフォルダ一式](#フォルダ構成)**。7 つの生活分野と、複製して使えるタスク用の作業フォルダがあります。
- **Minimal テーマと 6 種類のコミュニティプラグイン**。Calendar、Tasks、Dataview、Outliner、Linter、Minimal Theme Settings を必要に応じて有効にできます。
- **[英語版ガイド](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md)と[中国語版ガイド（簡体字）](Agentic%20Second%20Brain%20for%20Obsidian/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)**。ノートの整理、複数のエージェントとの作業、フォルダ構成、プラグインの設定を解説しています。

普段使う保管庫は非公開で管理してください。コピーを共有する前に、ノート、添付ファイル、設定を確認しましょう。

[MIT ライセンス](LICENSE) · [プラグインとテーマのクレジット](THIRD-PARTY-NOTICES.md) · [プラグインの安全性](https://obsidian.md/help/plugin-security)
