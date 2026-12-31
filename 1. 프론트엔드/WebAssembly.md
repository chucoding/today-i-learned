# WebAssembly

브라우저에서 실행하는 바이너리 코드의 로딩과 전송

## 목차

- [정의](#정의)
- [쓰는 경우](#쓰는-경우)
- [스트리밍 컴파일](#스트리밍-컴파일)
- [압축 전송](#압축-전송)
- [캐시](#캐시)
- [참고자료](#참고자료)

## 정의

- C++, Rust, Kotlin 같은 언어를 컴파일해 브라우저에서 실행하는 바이너리 형식. 줄여서 Wasm.
- JS를 대체하지 않고 함께 동작. `.wasm` 파일을 내려받고 실행하는 일도 JS가 맡음.

## 쓰는 경우

| 맞는 경우 | 맞지 않는 경우 |
|---|---|
| 이미지 편집, 대용량 파싱처럼 계산이 무거운 기능 | 네트워크나 DOM 갱신이 병목인 일반 화면 |
| 다른 언어로 만든 코드를 웹에서 재사용 | 첫 로딩 용량이 특히 중요한 페이지 |

## 스트리밍 컴파일

- 파일을 다 받을 때까지 기다리지 않고, 내려받는 동안 컴파일을 함께 진행하는 방식.
- `fetch()` 결과를 `instantiateStreaming()`에 바로 넘기는 것이 [가장 빠르고 효율적인 방법](https://developer.mozilla.org/en-US/docs/WebAssembly/Guides/Loading_and_running).

```js
const { instance } = await WebAssembly.instantiateStreaming(
  fetch('/app.wasm'),
  importObject, // Wasm에 넘길 JS 함수, 메모리 등
);
```

- 서버가 [`Content-Type: application/wasm`으로 응답해야 동작](https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/JavaScript_interface/instantiateStreaming_static). 다르면 `TypeError` 발생.

## 압축 전송

- `.wasm`도 JS처럼 Brotli나 Gzip으로 압축해 전송. 응답의 `Content-Encoding` 헤더로 확인.
- CDN 자동 압축에는 크기 상한이 있을 수 있음. 넘는 파일은 빌드 때 미리 압축해 올리고, 압축 방식에 맞는 `Content-Encoding`(`br`, `gzip`)으로 응답.
  - CloudFront: 1,000바이트에서 10,000,000바이트 사이의 파일만 자동 압축.

## 캐시

| 종류 | 저장하는 것 | 줄어드는 비용 |
|---|---|---|
| HTTP 캐시 | 내려받은 `.wasm` 파일 | 다운로드 |
| 코드 캐시 | 컴파일된 기계어 | 컴파일 |

- 파일명에 해시를 붙이고 `max-age`를 길게 설정. 내용이 같으면 URL도 같아 두 캐시를 모두 재사용.
- Chrome의 코드 캐시는 [스트리밍 API로 불러온 128KB 이상 파일](https://v8.dev/blog/wasm-code-caching)에만 적용. 크기 기준은 2019년 글 기준.

## 참고자료

| TITLE | URL |
|---|---|
| 스트리밍 방식과 ArrayBuffer 방식 비교 | [https://developer.mozilla.org/en-US/docs/WebAssembly/Guides/Loading_and_running](https://developer.mozilla.org/en-US/docs/WebAssembly/Guides/Loading_and_running) |
| instantiateStreaming의 MIME 타입 조건 | [https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/JavaScript_interface/instantiateStreaming_static](https://developer.mozilla.org/en-US/docs/WebAssembly/Reference/JavaScript_interface/instantiateStreaming_static) |
| CloudFront 자동 압축의 크기 범위 | [https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/ServingCompressedFiles.html](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/ServingCompressedFiles.html) |
| Chrome 코드 캐시의 적용 조건 | [https://v8.dev/blog/wasm-code-caching](https://v8.dev/blog/wasm-code-caching) |
