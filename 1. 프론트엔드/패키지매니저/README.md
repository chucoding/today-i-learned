# 패키지 매니저
프로젝트의 종속성을 관리하는 도구

## 목차

- [npm](#npm)
  - [장점](#장점)
  - [단점](#단점)
- [Yarn Classic(1.x)](#yarn-classic1x)
  - [장점](#장점-1)
  - [단점](#단점-1)
- [Yarn Berry](#yarn-berry)
  - [PnP 구조](#pnp-구조)
  - [장점](#장점-2)
  - [단점](#단점-2)
- [pnpm](#pnpm)
  - [저장 방식](#저장-방식)
  - [의존성 격리](#의존성-격리)
  - [장점](#장점-3)
  - [단점](#단점-3)
- [Bun](#bun)
  - [장점](#장점-4)
  - [단점](#단점-4)
- [📊 비교 요약](#-비교-요약)
- [유령 의존성](#유령-의존성)
  - [문제가 되는 이유](#문제가-되는-이유)
  - [매니저별 차단 방식](#매니저별-차단-방식)
- [참고자료](#참고자료)

## npm
2010년에 등장한 Node.js의 기본 패키지 매니저
```shell
npm install <package-name>
```

### 장점
- **광범위한 사용**: 가장 널리 사용되는 패키지 매니저로, 풍부한 자료와 커뮤니티 지원.
- **npm 레지스트리**: 방대한 패키지 레지스트리를 통해 다양한 라이브러리와 도구를 쉽게 설치 가능.

### 단점
- **속도**: 초기 설치 속도가 느릴 수 있음.
- **디스크 공간**: 중복된 패키지 설치로 인해 디스크 공간을 많이 차지할 수 있음

> v7 이후 arborist 도입하며 워크스페이스 등 내부 구조가 크게 바뀌며 성능, 안정성이 좋아졌지만 여전히 pnpm이 빠름

## Yarn Classic(1.x)
Facebook이 2016년에 개발하여 공개한 패키지 매니저로 NPM의 속도를 해결하기 위해 만들어짐 (병렬처리 및 로컬캐시 최초 고안)

```shell
yarn add <package-name>
```
### 장점
- **빠른 속도**: 병렬 설치와 캐싱을 통해 빠른 설치 속도 제공.
- **워크스페이스**: 모노레포 지원을 통해 여러 패키지를 하나의 리포지토리에서 관리 가능.

### 단점
- **추가 설치 필요**: Node.js와 함께 기본적으로 설치되지 않으며, 별도로 설치해야 함.
- **커뮤니티**: npm에 비해 상대적으로 작은 커뮤니티.
- 지금은 메인터넌스 모드로 새 기능은 대부분 Berry(2.x+)에 집중

## Yarn Berry

### PnP 구조
- `node_modules`를 만들지 않고 로더 파일 `.pnp.cjs` 하나를 생성. 패키지 이름과 위치를 이 파일이 알려 줌
  - [Yarn PnP](https://yarnpkg.com/features/pnp): 일반적인 `node_modules` 폴더 대신 Node.js 로더 파일 하나를 생성.
- 패키지는 zip 파일로 캐시에 저장
  - 기본은 전역 캐시(`enableGlobalCache: true`). `false`로 두면 프로젝트 안 `.yarn/cache`에 저장
- Zero-Install: 프로젝트 안 캐시와 `.pnp.cjs`를 커밋해 클론 직후 설치 없이 실행
  - [Yarn Caching](https://yarnpkg.com/features/caching): 네이티브 의존성을 추가하거나 뺄 때는 여전히 `yarn install` 필요.
- 맞지 않을 때 보완
  - 에디터: TypeScript가 zip 안 패키지를 읽도록 SDK 설정. `yarn dlx @yarnpkg/sdks vscode`
  - 의존성 선언을 빠뜨린 라이브러리: `.yarnrc.yml`의 `packageExtensions`로 선언 보충
  - 그래도 안 되면 `nodeLinker: node-modules`로 일반 `node_modules` 구조 사용

### 장점
PnP(Plug'n'Play) 모드 사용시 `node_modules` 대신 zip 캐시와 `.pnp.cjs`로 패키지를 찾기에 패키지 설치 시간을 줄일 수 있음.

### 단점
- 일부 도구(경로를 직접 더미 탐색하는 툴)와 호환성이 떨어질 수 있어 설정 필요.
  - pnpm은 node_modules를 유지하면서도 CAS + 링크로 속도/용량을 잡고 호환성도 보장
- yarn에서 설정 미스(예: PnP, zero-install, nodeLinker 등)로 이슈가 나는 경우가 발생할 수 있어 npm이 더 수월할 수도 있음
- 작업한 뒤 커밋하면 `.git/objects` 내에 변경된 파일이 zlib으로 압축되어 영구히 기록으로 남음
  - 커밋이 많은 경우 git 체크아웃, 브랜칭 속도에 영향

## pnpm

### 저장 방식
하드링크/심링크 방식으로 저장
- 패키지 설치시 콘텐츠 주소 저장소(CAS: Content-Addressable Store)에 저장
  - 레지스트리/프로젝트가 달라도 스토어에 딱 한번만 저장
  - ex. `~/.local/share/pnpm/store/v3/<sha512>/`
- 전역 스토어 → 가상스토어(`node_modules/.pnpm/…`): 하드링크(가능 시, 아니면 자동 폴백: reflink/copy)
  - 복사 없이 실제 디스크 블록을 공유
  - 가상스토어를 사용하기 때문에 격리된 구조를 유지함
  - `package-import-method=auto|hardlink|reflink|copy` 로 고정 가능
- 프로젝트 node_modules/<name> → .pnpm: 심링크/정션
로 연결하여 복사 없이 설치(속도↑, 용량↓).

### 의존성 격리
pnpm의 의존성 격리는 **각 패키지가 자기에게 필요한 의존성만 따로 보이게 한다**는 방식이다.

| 방식 | 매니저 | 동작 |
|------|--------|------|
| **Hoisting(승격)** | npm / Yarn (classic) | `npm install` / `yarn` 시 대부분의 의존성이 프로젝트 루트 `node_modules`로 올라감. 예: react가 필요하면 한 번만 루트에 설치되고, 앱·keycloakify·@rabyss/ds 모두 같은 `node_modules/react`를 참조. 구조가 단순하고 “React는 하나”가 자연스럽게 보장됨. |
| **격리 + 심링크** | pnpm | 의존성은 `.pnpm` 저장소에 패키지별·버전별로 쌓임. 각 패키지마다 자기 전용 `node_modules`가 있고, 그 안에는 실제로 쓰는 패키지만 심링크로 연결됨. 루트 `node_modules`에 보이는 것도 대부분 심링크이며, “누가 어떤 react를 쓰는지”가 경로로 구분됨. |

**의존성 격리** = 각 패키지가 자기 디렉터리 안에서만 의존성을 해석하고, 필요한 것만 심링크로 가져온다는 뜻이다.

예시 구조:

```
node_modules/
  react          → .pnpm/react@18.3.1/node_modules/react
  @rabyss/ds     → .pnpm/@rabyss+ds@1.0.1/.../node_modules/@rabyss/ds
  keycloakify    → .pnpm/keycloakify@11.9.6/.../node_modules/keycloakify
.pnpm/
  react@18.3.1/node_modules/react/                    ← 실제 파일
  @rabyss+ds@1.0.1_react@18.3.1/.../node_modules/
    react        → ../../react@18.3.1/node_modules/react  (심링크)
```

### 장점

- **디스크 절약**: 하드링크/심링크 방식으로 중복된 패키지 설치를 방지하여 Yarn, npm 대비 디스크 공간 압도적으로 절약
- **빠른 속도**: 병렬 설치와 효율적인 캐싱을 통해 빠른 설치 속도 제공.
- **모노레포 지원**: Yarn Berry에 비해 워크스페이스 기능이 간단하여 여러 대규모 팀에서 pnpm 도입 사례가 증가

### 단점
- **추가 설치 필요**: Node.js와 함께 기본적으로 설치되지 않으며, 별도로 설치해야 함.

## Bun
### 장점
- **통합된 도구**: 번들러, 패키지 매니저, 테스트 러너가 통합되어 있어 별도의 설정 없이 사용 가능.
- **빠른 속도**: Zig 언어로 작성되어 매우 빠른 설치 및 실행 속도 제공.
- **최신 기능 지원**: 최신 JavaScript 및 TypeScript 기능을 지원.

### 단점
- **호환성 문제**: 일부 기존 도구나 라이브러리와의 호환성 문제가 있을 수 있음.

## 📊 비교 요약
| 항목        | npm         | Yarn (Classic 1.x) | Yarn Berry (2.x~) | pnpm             |
| --------- | ----------- | ------------------ | ----------------- | ---------------- |
| 속도        | 중간(최근 개선)   | 중간                 | **빠름(특히 PnP)**    | **빠름(전반적으로 우수)** |
| 디스크 효율    | 낮음~중간       | 낮음                 | 중간(ZipFS)         | **최고(CAS+링크)**   |
| 워크스페이스 지원 | **지원(v7+)** | 지원                 | 지원                | 지원               |
| 설정 난이도    | 낮음          | 낮음                 | **높음(PnP/플러그인)**  | 낮음               |
| 모노레포 친화성  | 보통          | 보통                 | 좋음                | **매우 좋음**        |

## 유령 의존성

> 💡 유령 의존성(phantom dependency)이란?
> `package.json`에 선언하지 않았는데 import되는 패키지. npm과 Yarn Classic이 의존성의 의존성까지 `node_modules` 최상위로 끌어올려(hoisting) 생김.

### 문제가 되는 이유
- 내 코드는 그대로인데, 그 패키지를 끌고 온 라이브러리가 버전을 바꾸거나 빼면 깨짐
- 모노레포에서는 다른 패키지 덕분에 우연히 되다가 따로 배포하거나 설치 순서가 바뀌면 깨짐
- 실제로 쓰는 패키지가 선언에 없어 업데이트와 보안 점검 대상에서 빠짐

### 매니저별 차단 방식

| 방식 | 매니저 | 최상위에 보이는 것 | 겪는 문제 |
| --- | --- | --- | --- |
| 끌어올리기 | npm, Yarn Classic | 의존성의 의존성까지 | 유령 의존성 |
| 링크 | pnpm | 직접 선언한 의존성만. 실제 파일은 `.pnpm` 아래에 있고 링크로 연결 | 링크를 따라가는 도구와 아닌 도구가 섞이면 같은 파일이 실제 경로와 링크 경로로 두 번 잡힘 |
| PnP | Yarn Berry | `node_modules` 자체가 없음. `.pnp.cjs`가 선언된 의존성만 찾아 줌 | `node_modules`를 직접 읽는 도구가 깨짐. 위 [PnP 구조](#pnp-구조)의 보완 필요 |

- [pnpm Motivation](https://pnpm.io/motivation): 프로젝트의 직접 의존성만 심볼릭 링크로 모듈 디렉터리 최상위에 둠.

> "pnpm uses symlinks to add only the direct dependencies of the project into the root of the modules directory."
>
> 출처: [Motivation | pnpm](https://pnpm.io/motivation)

- pnpm도 끌어올린 구조가 필요하면 `nodeLinker: hoisted`로 바꿀 수 있음. Yarn의 `node-modules`와 값 이름이 다름

## 참고자료
| TITLE | URL |
|---|---|
| 성능 벤치마크 사이트 | [https://pnpm.io/benchmarks](https://pnpm.io/benchmarks) |
| npm vs yarn | [https://velog.io/@jma1020/npm-yarn-%EB%AC%B4%EC%97%87%EC%9D%B4%EA%B3%A0-%EC%96%B4%EB%96%A4-%EC%B0%A8%EC%9D%B4](https://velog.io/@jma1020/npm-yarn-%EB%AC%B4%EC%97%87%EC%9D%B4%EA%B3%A0-%EC%96%B4%EB%96%A4-%EC%B0%A8%EC%9D%B4) |
| yarn vs pnpm | [https://engineering.ab180.co/stories/yarn-to-pnpm](https://engineering.ab180.co/stories/yarn-to-pnpm) |
| PnP가 node_modules 대신 만드는 로더 파일 | [https://yarnpkg.com/features/pnp](https://yarnpkg.com/features/pnp) |
| Yarn 캐시 위치와 Zero-Install 조건 | [https://yarnpkg.com/features/caching](https://yarnpkg.com/features/caching) |
| PnP용 에디터 SDK | [https://yarnpkg.com/getting-started/editor-sdks](https://yarnpkg.com/getting-started/editor-sdks) |
| packageExtensions, nodeLinker 설정 | [https://yarnpkg.com/configuration/yarnrc](https://yarnpkg.com/configuration/yarnrc) |
| pnpm이 직접 의존성만 최상위에 두는 방식과 hoisted 링커 | [https://pnpm.io/motivation](https://pnpm.io/motivation) |