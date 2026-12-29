# ClaudeCode
코드베이스를 읽고, 파일을 편집하고, 명령을 실행하고, 개발 도구와 통합하는 에이전트 코딩 도구

> [ClaudeCode 공식문서](https://code.claude.com/docs/ko/overview)

## 목차

- [설치](#설치)
- [실행](#실행)
  - [Plan Mode](#plan-mode)
- [모델](#모델)
  - [opusplan](#opusplan)
- [응답 언어](#응답-언어)
  - [사용 이유](#사용-이유)
  - [주입되는 지시](#주입되는-지시)
  - [설정 방법](#설정-방법)
  - [CLAUDE.md와의 차이](#claudemd와의-차이)
- [참고자료](#참고자료)

## 설치
```shell
npm install -g @anthropic-ai/claude-code
```

## 실행
```shell
claude
```

### Plan Mode
후속 질문을 통해 현재 구현을 분석하고 포괄적인 계획을 생성
```
claude --permission-mode plan
```

#### 특징
- 기능이 많은 파일을 편집해야 할 때 사용
- 코드 탐색: 무엇이든 변경하기 전에 코드베이스를 철저히 조사하고 싶을 때
- 대화형 개발: Claude와 방향을 반복하고 싶을 때
- `Shift+Tab`으로 전환 가능

> 💡 질문이랑 같이 실행하는 방법
> ```
> claude --permission-mode plan -p "Analyze the > authentication system and suggest improvements"
> ```

#### 워크플로우
1. 요구사항 확인
- AskUserQuestion을 사용해 목표와 요구사항을 더 명확히 한 뒤 다음 단계로 넘어감.
2. 코드베이스 조사
- 요구사항이 정리되면 Claude는 읽기 전용 도구로 관련 파일과 구현 패턴을 조사.
- Plan 서브에이전트가 맥락 수집을 맡음(쓰기/수정 도구 없이 동작 - haiku)
3. 계획 초안 수립
- 조사 결과를 바탕으로 어떤 방식으로 구현할지, 어느 영역이 영향을 받는지, 어떤 순서로 진행하는 게 안전한지를 정리해 계획 초안을 구성
4. 후속 질문과 계획 보정
- 초안이 나온 뒤에 바로 실행으로 넘어가는게 아니라 사용자가 후속 질문을 통해 계획을 더 다듬을 수 있음 

## 모델
### opusplan
Plan mode => Opus / Execution mode => Sonnet 자동 전환

```claude-cli
/model opusplan
```
- 계정티어에 따라 default 모델 다름
- Max/Team Premium인 경우 기본 Opus 4.6
- Pro/Team Standard는 Sonnet 4.6
- Opus 사용 임계치에 걸리면 Sonnet으로 자동 폴백
- effort는 각각 설정한 값에 따라 
- VS Code 플러그인에서 미지원
> https://code.claude.com/docs/en/model-config

## 응답 언어

`settings.json`의 `language`로 Claude Code의 응답 언어를 고정하는 설정

### 사용 이유

- 설정이 없으면 고정된 응답 언어 없이 사용자 메시지를 보고 언어를 맞춤
- `language`는 고정 목록이 없고 값을 그대로 "항상 그 언어로 응답하라"는 지시로 전달함

> "Have Claude respond in a language other than English by default. There is no fixed list for responses: Claude Code passes the value verbatim to Claude as an instruction to always respond in that language, so any language name Claude can read works."
>
> 출처: [All settings](https://code.claude.com/docs/en/settings-reference.md#language)

### 주입되는 지시

- Claude Code 2.1.318 기준. 2026-11-05에 세션 컨텍스트와 실행 파일 문자열로 직접 확인한 내용
- 컨텍스트에 `# Language` 절로 들어감
- 설명, 주석, 사용자와의 소통(`communications with the user`)을 모두 그 언어로 쓰라는 지시
- 기술 용어와 코드 식별자는 원문 유지
- 해당 언어의 철자와 발음 구별 기호를 정확히 지키라는 문장이 뒤에 붙음
- 설정을 지우면 사용자의 언어에 맞추라는 지시로 바뀜

### 설정 방법

```json
{
  "language": "korean"
}
```

- 모든 설정 파일에 둘 수 있음. `~/.claude/settings.json`에 두면 모든 프로젝트에 적용
- 문자열 타입, 기본값 없음
- 값을 검증하지 않아 오타도 오류 없이 그대로 전달됨
- 같은 값이 음성 받아쓰기 언어와 자동 생성 세션 제목 언어에도 쓰임

### CLAUDE.md와의 차이

| 구분 | `language` 설정 | `CLAUDE.md` 규칙 |
| --- | --- | --- |
| 용도 | 응답 언어 전용 | 상시 지시 전반 |
| 들어가는 위치 | 하네스가 넣는 `# Language` 절 | CLAUDE.md 파일 내용 |

- 공식 문서는 상시 지시를 넣는 곳으로 CLAUDE.md를 안내함

> "To give Claude standing instructions, use `CLAUDE.md` files or the `--append-system-prompt` flag."
>
> 출처: [Settings files and precedence](https://code.claude.com/docs/en/settings)

## 참고자료

| TITLE | URL |
| --- | --- |
| `language` 설정 정의와 범위 | [https://code.claude.com/docs/en/settings-reference.md#language](https://code.claude.com/docs/en/settings-reference.md#language) |
| 상시 지시는 CLAUDE.md로 넣는다는 안내 | [https://code.claude.com/docs/en/settings](https://code.claude.com/docs/en/settings) |
