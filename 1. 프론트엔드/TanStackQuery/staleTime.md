# staleTime

캐시 신선도와 진행 중 요청 공유

- [staleTime 정의](#staletime-정의)
- [진행 중 요청 공유](#진행-중-요청-공유)
- [흔한 오해](#흔한-오해)
- [cancelRefetch](#cancelrefetch)
- [참고자료](#참고자료)

## staleTime 정의

- 받아 둔 데이터를 새 요청 없이 써도 되는 시간. 기본값 `0`
  - [useQuery 레퍼런스](https://tanstack.com/query/latest/docs/framework/react/reference/useQuery): 이 시간이 지나면 stale로 봄.
- 응답이 캐시에 들어온 뒤부터 의미가 있음
  - `fetchQuery`: fresh면 캐시 데이터 반환, stale이면 새로 요청
  - `useQuery`: stale이어도 마운트, 창 포커스, 재연결 같은 계기가 있을 때만 재조회
  - `0`이면 응답을 받는 순간 stale

## 진행 중 요청 공유

- 같은 쿼리 키로 이미 가져오는 중이면 기본적으로 새 요청을 만들지 않고 진행 중인 요청의 promise를 그대로 반환
  - 예외는 아래 `cancelRefetch`
  - query-core `Query.fetch`: 진행 중 fetch가 있으면 새로 시작하지 않고 그 promise를 돌려준다는 주석.
- staleTime과 별개. staleTime은 요청을 보낼지 정하고, 공유는 요청을 보내려는 순간 진행 중인 요청이 있으면 그것을 씀
- 호출한 쪽이 모두 같은 promise를 기다리므로 같은 응답을 받음. 응답 순서가 뒤바뀔 여지 없음

| 시점 | `fetchQuery` 동작 (`staleTime: 0`) |
| --- | --- |
| 같은 키 요청이 진행 중 | 진행 중 promise 반환. 요청 1건 |
| 요청이 끝난 뒤 다시 호출 | 데이터가 이미 stale이라 새 요청 |

## 흔한 오해

- "staleTime이 0이면 호출할 때마다 요청이 나감"
  - `fetchQuery` 기준으로는 요청이 끝난 뒤에만 맞는 말. 진행 중에는 공유가 먼저 적용됨

## cancelRefetch

- 진행 중 요청을 공유할지 취소하고 새로 보낼지 정하는 옵션
- `refetch`, `refetchQueries`, `invalidateQueries`는 기본값 `true`라 진행 중 요청을 취소하고 새로 보냄
  - [QueryClient 레퍼런스](https://tanstack.com/query/latest/docs/reference/QueryClient): `refetchQueries`는 기본으로 실행 중인 fetch를 취소한 뒤 새로 시작.
  - 캐시에 데이터가 이미 있을 때만 취소. 첫 로딩 중이면 이 경우에도 진행 중 요청을 공유
- `fetchQuery`는 이 옵션을 넘기지 않아 진행 중 요청을 공유

## 참고자료

| TITLE | URL |
| --- | --- |
| staleTime 정의와 기본값 | [https://tanstack.com/query/latest/docs/framework/react/reference/useQuery](https://tanstack.com/query/latest/docs/framework/react/reference/useQuery) |
| fetchQuery와 cancelRefetch 기본값 | [https://tanstack.com/query/latest/docs/reference/QueryClient](https://tanstack.com/query/latest/docs/reference/QueryClient) |
| 진행 중 fetch의 promise 재사용 소스 | [https://github.com/TanStack/query/blob/main/packages/query-core/src/query.ts](https://github.com/TanStack/query/blob/main/packages/query-core/src/query.ts) |
| refetch의 cancelRefetch 기본값 소스 | [https://github.com/TanStack/query/blob/main/packages/query-core/src/queryObserver.ts](https://github.com/TanStack/query/blob/main/packages/query-core/src/queryObserver.ts) |
