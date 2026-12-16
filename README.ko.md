<h1 align="center"><img src=".github/assets/cover.svg" width="100%" alt="Agentic Second Brain for Obsidian"></h1>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <b>한국어</b></p>

<p align="center"><strong>AI와는 필요한 노트만 공유하고,<br>내 생각은 내 말로 남기세요.</strong></p>

<p align="center"><strong><a href="https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip">ZIP 다운로드</a></strong> · <a href="#시작하기">시작하기</a> · <a href="https://agentic-obsidian-second-brain.vercel.app/">공식 사이트(영어)</a></p>

**Agentic Second Brain for Obsidian**은 옵시디언(Obsidian)으로 세컨드 브레인을 만들 수 있는 무료 오픈 소스 보관함 템플릿입니다. 목표와 생활 영역, 프로젝트별로 노트를 정리하고, 여러 AI 에이전트가 함께 참고할 노트를 직접 고르세요. AI가 만든 초안과 결과물은 작업별 폴더에 저장해 개인 노트와 구분할 수 있습니다.

<p align="center"><a href="#폴더-구조">폴더 65개</a> · Minimal 테마 · 플러그인 6개<br>영어 및 중국어 가이드 · <a href="#자주-묻는-질문">FAQ</a></p>

[![Minimal 테마를 적용한 Obsidian 화면입니다. 왼쪽에는 작업 폴더, 오른쪽에는 영어 가이드가 열려 있습니다. 클릭하면 영어로 된 폴더 미리보기가 열립니다.](.github/assets/vault-en.png)](https://agentic-obsidian-second-brain.vercel.app/#vault)

## 이 템플릿을 만든 이유

몇 년 뒤 노트를 다시 열었을 때, 그때 왜 그런 결정을 내렸는지, 나중에 무엇을 계기로 생각이 바뀌었는지 되짚어 보고 싶었습니다. 도구와 AI 모델이 바뀌어도 그동안 고민한 과정은 오래 남겨 두고 싶습니다.

**개인 지식은 장기 목표와 생활 영역별로, 에이전트가 만든 파일은 작업별로 정리합니다.**

## 이 구조의 장점

- **생각의 변화를 되짚을 수 있습니다.** 일지에 하루를 기록하고 분야별 노트에 배운 점을 정리합니다. 프로젝트에는 목표와 결정의 근거를 담은 노트를 연결합니다.
- **배경 설명을 반복할 일이 줄어듭니다.** 도구를 바꾸거나 새 대화를 시작할 때도 같은 노트를 참고 자료로 지정할 수 있습니다.
- **여러 작업을 동시에 진행할 수 있습니다.** 같은 자료를 읽는 에이전트들이 작업별 폴더에 초안과 결과물을 따로 저장할 수 있습니다.
- **최종 판단은 직접 내립니다.** AI의 답변을 원문 그대로 보관하고, 어떤 내용을 왜 받아들였는지 자신의 말로 적어 둡니다.

## 시작하기

### AI에게 설치 요청하기

인터넷에서 파일을 내려받아 내 컴퓨터에 저장할 수 있는 AI 도우미에게 아래 문장을 보내세요.

```
이 가이드에 따라 새 옵시디언 보관함을 만들어 주세요.
https://raw.githubusercontent.com/HeyClioo/agentic-obsidian-second-brain/main/INSTALL.md
```

### 직접 설치하기

1. [**보관함 ZIP 파일을 다운로드**](https://github.com/HeyClioo/agentic-obsidian-second-brain/releases/download/v0.1.0/agentic-obsidian-second-brain-v0.1.0.zip)하고 압축을 풉니다. 숨겨진 `.obsidian` 폴더도 그대로 두세요.
2. [Obsidian](https://obsidian.md/download)에서 **보관함 폴더 열기**를 선택한 다음, 압축을 푼 [**Agentic Second Brain for Obsidian**](Agentic%20Second%20Brain%20for%20Obsidian/) 폴더를 엽니다.
3. 보관함에는 [**영어 가이드**](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md)와 [**중국어 간체 가이드**](Agentic%20Second%20Brain%20for%20Obsidian/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)가 들어 있습니다. 제한 모드에서도 Markdown 노트를 작성할 수 있습니다. 커뮤니티 플러그인은 신뢰할 수 있는 것만 활성화하세요.

## 자주 묻는 질문

### 옵시디언 노트를 AI 에이전트의 컨텍스트로 사용하려면 어떻게 하나요?

작업에 필요한 Markdown 파일을 골라 각 에이전트에 파일 경로를 알려 주세요. 도구에서 지원한다면 원본 노트에는 읽기 권한만 부여하세요. 보관함 전체를 복사하지 않아도 여러 에이전트가 같은 노트를 참고할 수 있습니다.

### AI가 만든 파일과 내 노트를 어떻게 구분하나요?

내 생각은 `05-Note`에 기록합니다. 작업마다 `06-Workspace` 안에 있는 `Task Template`을 복사한 뒤 작업 이름을 붙입니다. 작업에만 쓰는 자료는 `Inputs`에 넣고 에이전트에게 초안은 `Work`, 검토할 결과물은 `Outputs`에 저장하도록 지시하세요. 검토를 마치면 내 노트에 옮길 내용을 직접 고릅니다.

### 옵시디언에 AI 플러그인을 설치해야 하나요?

아니요. AI 없이도 보관함을 사용할 수 있습니다. Claude Code나 Codex를 사용한다면 해당 도구에서 파일 읽기 및 쓰기 권한을 설정하세요. 폴더를 나누는 것만으로는 접근 권한이 제한되지 않습니다. 템플릿에 AI 모델이나 에이전트 자동 실행 기능은 포함되어 있지 않습니다.

## 폴더 구조

최상위 폴더는 10개이고 바로 아래 단계의 폴더는 24개입니다. 최상위 폴더는 굵은 글씨로 표시했습니다. `Task Template` 안의 작업 폴더 3개도 표에 포함했습니다.

| 폴더 | 저장할 내용 |
| --- | --- |
| **00-Inbox** | 새 노트가 기본으로 저장되는 곳. 아직 분류하지 않은 아이디어도 임시로 보관 |
| **01-Calendar** | 날짜별 기록과 회고, 계획 |
| ├─ `1-Daily` | 하루 동안 있었던 일과 느낀 점 |
| ├─ `2-Weekly` | 한 주의 진행 상황과 막혔던 부분 |
| └─ `3-Plans` | 앞으로 몇 주 또는 몇 달 동안의 계획 |
| **02-Life** | 삶의 방향과 장기적인 선택의 근거 |
| ├─ `1-Vision` | 앞으로 어떤 삶을 살고 싶은지에 대한 기록 |
| ├─ `2-Goal` | 언제까지 무엇을 이루고 싶은지에 대한 기록 |
| ├─ `3-Strategy` | 목표를 달성하기 위한 방법과 우선순위 |
| └─ `4-Decision` | 중요한 결정과 그 이유, 이후의 결과 |
| **03-Area** | 지속적으로 관리할 7가지 생활 영역 |
| ├─ `1-Career` | 직장 경험, 사업 기록, 경력 개발 자료 |
| ├─ `2-Finance` | 수입과 지출, 투자, 보험 관련 기록 |
| ├─ `3-Growth` | 학습, 의사소통, 자기 관리 |
| ├─ `4-Health` | 평소 건강 관리와 진료 기록 |
| ├─ `5-Relationship` | 가족, 친구 등 주변 사람들과의 관계 |
| ├─ `6-Daily Living` | 주거, 식생활, 디지털 환경 관리 |
| └─ `7-Leisure` | 취미, 휴식, 여행 |
| **04-Project** | 완료 기준이 있는 프로젝트의 목표와 진행 상황, 다음 할 일 |
| **05-Note** | 직접 정리한 생각과 나중에 다시 활용할 지식 |
| **06-Workspace** | AI 에이전트에 맡기는 작업별 공간 |
| └─ `Task Template` | 복사한 뒤 작업 이름을 붙여 쓰는 기본 폴더 |
| ├─ `Inputs` | 해당 작업에 필요한 자료. 기존 노트는 파일 경로로 참조 |
| ├─ `Work` | 에이전트가 작성 중인 초안, 계산 내역, 중간 파일 |
| └─ `Outputs` | 에이전트가 검토를 위해 제출한 결과물 |
| **07-System** | 보관함을 관리할 때 반복해서 쓰는 규칙과 절차 |
| ├─ `Agents` | 에이전트의 역할, 작업 범위, 지침 |
| ├─ `SOP` | 반복 작업의 절차와 체크리스트 |
| └─ `Skills` | 재사용할 수 있는 스킬 파일과 사용법 |
| **08-Extras** | 노트에 쓰는 자료와 보조 파일 |
| ├─ `00-Attachments` | 붙여 넣은 이미지와 첨부 파일의 기본 저장 위치 |
| ├─ `01-Templates` | Obsidian의 템플릿 기능으로 삽입할 노트 양식 |
| ├─ `02-Fonts` | 글꼴 파일 |
| ├─ `03-Others` | 다른 분류에 속하지 않는 보조 파일 |
| ├─ `04-Clippings` | 웹에서 수집한 글과 발췌문, 원문 자료 |
| └─ `Excalidraw` | 그림과 스크립트를 위한 공간. 플러그인은 별도 설치 |
| **99-Archive** | 끝난 프로젝트와 더 이상 자주 쓰지 않는 자료 |

`00-Inbox`, `04-Project`, `05-Note`, `99-Archive`에는 미리 만든 하위 폴더가 없습니다. 필요할 때 직접 추가하세요.

<details>
<summary>폴더 65개 전체 구조 보기</summary>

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

## 포함된 항목

- **[빈 폴더 구조](#폴더-구조)** 안에 7가지 생활 영역과 작업마다 복사해서 쓸 수 있는 폴더가 마련되어 있습니다.
- **Minimal 테마와 커뮤니티 플러그인 6개**가 들어 있습니다. Calendar, Tasks, Dataview, Outliner, Linter, Minimal Theme Settings 중 필요한 것만 활성화하세요.
- [**영어 가이드**](Agentic%20Second%20Brain%20for%20Obsidian/Start%20Here.md)와 [**중국어 간체 가이드**](Agentic%20Second%20Brain%20for%20Obsidian/%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E.md)에서 노트 정리, 여러 에이전트와의 협업, 폴더 구조, 플러그인 설정 방법을 안내합니다.

평소에 사용하는 보관함은 비공개로 유지하세요. 사본을 공유하기 전에 노트, 첨부 파일, 설정을 확인하세요.

[MIT 라이선스](LICENSE) · [플러그인 및 테마 출처](THIRD-PARTY-NOTICES.md) · [플러그인 안전 정보](https://obsidian.md/help/plugin-security)
