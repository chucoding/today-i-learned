# Renovate

의존성 자동 업데이트 봇

## 목차

- [동작 방식](#동작-방식)
  - [설정 파일](#설정-파일)
  - [보안 업데이트](#보안-업데이트)
- [실행 방식과 요금제](#실행-방식과-요금제)
- [Dependabot과 비교](#dependabot과-비교)
  - [함께 쓰는 방법](#함께-쓰는-방법)
- [설정 예시](#설정-예시)
- [참고자료](#참고자료)

## 동작 방식

> 💡 매니저(manager)란?
> 의존성 선언 파일 한 종류를 읽고 고치는 Renovate의 단위. 파일 이름 패턴으로 대상을 찾음.

- 저장소의 의존성 선언 파일을 매니저 단위로 찾고, 새 버전이 나오면 업데이트 PR 생성
  - `npm`: `package.json`과 lockfile
  - `dockerfile`: `FROM` 이미지 태그
  - `nvm`: `.nvmrc`의 Node 버전
    - [nvm 매니저](https://docs.renovatebot.com/modules/manager/nvm/): 기본으로 `.nvmrc` 파일을 찾음.
  - `github-actions`: 워크플로의 액션 버전과 `actions/setup-node`의 `node-version` 같은 런타임 입력값
    - [github-actions 매니저](https://docs.renovatebot.com/modules/manager/github-actions/): 버전이 있는 액션에 입력으로 넘기는 언어와 런타임 버전도 갱신 대상.
- 처음 설치하면 "Configure Renovate" 온보딩 PR로 `renovate.json` 제안. 이 PR을 머지하기 전에는 다른 PR을 열지 않음

> "Conveniently, Renovate will not make any changes to your repository or raise any further Pull Requests until after you merge the onboarding Pull Request."
>
> 출처: [Installing & Onboarding - Mend Renovate CLI Docs](https://docs.renovatebot.com/getting-started/installing-onboarding/)

- Dependency Dashboard: 대기 중인 업데이트와 상태를 이슈 하나에 모아 보여 주는 기능
  - 옵션 자체 기본값은 꺼짐(`dependencyDashboard.enabled: false`). `config:recommended`를 상속하면 켜짐

### 설정 파일

> 💡 프리셋(preset)이란?
> 여러 설정을 묶어 이름을 붙인 공유 설정. `extends`에 이름을 적어 상속함.

| 옵션 | 역할 | 기본값 |
| --- | --- | --- |
| `extends` | 상속할 프리셋 목록. 보통 `config:recommended`로 시작 | `[]` |
| `packageRules` | 조건에 맞는 패키지에만 적용할 규칙(그룹, 메이저 차단, 자동 머지 등) | `[]` |
| `schedule` | 브랜치와 PR을 만들 수 있는 시간대 | `["at any time"]` |
| `timezone` | `schedule`을 해석할 시간대(IANA 형식) | `null` |
| `prConcurrentLimit` | 동시에 열려 있을 수 있는 PR 수. `0`은 무제한 | `10` |
| `prHourlyLimit` | 한 시간에 새로 여는 PR 수. `0`은 무제한 | `2` |

- `config:recommended`는 언어와 관계없이 쓰는 권장 묶음. Dependency Dashboard, 모노레포 패키지 그룹 등을 포함

### 보안 업데이트

- GitHub 보안 알림을 읽어 취약 버전을 고치는 PR 생성. GitHub 전용
- 저장소에서 Dependency graph와 Dependabot alerts를 켜면 별도 설정 없이 동작
  - 앱으로 실행하면 앱에 Dependabot alerts 읽기 권한도 필요
- `vulnerabilityAlerts`: 보안 PR에만 덧씌울 설정(그룹 이름, 라벨 등)을 담는 객체

> "For this to work, you must enable the Dependency graph, and Dependabot alerts."
>
> 출처: [Configuration Options - Mend Renovate CLI Docs](https://docs.renovatebot.com/configuration-options/)

- 보안 PR은 `schedule`과 `prConcurrentLimit`, `prHourlyLimit` 같은 제한을 무시하고 먼저 생성

> "In short: vulnerability alerts "skip the line"."
>
> 출처: [Configuration Options - Mend Renovate CLI Docs](https://docs.renovatebot.com/configuration-options/)

- 다만 Renovate 작업이 돌아야 PR이 열림. 앱의 정기 작업 주기는 아래 요금제 표 참고

## 실행 방식과 요금제

- Mend가 운영하는 앱(Mend Renovate Cloud)을 설치하거나 Renovate CLI를 직접 실행(셀프호스팅)
  - Renovate 라이선스는 AGPL(GNU Affero General Public License)
- 앱은 설치된 저장소에 정기 작업을 돌리고, 저장소 변경이나 PR과 대시보드 조작 같은 웹훅이 오면 작업을 추가로 실행

| 항목 | Community | Community (OSS) | Enterprise |
| --- | --- | --- | --- |
| 비용 | 무료. 공개와 비공개 저장소 무제한 | 무료. OSI 승인 라이선스 프로젝트가 신청, Mend 재량으로 승인 | 유료. 영업 문의 |
| 조직당 동시 작업 | 1 | 2 | 16 |
| 활성 저장소 정기 작업 | 4시간마다 | 4시간마다 | 1시간마다 |
| 작업 메모리 | 3GB | 6GB | 8GB |
| 작업 제한 시간 | 30분 | 60분 | 60분 |
| Merge Confidence | 없음 | 있음 | 있음 |

> 💡 Merge Confidence란?
> Mend가 다른 프로젝트에서 모은 신호(릴리스 경과 기간, 채택률, 테스트 통과율)로 업데이트를 받아도 될지 판단하게 돕는 기능.

## Dependabot과 비교

| 기준 | Renovate | Dependabot |
| --- | --- | --- |
| 설치 | 앱 설치나 셀프호스팅 필요 | GitHub에 내장 |
| 설정 파일 | 저장소 루트 `renovate.json` | `.github` 디렉터리의 `dependabot.yml` |
| 그룹 | 커뮤니티 그룹 프리셋 제공(`config:recommended`에 포함) | 기본은 의존성마다 PR 하나. `groups` 규칙을 직접 정의해야 묶임 |
| 대시보드 | Dependency Dashboard(`config:recommended`에 포함) | 없음 |
| 플랫폼 | GitHub, GitLab, Bitbucket, Azure 등 | 공식 Dependabot은 GitHub |
| `.nvmrc` | `nvm` 매니저로 갱신 | 지원 생태계 표에 항목 없음 |

- [비교 문서](https://docs.renovatebot.com/bot-comparison/): Dependabot도 그룹으로 묶을 수 있지만 그룹을 먼저 직접 정해야 함.

> "Dependabot can group dependencies into a single PR too, but you must set your own groups first."
>
> 출처: [Bot comparison - Mend Renovate CLI Docs](https://docs.renovatebot.com/bot-comparison/)

- Dependabot은 이름은 같아도 기능이 셋으로 나뉨

| 기능 | 하는 일 |
| --- | --- |
| Dependabot alerts | 취약한 의존성을 알림 |
| Dependabot security updates | 알림이 뜬 취약 의존성을 고치는 PR 생성. alerts와 dependency graph가 켜져 있어야 함 |
| Dependabot version updates | 취약점과 관계없이 최신 버전으로 올리는 PR 생성. `dependabot.yml`로 켬 |

> "The Dependabot security updates feature is available for repositories where you have enabled the dependency graph and Dependabot alerts."
>
> 출처: [About Dependabot security updates - GitHub Docs](https://docs.github.com/en/code-security/dependabot/dependabot-security-updates/about-dependabot-security-updates)

### 함께 쓰는 방법

- Dependabot alerts는 켬. Renovate의 보안 업데이트가 이 알림을 입력으로 씀
- Dependabot security updates는 끔. 켜 두면 같은 취약점에 Renovate와 Dependabot이 각각 PR을 엶
- Dependabot version updates(`dependabot.yml`)는 두지 않음. 일반 업데이트는 Renovate가 맡음

## 설정 예시

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["config:recommended"],
  "timezone": "Asia/Seoul",
  "schedule": ["before 9am on monday"],
  "prConcurrentLimit": 3,
  "prHourlyLimit": 2,
  "packageRules": [
    { "matchManagers": ["github-actions"], "groupName": "github-actions" }
  ]
}
```

- `$schema`: 에디터 자동 완성과 검증용 JSON 스키마
- `extends`: 권장 프리셋 상속
- `timezone`: 아래 `schedule`을 한국 시간 기준으로 해석
- `schedule`: 월요일 오전 9시 전에만 업데이트 PR 생성. 보안 PR은 이 제한을 무시
- `prConcurrentLimit: 3`: 열린 PR을 3개까지로 제한. 기본값 10보다 낮춤
- `prHourlyLimit: 2`: 한 시간에 2개까지 생성. 기본값과 같음
- `packageRules`: `github-actions` 매니저가 찾은 업데이트를 `github-actions`라는 그룹 PR 하나로 묶음
  - `matchManagers`는 규칙을 적용할 매니저를 고르고, `groupName`은 그룹 이름

## 참고자료

| TITLE | URL |
| --- | --- |
| Renovate와 Dependabot 기능 비교 | [https://docs.renovatebot.com/bot-comparison/](https://docs.renovatebot.com/bot-comparison/) |
| .nvmrc를 갱신하는 nvm 매니저 | [https://docs.renovatebot.com/modules/manager/nvm/](https://docs.renovatebot.com/modules/manager/nvm/) |
| setup-node 버전까지 갱신하는 github-actions 매니저 | [https://docs.renovatebot.com/modules/manager/github-actions/](https://docs.renovatebot.com/modules/manager/github-actions/) |
| vulnerabilityAlerts와 설정 옵션 기본값 | [https://docs.renovatebot.com/configuration-options/](https://docs.renovatebot.com/configuration-options/) |
| config:recommended 프리셋 구성 | [https://docs.renovatebot.com/presets-config/](https://docs.renovatebot.com/presets-config/) |
| 온보딩 PR과 renovate.json 위치 | [https://docs.renovatebot.com/getting-started/installing-onboarding/](https://docs.renovatebot.com/getting-started/installing-onboarding/) |
| Mend 앱 요금제와 웹훅 작업 | [https://docs.renovatebot.com/mend-hosted/overview/](https://docs.renovatebot.com/mend-hosted/overview/) |
| Mend 앱 요금제별 리소스 | [https://docs.mend.io/renovate/latest/mend-renovate-cloud-resource-tiers](https://docs.mend.io/renovate/latest/mend-renovate-cloud-resource-tiers) |
| Dependabot 지원 생태계 표 | [https://docs.github.com/en/code-security/dependabot/ecosystems-supported-by-dependabot/supported-ecosystems-and-repositories](https://docs.github.com/en/code-security/dependabot/ecosystems-supported-by-dependabot/supported-ecosystems-and-repositories) |
| Dependabot security updates 전제 조건 | [https://docs.github.com/en/code-security/dependabot/dependabot-security-updates/about-dependabot-security-updates](https://docs.github.com/en/code-security/dependabot/dependabot-security-updates/about-dependabot-security-updates) |
| dependabot.yml 위치 | [https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuring-dependabot-version-updates](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuring-dependabot-version-updates) |
| Dependabot groups 기본 동작 | [https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file](https://docs.github.com/en/code-security/dependabot/dependabot-version-updates/configuration-options-for-the-dependabot.yml-file) |
