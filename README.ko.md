<div align="center">

<a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="README.vi.md">Tiếng Việt</a> · <a href="README.th.md">ไทย</a>

<p><a href="https://mangaflow.cn"><img src="assets/brand.svg" width="226" alt="MangaFlow"></a></p>

<h1>쓰던 에이전트에 한마디면 시리즈 제작을 시작할 수 있습니다.</h1>

<strong>Any Agent. One Prompt. An Entire Series.</strong>

<a href="https://mangaflow.cn/cli/install"><img alt="MangaFlow CLI" src="https://img.shields.io/badge/MangaFlow-CLI-1685e6"></a> <a href="https://agentskills.io/specification"><img alt="Agent Skills" src="https://img.shields.io/badge/Agent-Skills-087e82"></a> <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/commits/main/"><img alt="GitHub · main" src="https://img.shields.io/github/last-commit/mangaflow-duanju/mangaflow-cli-skills"></a>

<a href="#start">빠른 시작</a> · <a href="#architecture">작동 방식</a> · <a href="#studio">제작 도구</a> · <a href="#agents">에이전트 연결</a> · <a href="#examples">요청 예시</a> · <a href="#faq">자주 묻는 질문</a> · <a href="#community">기여하기</a>

</div>

MangaFlow는 숏폼 드라마와 모션 코믹스를 여러 편씩 만드는 AI 영상 제작 플랫폼입니다. 이 Skill을 연결하면 로컬 에이전트가 대본을 콘티로 옮기고, 무한 캔버스에서 테스트 영상을 만든 뒤 편집 가능한 가편집본을 전달합니다. 어떤 장면을 쓸지, 비용을 얼마나 쓸지는 제작자가 정합니다.

<p align="center">
  <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-demo.mp4"><img src="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-preview.gif" alt="대본을 콘티와 음성, 영상으로 만드는 과정" width="640"></a><br>
  <a href="https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/series-demo.mp4"><strong>↓ 데모 영상 다운로드</strong></a> · 29초 · 중국어 · MP4
</p>

<a name="start"></a>

## 빠른 시작

### 1. CLI와 Skill 설치

