# gstack

Y Combinator의 CEO인 Garry Tan의 오픈소스 시스템으로, Claude Code를 역할별 전문가로 구성된 가상 엔지니어링 팀으로 전환

> [gstack github](https://github.com/garrytan/gstack)

## 목차

- [개요](#개요)
- [`/office-hours`](#office-hours)
  - [역할](#역할)
  - [동작 방식](#동작-방식)
  - [예시 출력](#예시-출력)
- [설치](#설치)
- [프로젝트 적용](#프로젝트-적용)
  - [도입 전 확인](#도입-전-확인)
- [제거](#제거)
  - [실제 제거 기록](#실제-제거-기록)
- [참고자료](#참고자료)

## 개요

- 각 스킬이 곧 전문가(CEO, 엔지니어, 디자이너 등)인 Claude Code 스킬 모음. 기본 설치는 핵심 스킬 10개와 업데이터
- 흐름: 생각 → 계획 → 구축 → 검토 → 배포 → 회고
- 예: `/office-hours`(제품 전략) → `/plan-eng-review`(아키텍처) → `/review`(버그) → `/gstack-ship`(PR)

## `/office-hours`

오피스 아워(파트너)

### 역할

코드를 작성하기 전에 목표와 제품 단계에 맞는 질문으로 제품을 재구성하여 프로젝트를 시작(사용자의 프레임에 반박하고, 전제에 이의를 제기하며, 구현 대안을 생성함.)

### 동작 방식

- 질문은 한 번에 하나씩, 답을 받은 뒤 다음 단계로 진행
- 대안을 사용자가 고르기 전에는 문서를 쓰지 않음
- [코드는 작성하지 않고](https://github.com/garrytan/gstack/blob/main/office-hours/SKILL.md) 설계 문서나 결정 메모만 남김

```mermaid
flowchart TD
    A[프로젝트 맥락 파악] --> B{목표가 무엇인가?}
    B -->|창업, 사내 벤처| C{실제 사용자나<br/>결제가 있는가?}
    B -->|해커톤, 오픈소스, 학습, 취미| D[아이디어를 키우는 질문]
    C -->|있음| E[수요를 검증하는 질문]
    C -->|없음| F[핵심 질문 2개와<br/>방향 탐색]
    D --> G[전제 확인]
    E --> G
    F --> G
    G -->|반박| G
    G -->|동의| H[대안 2~3개와 추천안 제시]
    H --> I{사용자가 선택}
    I -->|구현 방식| J[설계 문서]
    I -->|다음 행동| K[1쪽 결정 메모]
```

### 예시 출력

```
당신은 "일일 브리핑 앱"이라고 말했습니다. 하지만 실제로 설명한 것은
개인 비서 AI였습니다. 당신이 설명하고 있다는 것을 깨닫지 못한 5가지 기능은 다음과 같습니다...

[4가지 전제에 이의를 제기합니다 — 당신은 동의하거나, 반대하거나, 조정할 수 있습니다]
[노력 추정치와 함께 3가지 구현 접근 방식을 생성합니다]

권장 사항: 내일 가장 좁은 부분을 배포하고 실제 사용으로부터 배우세요.
전체 비전은 3개월 프로젝트입니다 — 실제로 작동하는 일일 브리핑으로 시작하세요.
```

## 설치

**요구사항** Claude Code, Git, [Bun](https://bun.sh/) v1.4.2+ (Windows는 Node.js 추가)

```bash
git clone --branch stable --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack \
  && cd ~/.claude/skills/gstack && GSTACK_UPDATE_CHANNEL=stable ./setup
```

## 프로젝트 적용

스킬은 슬래시 명령으로 부르지 않아도 Claude가 요청 내용을 보고 알아서 호출함. 각 `SKILL.md`의 `description`이 1차 판단 기준이고, 프로젝트 지침의 라우팅 섹션이 그 판단을 보정

프로젝트 레포의 `AGENTS.md`에 추가

```
## Skill routing

요청이 아래에 해당하면 Skill 도구로 호출한다. 애매하면 호출한다.

- 여러 화면 영향, API 계약 변경, 권한·캐시·동시성 중 둘 이상 해당하는 설계 → /plan-eng-review

위 항목 외의 gstack 스킬은 사용자가 명시적으로 요청할 때만 실행한다.
```

개인 전역 지침이 아니라 프로젝트 지침에 두어야 팀원과 기준이 공유됨

### 도입 전 확인

- 설치 시 `~/.claude/settings.json`에 훅 두 개 등록
  - 디스크나 홈 폴더를 통째로 지우는 명령을 막는 훅
  - 중단된 세션 기록을 정리하는 훅
- 로그인 필요한 화면을 gstack 브라우저로 다룰 때는 `/setup-browser-cookies`로 쿠키 주입 선행. `/browse`와 함께 기본 설치에 없어 `~/.claude/skills/gstack/setup --add-include browse,setup-browser-cookies`로 추가

## 제거

```bash
~/.claude/skills/gstack/bin/gstack-uninstall   # --keep-state 설정 보존, --force 확인 생략
```

스킬, 심볼릭 링크, 전역 상태(`~/.gstack/`), browse 데몬까지 처리하지만 아래는 직접 확인 필요

- `~/.claude/CLAUDE.md`, 프로젝트 `AGENTS.md` — `## gstack`, `## Skill routing` 섹션
- `~/.claude/settings.json` — 수동 제거 시 `skills/gstack` 경로를 가리키는 훅 항목이 남음
- `~/Library/Caches/ms-playwright/` — 다른 도구와 공유하므로 남겨둠

한 번에 처리하려면 Claude Code에 아래 프롬프트 사용

> gstack을 제거해줘. `~/.claude/skills/gstack/bin/gstack-uninstall` 실행 후, `~/.claude/CLAUDE.md`와 프로젝트 AGENTS.md에서 gstack 관련 섹션을 지우고, `~/.claude/settings.json`에 `skills/gstack` 경로를 가리키는 훅이 남아 있으면 함께 제거해줘.

### 실제 제거 기록

- `~/.agents/skills/`, `~/.claude/skills/`: gstack 스킬 45개 제거, feature-sliced-design 등 나머지 유지
- `~/.claude/CLAUDE.md`: `# gstack` 섹션 전체 제거

## 참고자료

| TITLE | URL |
| --- | --- |
| 기본 설치 구성과 등록되는 훅 | [https://github.com/garrytan/gstack/blob/main/docs/install.md](https://github.com/garrytan/gstack/blob/main/docs/install.md) |
| `/office-hours` 단계와 분기, 코드 작성 금지 규칙 | [https://github.com/garrytan/gstack/blob/main/office-hours/SKILL.md](https://github.com/garrytan/gstack/blob/main/office-hours/SKILL.md) |
