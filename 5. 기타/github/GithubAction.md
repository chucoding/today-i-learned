# Github Actions

## 목차

- [액션 종류](#액션-종류)
  - [패키지 매니저](#패키지-매니저)
  - [Node 버전 지정](#node-버전-지정)
- [environments](#environments)
- [secrets](#secrets)
  - [사용 제한](#사용-제한)
  - [Repository secrets](#repository-secrets)
  - [Environment secrets](#environment-secrets)
- [잡 병렬화](#잡-병렬화)
  - [나누면 생기는 문제](#나누면-생기는-문제)
  - [always()와 !cancelled()](#always와-cancelled)
- [참고자료](#참고자료)

## 액션 종류

- `pnpm/action-setup@v2` : Github Actions 실행 환경에 pnpm을 설치
- `actions/setup-node@v4` : Node.js 환경을 설정하고 pnpm 캐시 활성화

> 💡 node-version을 생략하면 러너 이미지에 미리 설치된 Node를 사용(이미지가 갱신되면 버전도 바뀜)

### 패키지 매니저

레포에서 쓰는 패키지 매니저를 CI에서도 그대로 맞추는 것이 중요.(테스트 환경 통일)

### Node 버전 지정

`node-version-file: .nvmrc`로 읽을 때 `.nvmrc`에 무엇을 적느냐로 갈림.


| 방식                         | `.nvmrc`  | 장점                       | 단점                                   |
| -------------------------- | --------- | ------------------------ | ------------------------------------ |
| 메이저만                       | `22`      | 관리 부담 없음                 | 러너 캐시의 22.x 사용, 이미지 갱신 전까지 이전 패치로 빌드 |
| 메이저 + `check-latest: true` | `22`      | 최신 보안 패치 자동 반영           | 빌드 시점마다 Node 달라짐, 최신 확인과 다운로드로 느려질 수 있음        |
| 정확한 버전 고정                  | `22.23.4` | 재현 가능한 빌드, 버전 변경이 PR로 남음 | 보안 릴리스마다 직접 올려야 함                    |


- `check-latest` 기본값은 `false`. 공식 문서도 안정성과 고정 버전을 원하면 끄라고 안내.

- 고정이 맞는 경우
  - 예전 태그를 다시 빌드해 롤백하는 배포. 자동 패치면 같은 태그도 그날의 Node로 빌드됨.
  - 정적 산출물만 배포하는 앱.
    - 런타임에 Node가 돌지 않아 자동 패치 이득이 작음.
- 고정 버전 자동 갱신은 Renovate `nvm` 매니저가 `.nvmrc`를 기본 지원.

## environments

배포 보호 규칙을 사용하여 환경을 만들고 해당 환경을 보호 (ex. production / staging )

- public repo에서만 무료 사용 가능

## secrets

### 사용 제한

- repository secrets : 100
- environment secrets : 100
- organization secrets : 1000

### Repository secrets

- 범위: 레포지토리 내 모든 워크플로/JOB에서 사용 가능.
- 사용법: `secrets.MY_SECRET`로 어디서나 참조.
- 보호: 일반 비밀값 보호만(로그 마스킹 등). 환경별 승인/대기 같은 추가 보호는 없음.

### Environment secrets

- 범위: 특정 환경(예: staging, production)로 한정.
→ JOB에 `environment: production` 처럼 선언해야 해당 환경 시크릿/변수가 노출됨
- 보호: 환경의 필수 리뷰어(승인), 대기 시간, 배포 브랜치 제한 같은 보호 규칙을 붙일 수 있어 배포 경로를 더 엄격하게 통제 가능.

## 잡 병렬화

한 잡에서 install, lint, typecheck, build, test를 직렬로 돌리면 전체 시간은 단계 시간의 합. 잡을 나눠 병렬로 돌리면 가장 긴 잡의 시간으로 줄어듦.

```yaml
jobs:
  prepare: ...
  checks:            # lint, typecheck, build
    needs: prepare
  test:
    needs: prepare
  gate:              # 결과를 모으는 판정 잡
    needs: [checks, test]
    if: ${{ !cancelled() }}
    runs-on: ubuntu-latest
    steps:
      - if: ${{ needs.checks.result != 'success' || needs.test.result != 'success' }}
        run: exit 1
```

### 나누면 생기는 문제

| 문제 | 원인 | 대응 |
| --- | --- | --- |
| 결과가 흩어짐 | 잡마다 성공 여부가 따로 남음 | 판정 잡 하나만 필수 검사(required check)로 등록. 빌드가 깨졌는데 테스트만 통과해 머지되는 일을 막음 |
| 앞 단계 산출물을 못 씀 | 잡마다 새 러너라 다른 잡이 만든 파일(codegen 결과 등)이 없음 | 산출물에 의존하는 단계는 같은 잡에 둠 |
| 러너 사용량 증가 | 잡마다 체크아웃과 설치를 다시 함 | 걸리는 시간은 줄어도 비용은 늘 수 있음을 감안 |
| 빨리 끝내기 사라짐 | 직렬일 때는 lint가 실패하면 test를 건너뛰었지만 병렬은 둘 다 끝까지 돎 | 비용과 시간 중 무엇을 우선할지 결정 |
| 러너 대기 | 잡 사이마다 새 러너를 받는 시간 | 잡을 너무 잘게 나누지 않음 |

- 판정 잡은 `needs`로 묶은 잡이 실패해도 돌아야 실패를 판정할 수 있음
  - [workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax): `needs`로 기다리는 잡이 실패하거나 건너뛰어지면 그 잡을 기다리는 잡도 모두 건너뜀. 계속 돌게 하려면 `if`에 조건식을 씀.
  - [Troubleshooting required status checks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks): 필수 검사에서 건너뜀은 성공으로 처리. 판정 잡이 건너뛰어지면 머지를 막지 못함.
- 판정 잡은 실행된다고 저절로 실패하지 않음. `needs.<job_id>.result`(`success`, `failure`, `cancelled`, `skipped`)를 검사해 직접 실패 처리
  - [Contexts reference](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts): 의존하는 잡의 결과값.
- `timeout-minutes`는 워크플로 전체가 아니라 잡마다 걸림. 기본 360분

### always()와 !cancelled()

| 조건 | 앞 잡 실패 | 워크플로 취소 |
| --- | --- | --- |
| 조건 없음(기본 `success()`) | 건너뜀 | 건너뜀 |
| `always()` | 실행 | 실행 |
| `!cancelled()` | 실행 | 건너뜀 |

- 판정 잡에 `always()`를 쓰면 사용자가 취소해도 끝까지 돌아 취소가 먹지 않음. 공식 문서도 `!cancelled()`를 권장

> "Causes the step to always execute, and returns `true`, even when canceled."
>
> 출처: [Evaluate expressions in workflows and actions - GitHub Docs](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions)

## 참고자료


| TITLE                  | URL                                                                                                                                                                              |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| check-latest 동작과 기본값   | [https://github.com/actions/setup-node/blob/main/docs/advanced-usage.md](https://github.com/actions/setup-node/blob/main/docs/advanced-usage.md) |
| node-version 생략 시 동작 | [https://techearl.com/nodejs-github-actions-setup-node](https://techearl.com/nodejs-github-actions-setup-node)                                                                   |
| Renovate의 .nvmrc 자동 갱신 | [https://docs.renovatebot.com/modules/manager/nvm/](https://docs.renovatebot.com/modules/manager/nvm/)                                                                           |
| always()와 !cancelled()의 취소 처리 | [https://docs.github.com/en/actions/reference/workflows-and-actions/expressions](https://docs.github.com/en/actions/reference/workflows-and-actions/expressions) |
| needs 실패 시 건너뜀과 잡별 timeout-minutes | [https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) |
| 건너뛴 필수 검사가 성공으로 처리되는 문제 | [https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks) |
| 판정 잡이 읽는 needs 결과값 | [https://docs.github.com/en/actions/reference/workflows-and-actions/contexts](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts) |
