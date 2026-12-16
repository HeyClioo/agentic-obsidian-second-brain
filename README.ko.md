<h1 align="center"><a name="readme-top"></a><img src=".github/assets/cover.svg" width="100%" alt="Agentic Second Brain for Obsidian"></h1>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <b>한국어</b></p>

<p align="center"><strong>AI와는 필요한 노트만 공유하고,<br>내 생각은 내 말로 남기세요.</strong></p>

<p align="center"><strong><a href="https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip">ZIP 다운로드</a></strong> · <a href="#ai에게-설치-요청하기">AI로 설치</a> · <a href="https://agentic-obsidian-second-brain.vercel.app/">웹사이트(영어)</a></p>

**Agentic Second Brain**은 옵시디언용 세컨드 브레인 템플릿입니다. 목표와 분야별로 노트를 정리하고 여러 AI 에이전트가 함께 참고할 자료를 고르세요. AI가 만든 초안과 결과물은 작업별 폴더에 따로 보관합니다.

<p align="center"><a href="#포함된-항목">미리보기</a> · <a href="#폴더-구조">폴더 구조</a> · <a href="#자주-묻는-질문">FAQ</a></p>

## 시작하기

폴더 65개 · Minimal 테마 · 선택 플러그인 6개 · 영어 및 중국어 가이드

### AI에게 설치 요청하기

웹과 로컬 파일에 접근할 수 있는 AI에게 아래 두 줄을 함께 보내세요.

```
이 옵시디언 보관함을 설치해 주세요.
https://raw.githubusercontent.com/HeyClioo/agentic-obsidian-second-brain/main/INSTALL.md
```

### 직접 설치하기

