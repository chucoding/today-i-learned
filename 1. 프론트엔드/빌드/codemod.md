# codemod

호환을 깨는 변경의 이전 도구

## 목차

- [정의](#정의)
- [도구와 공식 codemod](#도구와-공식-codemod)
- [병행 이전과 일괄 변경](#병행-이전과-일괄-변경)
- [참고자료](#참고자료)

## 정의

- 코드 구조(AST)를 읽어 정해진 규칙대로 소스 코드를 자동으로 고치는 프로그램
  - [Next.js 문서](https://nextjs.org/docs/app/guides/upgrading/codemods): 파일을 하나씩 손으로 고치지 않고 많은 변경을 프로그램으로 적용하는 변환.
- 정규식 찾아 바꾸기와 차이: 텍스트가 아니라 구문을 보므로 주석, 문자열, import 별칭, 줄바꿈 차이를 구분
- 쓰는 이유
  - 같은 입력에 매번 같은 결과라 여러 팀이 각자 저장소에서 돌려도 결과가 같음
  - 수정 결과 대신 변환 규칙 하나를 리뷰하면 됨
  - AI 에이전트 대량 수정은 유연하지만 실행마다 결과가 달라질 수 있어 파일별 결과 검토가 필요

> 💡 AST란?
> 추상 구문 트리(Abstract Syntax Tree). 소스 코드를 함수 호출, import, JSX 같은 구문 단위의 트리로 바꾼 것.

## 도구와 공식 codemod


| 도구                                                     | 특징                                          |
| ------------------------------------------------------ | ------------------------------------------- |
| [jscodeshift](https://github.com/facebook/jscodeshift) | Meta가 만든 codemod 실행 도구. 변환 함수 하나를 여러 파일에 적용 |
| [ts-morph](https://ts-morph.com/)                      | TypeScript 컴파일러 API 래퍼. 타입 정보를 보며 고칠 때      |
| [ast-grep](https://ast-grep.github.io/)                | 코드 패턴으로 구조 검색, lint, 대량 치환. 여러 언어 지원        |


- jscodeshift는 `function(fileInfo, api, options)` 형태의 함수를 내보내는 변환 파일을 받음
  - `jscodeshift -t transform.js src --parser=tsx`, 미리보기는 `--dry`
- 라이브러리가 메이저 업그레이드 때 공식 codemod를 함께 냄


| 라이브러리    | 명령                                                                                        |
| -------- | ----------------------------------------------------------------------------------------- |
| React 19 | `npx codemod@latest react/19/migration-recipe`                                            |
| Next.js  | `npx @next/codemod <transform> <path>`, 업그레이드와 codemod 일괄 실행은 `npx @next/codemod upgrade` |
| MUI      | `npx @mui/codemod@latest <codemod> <paths...>` (jscodeshift 기반)                           |


## 병행 이전과 일괄 변경

- 병행 이전(expand-contract): 옛 API와 새 API를 함께 두고 사용처를 옮긴 뒤 옛 API를 지움

> 호환을 깨는 인터페이스 변경을 확장, 이전, 축소 세 단계로 나눠 안전하게 적용하는 패턴.
>
> "Parallel change, also known as expand and contract, is a pattern to implement backward-incompatible changes to an interface in a safe manner, by breaking the change into three distinct phases: expand, migrate, and contract."
>
> 출처: [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html)

- 라이브러리 API에 적용하는 순서
  1. 새 API를 옛 API 옆에 추가하고 옛 API에 `@deprecated` 표시. 마이너 릴리스로 배포
  2. lint 규칙으로 옛 API의 새 사용 차단
  3. codemod로 기존 사용처를 새 API로 변환
  4. 남은 사용처 수를 세어 추적
  5. 0이 되면 메이저 릴리스에서 옛 API 제거

> 💡 deprecated란?
> 아직 동작하지만 이후 메이저 릴리스에서 지울 수 있으니 새로 쓰지 말라고 표시한 API 상태.

- `@deprecated`는 에디터가 취소선으로 표시
  - [TypeScript JSDoc 문서](https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html#deprecated): 자동완성 목록과 진단에 드러나고 VS Code는 보통 취소선으로 보여 줌.
- 제거 전에 deprecated 상태의 마이너 릴리스를 한 번 이상 둠

> 공개 API 일부를 deprecated로 바꿀 때는 문서로 알리고 deprecated를 담은 마이너 릴리스를 내며, 메이저 릴리스에서 제거하기 전에 그런 마이너 릴리스가 적어도 하나 있어야 함.
>
> "Before you completely remove the functionality in a new major release there should be at least one minor release that contains the deprecation so that users can smoothly transition to the new API."
>
> 출처: [Semantic Versioning 2.0.0](https://semver.org/)

- 일괄 변경: 옛 API를 바로 지우고, 타입 오류로 드러난 사용처를 한 번에 고침
  - 옛 경로를 다시 내보내지 않아야 놓친 사용처가 타입 검사에서 드러남


| 기준        | 병행 이전             | 일괄 변경          |
| --------- | ----------------- | -------------- |
| 사용처 범위    | 여러 저장소, 여러 팀      | 한 저장소 안        |
| 옮길 시간     | 팀마다 각자 일정이 필요     | 한 PR에서 끝낼 수 있음 |
| 남은 사용처 찾기 | 사용처 집계와 lint      | 타입 검사          |
| 대가        | 두 API를 함께 유지하는 기간 | 변경 PR이 커짐      |

## 참고자료


| TITLE                       | URL                                                                                                                                                                      |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| codemod의 정의와 Next.js 공식 변환  | [https://nextjs.org/docs/app/guides/upgrading/codemods](https://nextjs.org/docs/app/guides/upgrading/codemods)                                                           |
| codemod 실행 도구 jscodeshift   | [https://github.com/facebook/jscodeshift](https://github.com/facebook/jscodeshift)                                                                                       |
| 타입 정보로 고치는 ts-morph         | [https://ts-morph.com/](https://ts-morph.com/)                                                                                                                           |
| 구조 검색과 치환 도구 ast-grep       | [https://ast-grep.github.io/](https://ast-grep.github.io/)                                                                                                               |
| React 19 공식 codemod         | [https://react.dev/blog/2024/04/25/react-19-upgrade-guide](https://react.dev/blog/2024/04/25/react-19-upgrade-guide)                                                     |
| MUI 공식 codemod              | [https://www.npmjs.com/package/@mui/codemod](https://www.npmjs.com/package/@mui/codemod)                                                                                 |
| 병행 이전(expand-contract) 세 단계 | [https://martinfowler.com/bliki/ParallelChange.html](https://martinfowler.com/bliki/ParallelChange.html)                                                                 |
| deprecated를 담은 마이너 릴리스      | [https://semver.org/](https://semver.org/)                                                                                                                               |
| 에디터의 deprecated 취소선 표시      | [https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html#deprecated](https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html#deprecated) |
