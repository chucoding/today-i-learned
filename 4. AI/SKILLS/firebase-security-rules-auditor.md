# firebase-security-rules-auditor

Firestore와 Cloud Storage의 보안 규칙을 점검하는 Firebase 공식 스킬

## 목차

- [왜 쓰는가](#왜-쓰는가)
- [언제 쓰는가](#언제-쓰는가)
- [동작 방식](#동작-방식)
- [설치](#설치)
- [참고자료](#참고자료)

> 💡 Firebase 보안 규칙이란?
> 클라이언트가 서버를 거치지 않고 DB(Firestore)와 파일 저장소(Cloud Storage)에 바로 접근하므로, 누가 어떤 데이터와 파일을 읽고 쓸 수 있는지 그 앞에서 정하는 규칙.

## 왜 쓰는가

- 보안 규칙이 서버의 권한 검사를 대신하므로, 규칙이 뚫리면 앱 코드가 안전해도 데이터가 노출됨
- 규칙이 복잡해 보인다고 안전하다고 보지 않고, [공격자 관점에서 우회할 방법을 찾음](https://github.com/firebase/agent-skills/blob/main/skills/firebase-security-rules-auditor/SKILL.md)

## 언제 쓰는가

- `firestore.rules`, `storage.rules`를 새로 만들거나 고쳤을 때
- 앱 코드의 취약점, Firebase 로그인 설정, 배포는 대상이 아님

## 동작 방식

```mermaid
flowchart TD
    A[보안 규칙 읽기] --> B[공격자 관점에서 우회 시도]
    B --> C[생성 규칙은 막는데<br/>수정 규칙으로 우회되는가?]
    B --> D[role 같은 권한 값을<br/>사용자가 직접 넣을 수 있는가?]
    B --> E[남의 문서를<br/>수정할 수 있는가?]
    B --> F[타입과 크기 제한이<br/>빠졌는가?]
    C --> G[규칙 전체를 1~5점으로 채점]
    D --> G
    E --> G
    F --> G
    G --> H[문제별 심각도와 수정 방법 보고]
```

점수는 문제마다가 아니라 규칙 전체에 하나만 매기고, 낮을수록 위험

| 점수 | 의미 |
| --- | --- |
| 1 | 데이터 유출, 권한 상승, 검증 전체 우회 |
| 2 | 사용자가 스스로 권한 부여, 통제 우회 |
| 3 | 개인정보 노출, 생성과 수정 규칙의 검증 불일치 |
| 4 | 자기 데이터만 망가지는 문제, 크기 제한 누락 |
| 5 | 안전 |

## 설치

```bash
npx skills add firebase/agent-skills --skill firebase-security-rules-auditor
```

## 참고자료

| TITLE | URL |
| --- | --- |
| 점검 항목과 채점 기준 | [https://github.com/firebase/agent-skills/blob/main/skills/firebase-security-rules-auditor/SKILL.md](https://github.com/firebase/agent-skills/blob/main/skills/firebase-security-rules-auditor/SKILL.md) |
| 설치 방법 | [https://github.com/firebase/agent-skills](https://github.com/firebase/agent-skills) |
