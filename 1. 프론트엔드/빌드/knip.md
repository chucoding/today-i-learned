# knip

쓰지 않는 파일, export, 의존성 탐지 도구

## 목차

- [정의](#정의)
- [찾는 것](#찾는-것)
- [설정](#설정)
- [CI에서 강제](#ci에서-강제)
- [참고자료](#참고자료)

## 정의

- 진입점(entry) 파일에서 import를 따라가 연결된 파일 그래프를 만들고, 그래프에 닿지 않는 것을 보고

> "It starts at your entry files, follows every import to the files they reach, and builds a graph of everything connected."
>
> 출처: [How Knip works | Knip](https://knip.dev/explanations/how-knip-works)

- TypeScript와 ESLint가 코드 위반을 검사하듯 쓰지 않는 의존성, export, 파일을 검사
  - [Why use Knip?](https://knip.dev/explanations/why-use-knip): 린터를 대신하지 않고 ESLint나 Biome 옆에 함께 쓰는 도구.

> 💡 진입점이란?
> 그래프 탐색을 시작하는 파일. [기본으로](https://knip.dev/explanations/entry-files) `index`, `main`, `cli` 이름의 파일(`src/` 아래 포함), `package.json`의 `main`, `bin`, `exports`가 가리키는 파일, `scripts`에서 실행하는 파일.

## 찾는 것

| 이슈 | 뜻 |
| --- | --- |
| Unused files | 어떤 진입점에서도 닿지 않는 파일 |
| Unused exports, Unused exported types | export했지만 아무 파일도 import하지 않는 값과 타입 |
| Unused dependencies, Unused devDependencies | `package.json`에 있지만 쓰지 않는 패키지 |
| Unlisted dependencies | 코드가 쓰지만 `package.json`에 없는 패키지. 다른 패키지에 딸려 설치된 것을 우연히 쓰는 유령 의존성 |
| Duplicate exports | 같은 값을 두 이름 이상으로 export |

- 이 밖에 Unresolved imports, Circular dependencies 등 [이슈 종류](https://knip.dev/reference/issue-types) 다수

## 설정

- [설정 파일](https://knip.dev/overview/configuration)은 `knip.json`. `knip.ts`, `package.json`의 `knip` 속성도 가능
- import로 닿지 않지만 실제로 쓰는 파일(HTML `<script src>`로 읽는 스크립트 등)은 쓰지 않는 파일로 잘못 보고됨
  - [Resolve reported issues](https://knip.dev/guides/handling-issues): 보통 그 파일을 `entry`에 추가하는 것이 권장 해결책.
- `package.json`의 `scripts`도 [파싱해](https://knip.dev/explanations/entry-files) 진입점과 의존성을 찾으므로 스크립트에서만 쓰는 패키지도 대개 사용 중으로 판정
- `ignore*` 옵션은 마지막 수단. [숨긴 것이지 해결한 것이 아님](https://knip.dev/guides/handling-issues)
  - [옵션별 범위](https://knip.dev/reference/configuration)
    - `ignoreFiles`: 맞는 파일의 Unused files 이슈만 숨김
    - `ignore`: 맞는 파일의 모든 이슈를 숨김. 공식 문서가 피하라고 함
    - `ignoreDependencies`: 보고에서 뺄 패키지 이름 목록

## CI에서 강제

- 이슈가 하나라도 있으면 종료 코드 `1`이라 CI 필수 검사로 바로 사용 가능
  - [Using Knip in CI](https://knip.dev/guides/using-knip-in-ci): 시간이 지나며 다시 생기는 문제를 막는 데 CI 실행이 더 가치 있음.
- 수동 실행 도구로만 두면 지적이 쌓여 늘 실패 상태가 되고, 새로 생긴 문제가 기존 지적에 묻힘
- 도입 순서
  1. 기존 지적 정리(코드 삭제, `entry` 보강)
  2. PR CI에서 실패 조건으로 실행. 기존 lint 명령 뒤에 `&& knip`을 이어 붙여 같은 검사 안에서 돌려도 됨

## 참고자료

| TITLE | URL |
| --- | --- |
| 진입점에서 import를 따라가는 동작 방식 | [https://knip.dev/explanations/how-knip-works](https://knip.dev/explanations/how-knip-works) |
| 린터와 함께 쓰는 이유 | [https://knip.dev/explanations/why-use-knip](https://knip.dev/explanations/why-use-knip) |
| 이슈 종류 목록 | [https://knip.dev/reference/issue-types](https://knip.dev/reference/issue-types) |
| 설정 파일 위치 | [https://knip.dev/overview/configuration](https://knip.dev/overview/configuration) |
| ignore, ignoreFiles, ignoreDependencies 옵션 | [https://knip.dev/reference/configuration](https://knip.dev/reference/configuration) |
| 기본 진입점과 scripts 파싱 | [https://knip.dev/explanations/entry-files](https://knip.dev/explanations/entry-files) |
| HTML이 읽는 파일 처리와 ignore 사용 기준 | [https://knip.dev/guides/handling-issues](https://knip.dev/guides/handling-issues) |
| 종료 코드와 CI 실행 | [https://knip.dev/guides/using-knip-in-ci](https://knip.dev/guides/using-knip-in-ci) |