1. [**ZIP 파일을 다운로드**](https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip)하고 압축을 풉니다. 숨겨진 `.obsidian` 폴더도 그대로 두세요.
2. [Obsidian](https://obsidian.md/download)에서 **보관함 폴더 열기**를 선택하고 `Agentic Second Brain for Obsidian` 폴더를 엽니다.
3. [영어 가이드](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md) 또는 [중국어 간체 가이드](Agentic%20Second%20Brain%20for%20Obsidian/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)를 엽니다. 제한 모드에서도 노트를 작성할 수 있습니다.

## 포함된 항목

[폴더 둘러보기(영어)](https://agentic-obsidian-second-brain.vercel.app/#vault) · [영어 가이드](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md) · [중국어 가이드](Agentic%20Second%20Brain%20for%20Obsidian/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)

[![왼쪽에 작업 폴더가, 오른쪽에 영어 가이드가 열린 Obsidian 화면입니다.](.github/assets/vault-en.png)](https://agentic-obsidian-second-brain.vercel.app/#vault)

**선택 플러그인** · Calendar, Tasks, Dataview, Outliner, Linter, Minimal Theme Settings

## 이 템플릿을 만든 이유

> 몇 년 뒤 노트를 다시 열었을 때, 왜 그런 결정을 내렸고 무엇을 계기로 생각이 바뀌었는지 되짚어 보고 싶었습니다. 도구와 AI 모델이 바뀌어도 고민의 과정은 제 말로 남겨 두고 싶습니다.

## 이 구조의 장점

- **생각의 흐름을 기록합니다.** 일지를 쓰고 프로젝트에 목표와 결정의 근거를 연결합니다.
- **반복 설명을 줄입니다.** 도구를 바꾸거나 새 대화를 시작해도 같은 노트를 참고 자료로 지정할 수 있습니다.
- **여러 작업을 동시에 진행합니다.** 에이전트들은 자료를 함께 읽고 초안과 결과물을 작업별로 나눠 저장합니다.
- **직접 판단합니다.** AI의 답변은 작업 폴더에 남겨 두고, 받아들인 내용과 이유를 `05-Note`에 자신의 말로 기록합니다.

## 폴더 구조

먼저 **최상위 폴더 10개**를 살펴보세요. 내 생각은 `05-Note`에, 에이전트의 작업 파일은 `06-Workspace`에 보관합니다.

| 폴더 | 저장할 내용 |
| --- | --- |
| **00-Inbox** | 새 노트와 분류하기 전의 아이디어 |
| **01-Calendar** | 일지, 주간 회고, 계획 |
| **02-Life** | 장기 목표와 전략, 주요 결정 |
| **03-Area** | 직업과 건강을 비롯한 7가지 생활 영역의 자료 |
| **04-Project** | 프로젝트 진행 상황과 다음 할 일 |
| **05-Note** | 직접 정리한 생각과 다시 활용할 지식 |
| **06-Workspace** | 에이전트에게 맡긴 작업별 공간 |
| **07-System** | 에이전트 지침, 작업 절차, 스킬 |
| **08-Extras** | 첨부 파일, 노트 템플릿, 웹에서 수집한 자료 |
| **99-Archive** | 끝난 프로젝트와 과거 자료 |

<details>
<summary><strong>하위 폴더 24개와 작업용 폴더 3개</strong></summary>

**01-Calendar**

- `1-Daily` — 하루 동안 있었던 일과 느낀 점
- `2-Weekly` — 한 주의 진행 상황과 막혔던 부분
- `3-Plans` — 앞으로 몇 주 또는 몇 달 동안의 계획

**02-Life**

- `1-Vision` — 앞으로 어떤 삶을 살고 싶은지에 대한 기록
- `2-Goal` — 언제까지 무엇을 이루고 싶은지에 대한 기록
- `3-Strategy` — 목표를 달성하기 위한 방법과 우선순위
- `4-Decision` — 중요한 결정과 그 이유, 이후의 결과

**03-Area**

- `1-Career` — 직장 경험, 사업 기록, 경력 개발 자료
- `2-Finance` — 수입과 지출, 투자, 보험 관련 기록
- `3-Growth` — 학습, 의사소통, 자기 관리
- `4-Health` — 평소 건강 관리와 진료 기록
- `5-Relationship` — 가족, 친구 등 주변 사람들과의 관계
- `6-Daily Living` — 주거, 식생활, 디지털 환경 관리
- `7-Leisure` — 취미, 휴식, 여행

**06-Workspace**

- `Task Template` — 복사한 뒤 작업 이름을 붙여 쓰는 기본 폴더
  - `Inputs` — 해당 작업에 필요한 자료. 기존 노트는 파일 경로로 참조
  - `Work` — 에이전트가 작성 중인 초안, 계산 내역, 중간 파일
  - `Outputs` — 에이전트가 검토를 위해 제출한 결과물

**07-System**

- `Agents` — 에이전트의 역할, 작업 범위, 지침
- `SOP` — 반복 작업의 절차와 체크리스트
- `Skills` — 재사용할 수 있는 스킬 파일과 사용법

**08-Extras**

- `00-Attachments` — 붙여 넣은 이미지와 첨부 파일의 기본 저장 위치
- `01-Templates` — Obsidian의 템플릿 기능으로 삽입할 노트 양식
- `02-Fonts` — 글꼴 파일
- `03-Others` — 다른 분류에 속하지 않는 보조 파일
- `04-Clippings` — 웹에서 수집한 글과 발췌문, 원문 자료
- `Excalidraw` — 그림과 스크립트를 위한 공간. 플러그인은 별도 설치

`00-Inbox`, `04-Project`, `05-Note`, `99-Archive`에는 미리 만든 하위 폴더가 없습니다. 필요할 때 직접 추가하세요.

</details>

<details>
<summary><strong>폴더 65개 전체 구조 보기</strong></summary>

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

숨겨진 `.obsidian` 폴더에는 테마, 플러그인, 보관함 설정이 들어 있습니다.

</details>

## 자주 묻는 질문

### 이미 사용 중인 보관함에도 적용할 수 있나요?

먼저 템플릿을 별도의 보관함으로 열어 본 뒤 필요한 폴더와 정리 방식만 적용하세요. 기존 보관함에 내용을 복사하기 전에 백업하고 이름이 같은 폴더를 비교하세요. 기존 `.obsidian` 폴더를 덮어쓰지 말고 테마와 플러그인은 따로 설정하세요.

GitHub의 **Use this template** 기능을 사용하거나 저장소를 복제한 경우, 이 저장소의 [.gitignore](.gitignore)는 템플릿에 포함된 파일만 추적하도록 설정되어 있습니다. 새로 만든 개인 노트는 기본적으로 추적되지 않습니다. 개인 노트를 Git으로 관리하려면 이 규칙을 확인하고 저장소를 비공개로 유지하세요.

### 옵시디언에 AI 플러그인을 설치해야 하나요?

아니요. AI 구독이나 커뮤니티 플러그인 없이도 옵시디언에서 Markdown 노트를 작성할 수 있습니다. 템플릿에 AI 모델이나 에이전트 자동 실행 기능은 포함되어 있지 않습니다.

### 옵시디언 노트를 AI 에이전트의 컨텍스트로 사용하려면 어떻게 하나요?

작업에 필요한 Markdown 파일을 골라 각 에이전트에 경로를 알려 주세요. Claude Code나 Codex 등 사용하는 도구에서 원본에 읽기 권한만 부여하세요. 폴더만 나눠서는 접근 권한을 제한할 수 없습니다.

### AI가 만든 파일과 내 노트를 어떻게 구분하나요?

작업마다 `06-Workspace/Task Template`을 복사해 작업 이름을 붙입니다. 자료는 `Inputs`에 넣고 에이전트에게 초안은 `Work`, 결과물은 `Outputs`에 저장하도록 요청하세요. 검토 후 내 생각을 `05-Note`에 적습니다.

---

일상적으로 쓰는 보관함은 비공개로 유지하세요. 공유하기 전에 노트, 첨부 파일, 설정을 확인하고 신뢰할 수 있는 플러그인만 활성화하세요.

**피드백** · 설치 문제, 폴더 구성 제안, 번역 수정은 [GitHub Issues](https://github.com/HeyClioo/agentic-obsidian-second-brain/issues)에 남겨 주세요. 문제를 보고할 때는 운영체제, Obsidian 버전, 재현 단계를 함께 적어 주세요.

[MIT 라이선스](LICENSE) · [플러그인 및 테마 출처](THIRD-PARTY-NOTICES.md) · [플러그인 안전 정보](https://obsidian.md/help/plugin-security) · [↑ 맨 위로](#readme-top)