Node.js 20.18.1 이상과 npm을 준비하세요. Codex 사용자는 빈 폴더에서 공식 설치 파일을 내려받아 내용을 확인한 뒤 실행하세요. CLI는 전역에 설치되며 대상 폴더의 같은 이름을 가진 Skill은 교체됩니다. 다른 에이전트나 이 저장소의 버전을 쓰려면 연결 안내를 먼저 확인하세요. [공식 설치 안내](https://mangaflow.cn/cli/install) · [호환성 표](docs/agents.md)

**macOS / Linux / PowerShell 7+** · Windows PowerShell 5.1 → `curl.exe`

```sh
curl -fsSL https://tos.taojinseek.com/mangaflow-cli/releases/install.cjs -o install.cjs
```

```sh
node install.cjs --channel production
mangaflow --version
mangaflow auth status
```

에이전트를 다시 시작하세요. 로그인이 필요하면 `mangaflow login web`을 실행해 브라우저에서 승인하고 같은 작업 공간에서 `mangaflow capabilities`로 기능을 확인하세요. 채팅에 토큰을 붙여 넣지 마세요.

### 2. 회차별 대본 폴더나 로컬에서 풀 수 있는 ZIP을 건네고 이렇게 요청하세요

```text
MangaFlow Skill의 워크플로 모드로 이 대본을 숏폼 드라마 시리즈로 만들어 줘.
인물과 의상, 그림체를 일관되게 유지하고 현재 견적을 비교해 작품에 맞는 경제적인 모델을 골라 줘.
캐릭터와 배경 디자인부터 콘티, 영상, 대사 녹음, 음악, 효과음, 자동 편집까지 진행해 줘.
작업 범위와 총 예상 포인트, 아직 견적이 없는 항목을 알려 주고 유료 작업은 내 승인을 기다려 줘.
회차별 MP4와 가능하면 젠잉(剪映) 편집 프로젝트도 전달해 줘.
```

> 한 번에 요청해도 단계별로 요금이 발생할 수 있습니다. 클라우드는 상용 서비스입니다. 시작 시 승인 금액이 0포인트여도 실제 작업이 배정될 때 드는 비용을 확인하세요.

<a name="architecture"></a>

## 시리즈의 제작 기록을 관리하는 방법

여러 생성 API를 직접 연결하면 모델 비교와 프롬프트 조정, 실패한 작업 복구에 시간이 듭니다. MangaFlow는 모델 선택지와 공용 에셋, 작업 내역을 프로젝트에 저장합니다. 재시도 비용까지 포함해 최종 채택한 컷당 비용을 비교할 수 있습니다.

![단일 대화 기록과 클라우드 작업 저장 방식 비교](assets/architecture.svg)

한 대화에서 모든 컷을 관리하면 회차가 늘 때마다 대본과 수정 내역이 쌓입니다. **Workflow as a Tool** 방식에서는 외부 에이전트가 승인된 범위를 전달합니다. 내부 에이전트와 작업 스케줄러가 단계별로 처리하며 외부에서는 ID를 보관하고 예외와 저장 결과를 확인합니다.

도구를 호출할 수 있는 경량 모델도 같은 절차를 따를 수 있습니다. 100편, 500편, 1,000편은 설계 목표입니다. 해당 규모의 부하 시험을 통과했다는 의미는 아닙니다.

<a name="studio"></a>

## 제작 도구

### 워크플로 · 대본에서 영상까지

등장인물과 장소, 소품을 추출하고 확정한 설정화와 목소리를 함께 씁니다. 구도를 확인한 뒤 지원 환경에서 등록된 여러 회차의 콘티와 영상 컷을 일괄 생성합니다. 자동 편집은 별도로 진행합니다.

![콘티와 참조 에셋](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/storyboards.webp)

[Workflow ↗](docs/workflow-batch.md) · [전체 화면 보기](docs/gallery.md)

### 무한 캔버스 · 장면 연출

이미지 생성으로 의상과 조명을 비교하고 선택한 이미지를 영상 노드에 연결하세요. 카메라 위치와 배우의 동선을 바꿔 가며 여러 테이크를 비교합니다. 오른쪽 에이전트 패널 옆에서 노드 관계와 저장된 결과를 확인할 수 있습니다.

![이미지 노드와 오른쪽 에이전트 패널](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/canvas.png)

[Canvas ↗](skills/mangaflow-cli/commands/canvas-pipeline.md) · [전체 화면 보기](docs/gallery.md)

### 편집 · 가편집부터 납품까지

선택한 컷을 이어 붙이고 지원되는 자막, 음악과 효과음을 추가합니다. 타임라인에서 음색을 바꾸거나 잘못 읽은 단어만 다시 녹음하세요. 한 컷만 교체하고 AI 검수를 거쳐 MP4 또는 지원되는 젠잉 프로젝트로 내보낼 수 있습니다. 영상에 박힌 자막은 별도 캔버스 도구로 지웁니다.

![완성본 미리보기와 멀티트랙 타임라인](https://github.com/mangaflow-duanju/mangaflow-cli-skills/releases/download/media-v1/timeline.png)

[Editing ↗](skills/mangaflow-cli/commands/film-center.md) · [전체 화면 보기](docs/gallery.md)

### 모델 선택과 연출

MiniMax H3 등을 쓸 수 있다면 동일한 설정화로 조용한 대화와 액션 장면을 하나씩 시험하세요. 인물의 일관성과 호흡, 카메라 움직임, 비용을 비교한 뒤 부족한 컷만 다시 만드세요. 실제 모델과 가격은 프로젝트 목록과 현재 견적을 확인하세요.

<a name="agents"></a>

## 에이전트 연결

로컬 명령 실행, 프로젝트 파일 읽기, 네트워크 연결이 필요합니다. Codex와 Claude Code의 설치 경로는 다르며 WorkBuddy에는 전용 커넥터가 있습니다. 호스트별 검증 범위는 호환성 표에서 확인하세요.

[호환성 표](docs/agents.md) · [공식 설치 안내](https://mangaflow.cn/cli/install) · [명령어 안내](skills/mangaflow-cli/SKILL.md)

<a name="examples"></a>

## 비 오는 밤의 승강장

> 인물｜노란 우비를 입은 배달원을 승강장 조명 아래에서 두 가지 모습으로 그려 줘. 먼저 견적을 알려 줘.

> 영상｜선택한 얼굴로 젖은 봉투를 여는 모습을 찍어 줘. 천천히 다가가다 고개를 들면 멈춰 줘. 한 컷 견적부터 보여 줘.

> 편집｜선택한 세 컷을 연결하고 다음 컷까지 기적 소리가 이어지게 해 줘. 자막도 포함해서 먼저 견적을 줘.

> 부분 수정｜2화 마지막 대사의 지명만 다시 읽어 줘. 화면은 그대로 두고 적용하기 전에 들려줘.

<a name="faq"></a>

## 자주 묻는 질문

**한 편만 만들어도 되나요?**

새로 한 편만 만들 때는 캔버스가 기본입니다. 모드를 지정하거나 기존 작업을 이어 가는 경우에는 그 요청을 우선합니다.

**연결이 끊기면 어떻게 하나요?**

기존 작업 ID로 저장 결과와 결제 내역부터 확인하세요. 대기 시간이 지나도 클라우드 작업은 계속될 수 있습니다.

**어디까지 공개되나요?**

이 저장소는 Skill과 예제를 제공합니다. CLI는 별도 배포하며 클라우드 생성에는 계정이 필요하고 포인트가 들 수 있습니다. 별도 오픈 소스 라이선스는 포함되어 있지 않습니다.

<a name="community"></a>

## 기여하기

문제 제보 시 에이전트, OS, CLI 버전, 기대한 결과와 민감 정보를 지운 로그를 첨부해 주세요. 재현 예시가 있는 문서 수정도 환영합니다. 토큰과 비공개 대본, 검수 링크는 제외하세요.

[문제 제보](https://github.com/mangaflow-duanju/mangaflow-cli-skills/issues) · [릴리스 노트](docs/release.md) · [MangaFlow](https://mangaflow.cn)
