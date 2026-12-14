# Claude 프롬프트 엔지니어링

## 목차

- [메모리 관리](#메모리-관리)
  - [`CLAUDE.md`](#claudemd)
  - [로드 방식](#로드-방식)
  - [비용](#비용)
  - [초기 셋팅 (`/init` 실행)](#초기-셋팅-init-실행)
- [질문 방법](#질문-방법)
- [명령어](#명령어)
- [자동 압축](#자동-압축)
  - [발동 시점](#발동-시점)
  - [켜고 끄기](#켜고-끄기)
- [Stop 훅](#stop-훅)
- [참고자료](#참고자료)

## 메모리 관리

### `CLAUDE.md`

Claude가 세션 시작 시 자동으로 읽는 마크다운 파일

#### 포함할 가치가 있는 것

- 명령어(빌드, 테스트, 린트, 로컬 실행 방법)
- 규칙(명명, 오류 처리, 파일 레이아웃, "X를 사용하고 Y는 사용하지 않습니다" 결정.)
- 3문장으로 된 아키텍처(주요 부분이 무엇이고 어떻게 통신하는지.)
- 하드 제약(예: "테스트에서 프로덕션 데이터베이스에 절대 쓰지 마세요", "모든 API 경로에 인증 미들웨어가 필요합니다", "generated/를 편집하지 마세요".)
- 알려진 함정(모든 새 엔지니어가 걸려드는 문제.)

#### 포함할 가치가 없는 것

- 전체 API 문서 (Claude는 코드를 직접 읽을 수 있습니다).
- 변경 로그 또는 히스토리.
- 파일 트리에서 이미 명백한 모든 것.
- 팀이 실제로 따르지 않는 열망적인 규칙.

#### 업데이트 빈도

- 이를 사양이 아닌 살아있는 온보딩 문서로 취급할 것
- Claude가 두 번 뭔가 잘못할 때
- 규칙이 변경될 때(예: 새 프레임워크, 테스트 러너, 또는 린트 규칙 세트.)
- 분기별 검토(오래된 지침은 없는 것보다 나쁘므로 오래된 항목을 삭제)

### 로드 방식

- 시스템 프롬프트 -&gt; `CLAUDE.md`(사용자 메시지로 Claude에 전달)
- 요약이나 자르기가 없으며, 각 턴마다 디스크에서 다시 읽지 않음.
- 세션 중에 파일을 편집하면 `/compact`를 실행하거나 `/memory`를 통해 열 때 변경 사항이 적용되며, 그렇지 않으면 다음 세션에 적용됨
  - 자동 압축 뒤에도 프로젝트 루트 `CLAUDE.md`를 디스크에서 다시 읽어 주입. 대화에서만 준 지시는 압축 때 사라질 수 있음.

### 비용

- 세션의 첫 요청은 파일의 전체 입력 토큰 가격을 지불
- 약 5분 이내의 후속 요청은 캐시에 도달하여 훨씬 낮은 캐시 읽기 요금으로 청구됨.
- `CLAUDE.md`의 모든 변경은 캐시를 무효화하고 다음 요청은 전체 가격을 지불
- 각 라인은 비용을 들일 가치가 있어야 함.(대략 200줄 미만 추천)

### 초기 셋팅 (`/init` 실행)

- Claude는 코드베이스를 탐색하고 CLAUDE.md를 작성함. 
- 빌드 명령어, 테스트 명령어, 구조 개요, 감지된 규칙을 포함

## 질문 방법

Claude가 실제 코드베이스를 읽고 편집할 때 가장 중요한 습관

1. 오류를 그대로 제공하기(요약하지 말고 전체 스택 트레이스 제공)
2. Plan Mode로 큰 작업의 범위 정하기(2개 이상의 파일을 건드리는 모든 작업)
  - ex. "공개 API에 속도 제한을 추가하는 방법을 계획하세요. 아직 아무것도 변경하지 마세요."
  - 계획을 검토하고, 대화에서 조정한 후, 모드를 전환하고 "1단계를 수행하세요"라고 말하세요. 이는 오해가 12개 파일 diff로 변하기 전에 포착합니다.
3. 대화당 한 작업(긴 세션은 잡음을 축적)

## 명령어

- 시작 CLAUDE.md 생성 `/init`
- Claude가 사용 중인 메모리 확인 `/memory`
- 프로젝트 메모리는 유지하면서 새로 시작 `/clear`
- 프롬프트에서 특정 파일 참조 `@path/to/file`
- 남길 내용을 지시하며 대화 요약 `/compact <지시>`
- 자동 압축 창 크기 확인과 변경 `/autocompact [auto|<크기>]`

## 자동 압축

> 💡 자동 압축(autocompact)이란?
>
> 컨텍스트가 압축 창에 가까워지면 Claude Code가 대화 기록을 구조화된 요약으로 바꾸는 기능. 압축 창(auto-compact window)은 압축 시점을 정하는 기준 크기. 긴 대화가 세션을 끝내지 않게 하는 장치.

### 발동 시점

| 모델 | 기본(`auto`) 발동 시점 |
| --- | --- |
| 1M 기본 창 모델(Fable, Sonnet 5 이후, Haiku 5.5, Opus 4.7 이후) | 400K 창 기준, 실제로는 약 367K 토큰 |
| 확장 컨텍스트 없는 Sonnet 4.6, Opus 4.6 | 200K 경계 |
| 그 밖의 모델 | 모델 컨텍스트 한도 |

- 1M 모델이라도 1M까지 다 쓰고 압축하지 않음.
  - `/autocompact 1M`으로 바꾸면 [약 967K에서 압축](https://code.claude.com/docs/en/model-config)
  - [기본값을 400K로 둔 이유는 비용](https://code.claude.com/docs/en/model-config). 일찍 압축할수록 이후 요청이 작아짐.

> "On `auto` at 400K, compaction runs at about 367K tokens."
>
> 출처: [Model configuration](https://code.claude.com/docs/en/model-config)

### 켜고 끄기

| 방법 | 자동 압축 | 수동 `/compact` |
| --- | --- | --- |
| 설정 키 `autoCompactEnabled: false` (`/config`의 Auto-compact) | 꺼짐 | 동작 |
| 환경변수 `DISABLE_AUTO_COMPACT=1` (세션 단위. 설정 키와 둘 중 하나라도 끄면 꺼짐) | 꺼짐 | 동작 |
| 환경변수 `DISABLE_COMPACT=1` | 꺼짐 | 꺼짐(`/rewind` 요약 포함) |

- 압축 없이 컨텍스트 한도에 닿으면 `Prompt is too long` 오류

## Stop 훅

Claude가 한 턴의 응답을 마칠 때, 에이전틱 루프의 모든 도구 호출이 끝난 뒤에 발동하는 훅

- 턴이 실제로 종료되기 직전 지점에 발동
- ~/.claude/settings.json에서 셋팅 가능
- 핵심은 모델이 아니라 하네스가 실행
- 지침과 스킬은 AI가 읽고 따를지 판단하지만, 훅은 무조건 실행됨.
- 커밋 초안 제시 같은거에 활용 가능

## 참고자료

| TITLE | URL |
| --- | --- |
| 자동 압축의 정의 | [https://code.claude.com/docs/en/context-window](https://code.claude.com/docs/en/context-window) |
| 모델별 발동 시점 | [https://code.claude.com/docs/en/model-config](https://code.claude.com/docs/en/model-config) |
| 압축 끄기 환경변수 | [https://code.claude.com/docs/en/env-vars](https://code.claude.com/docs/en/env-vars) |
| `autoCompactEnabled` 설정 키 | [https://code.claude.com/docs/en/settings-reference](https://code.claude.com/docs/en/settings-reference) |
| `/autocompact` 명령 | [https://code.claude.com/docs/en/commands](https://code.claude.com/docs/en/commands) |
| 압축 뒤 `CLAUDE.md` 재주입 | [https://code.claude.com/docs/en/memory](https://code.claude.com/docs/en/memory) |
| 압축 없이 한도에 닿을 때의 오류 | [https://code.claude.com/docs/en/errors](https://code.claude.com/docs/en/errors) |
| `CLAUDE.md` 작성과 로드 방식 | [https://support.claude.com/ko/articles/14553240-claude%EC%97%90-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8-%EC%A0%9C%EA%B3%B5-claude-md-%EB%B0%8F-%EB%8D%94-%EB%82%98%EC%9D%80-%ED%94%84%EB%A1%AC%ED%94%84%ED%8A%B8?utm_source=chatgpt.com](https://support.claude.com/ko/articles/14553240-claude%EC%97%90-%EC%BB%A8%ED%85%8D%EC%8A%A4%ED%8A%B8-%EC%A0%9C%EA%B3%B5-claude-md-%EB%B0%8F-%EB%8D%94-%EB%82%98%EC%9D%80-%ED%94%84%EB%A1%AC%ED%94%84%ED%8A%B8?utm_source=chatgpt.com) |
