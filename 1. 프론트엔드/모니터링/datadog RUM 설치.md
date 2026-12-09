# datadog RUM 설치

Datadog RUM Browser SDK 설치 방식

## 목차

- [세션 리플레이 모듈 청크](#세션-리플레이-모듈-청크)
- [설치 방식 비교](#설치-방식-비교)
- [참고자료](#참고자료)

## 세션 리플레이 모듈 청크

> 💡 코드 분할(code splitting)이란?
> 번들을 여러 파일(청크)로 나누고, 필요한 시점에 동적 `import()`로 해당 청크를 받아 오는 빌드 방식

- SDK v6부터 세션 리플레이 모듈(사용자 화면의 DOM 변화를 기록하는 코드)을 별도 청크로 분리
  - 리플레이 샘플링에 든 세션만 이 모듈을 받아 나머지 세션의 번들 크기 감소

  > "Session Replay module is now lazy-loaded using dynamic imports."
  >
  > 출처: [Upgrade the RUM Browser SDK](https://docs.datadoghq.com/real_user_monitoring/guide/browser-sdk-upgrade/)

  - SDK 관리자: 호스트 앱의 부담을 줄이려고 코드 분할을 넣었고, 대부분의 번들러가 지원해서 거기에 기댐.

  > "For context, we added code-splitting to reduce the SDK overhead on the host app. The browser now downloads only what it needs, which improves load time. Most bundlers support code-splitting today, so we rely on it."
  >
  > 출처: [Add configuration option to disable lazy loading of session replay recorder module](https://github.com/DataDog/browser-sdk/issues/3939)

  - 이 모듈을 본체와 한 파일에 합치는 옵션 요청 이슈는 열린 상태. 코드 분할을 못 쓰는 환경에는 CDN 설치나 v5 유지를 권고
- 청크 파일 이름. 원문 이름은 `recorder`
  - v6: `recorder-<해시>-datadog-rum.js`
  - v7: `datadog-rum-recorder.js`처럼 `datadog` 접두. 옛 이름에 맞춘 [CSP](../HTML/CSP.md)나 캐시 규칙은 갱신 필요

## 설치 방식 비교

| 항목 | npm + 번들러 | CDN |
| --- | --- | --- |
| 싣는 대상 | `@datadog/browser-rum` 패키지 | `https://www.datadoghq-browser-agent.com/<사이트>/v<메이저>/datadog-rum.js`. `<사이트>`는 Datadog 사이트 식별자(예: `us1`) |
| 세션 리플레이 청크 관리 | 번들러가 만들어 빌드 산출물에 포함 | Datadog이 함께 호스팅. SDK가 필요할 때 추가 청크를 받음 |
| 버전 | lockfile로 정확한 버전 고정 | 주소에 메이저 버전만 지정. 그 메이저 안의 새 버전이 자동 반영 |
| CSP `script-src` | `'self'` 유지 | CDN 오리진 추가. 스크립트 태그에 [`crossorigin` 속성](https://docs.datadoghq.com/real_user_monitoring/guide/browser-sdk-upgrade/) |
| 외부 스크립트 | 없음 | 제3자 스크립트가 페이지에 실림 |
| 맞는 경우 | 번들러로 빌드하는 웹 앱 | 코드 분할을 못 쓰는 빌드, 번들러를 거치지 않는 페이지 |

- 두 방식 공통으로 CSP `connect-src`에 수집 주소 추가. US1은 `https://browser-intake-datadoghq.com`
- [CDN은 async와 sync로 다시 나뉨](https://docs.datadoghq.com/real_user_monitoring/browser/setup/client/)
  - async: 페이지 성능 우선. 초기화 전에 생긴 에러, 리소스, 사용자 동작은 놓칠 수 있음.
  - sync: 이벤트 수집 우선. 페이지 로드 성능에 영향
- 세션 리플레이 압축 Worker는 두 방식 모두 [페이지와 같은 오리진 필요](https://docs.datadoghq.com/integrations/content_security_policy_logs/). CDN 설치여도 CDN에서 받을 수 없어 `worker-src blob:`을 열거나 Worker 파일을 같은 오리진에 두고 `workerUrl`로 지정

## 참고자료

| TITLE | URL |
| --- | --- |
| 세션 리플레이 모듈 분리와 v7 청크 이름, `crossorigin`, US1 수집 주소 | [https://docs.datadoghq.com/real_user_monitoring/guide/browser-sdk-upgrade/](https://docs.datadoghq.com/real_user_monitoring/guide/browser-sdk-upgrade/) |
| 세션 리플레이 모듈 단일 파일 옵션 요청과 관리자 답변 | [https://github.com/DataDog/browser-sdk/issues/3939](https://github.com/DataDog/browser-sdk/issues/3939) |
| npm과 CDN 설치, CDN async와 sync 선택 기준 | [https://docs.datadoghq.com/real_user_monitoring/browser/setup/client/](https://docs.datadoghq.com/real_user_monitoring/browser/setup/client/) |
| CDN `script-src`와 Worker 같은 오리진 제약 | [https://docs.datadoghq.com/integrations/content_security_policy_logs/](https://docs.datadoghq.com/integrations/content_security_policy_logs/) |
