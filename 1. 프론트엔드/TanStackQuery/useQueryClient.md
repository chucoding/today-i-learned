# useQueryClient

캐시를 직접 다루는 queryClient 함수 모음

- [함수 고르기](#함수-고르기)
- [invalidateQueries](#invalidatequeries)
- [setQueryData](#setquerydata)
- [getQueryData](#getquerydata)
- [cancelQueries](#cancelqueries)
- [resetQueries](#resetqueries)
- [removeQueries](#removequeries)
- [clear](#clear)
- [prefetchQuery](#prefetchquery)
- [참고자료](#참고자료)

## 함수 고르기

| 하고 싶은 일 | 함수 | 서버 요청 |
| --- | --- | --- |
| 저장 후 관련 목록 갱신 | `invalidateQueries` | 활성 쿼리만 |
| 캐시 값을 직접 바꾸기 | `setQueryData` | 없음 |
| 캐시 값 읽기 | `getQueryData` | 없음 |
| 진행 중인 조회 취소 | `cancelQueries` | 없음 |
| 이전 데이터를 비우고 다시 받기 | `resetQueries` | 활성 쿼리만 |
| 안 쓰는 캐시 지우기 | `removeQueries` | 없음 |
| 로그아웃, 사용자 전환 때 전부 비우기 | `clear` | 없음 |
| 다음 화면 데이터 미리 받기 | `prefetchQuery` | 캐시가 없거나 stale일 때 |

- 활성 쿼리는 지금 화면에서 `useQuery`로 구독 중인 쿼리

## invalidateQueries

- 데이터는 남기고 stale로 표시한 뒤 활성 쿼리만 재조회
- 쓰는 때
  - 등록, 수정, 삭제 후 갱신의 기본 방법
  - 정렬된 목록처럼 직접 고치기 어려운 데이터
- 키 앞부분이 같은 쿼리를 모두 무효화

```ts
queryClient.invalidateQueries({ queryKey: postQueries.lists() })
```

## setQueryData

- 요청 없이 캐시 값을 바로 바꿈
- 쓰는 때
  - 수정 응답에 화면에 필요한 값이 전부 있을 때
  - [낙관적 업데이트](./useMutation.md#낙관적-업데이트)로 응답 전에 먼저 반영할 때
- 정렬, 필터, 페이지가 있는 목록에는 맞지 않음. 새 항목의 위치를 프론트에서 다시 계산해야 함
- 캐시에서 꺼낸 객체를 직접 고치지 않고 새 객체 반환

```ts
// 응답을 그대로 넣기
queryClient.setQueryData(postQueries.detail(id).queryKey, updatedPost)

// 이전 값으로 새 값 만들기
queryClient.setQueryData(postQueries.detail(id).queryKey, (prev) =>
  prev ? { ...prev, liked: true } : prev
)
```

## getQueryData

- 캐시 값을 한 번 읽음. 없으면 `undefined`
- 쓰는 때
  - 낙관적 업데이트에서 되돌릴 값 저장
- 구독이 아니라서 값이 바뀌어도 리렌더 없음. 화면에 그릴 값은 `useQuery`로 읽음

```ts
const previous = queryClient.getQueryData(postQueries.detail(id).queryKey)
```

## cancelQueries

- 진행 중인 조회를 취소
- 쓰는 때
  - `setQueryData`로 먼저 바꾼 값을 늦게 온 응답이 덮어쓰지 않게 할 때

```ts
await queryClient.cancelQueries({ queryKey: postQueries.detail(id).queryKey })
```

## resetQueries

- 데이터를 비우고 활성 쿼리를 재조회. `initialData`가 있으면 그 값으로 되돌림
- 쓰는 때
  - 이전 데이터가 잠깐이라도 보이면 안 될 때
- 비활성 쿼리는 데이터만 비우고 요청하지 않음. `enabled: false`인 쿼리도 같음
- 데이터를 둔 채 다시 받으려면 [`refetch`](./refetch.md#refetch-vs-resetqueries)

## removeQueries

- 캐시에서 쿼리를 지움. 지우는 시점에는 재조회 없음
- 쓰는 때
  - 구독하는 화면이 이미 사라진 캐시 정리
- 리렌더를 일으키지 않아, 보고 있는 화면에 쓰면 이전 데이터가 그대로 남음
  - 다른 이유로 리렌더되는 순간 로딩 상태로 떨어지고 재조회 시작

> If the page re-renders for some other reason, it will go back to `loading` state and start to fetch.
>
> 출처: [removeQueries doesn't always remove the query's cache](https://github.com/TanStack/query/discussions/3399)

## clear

- 쿼리 캐시와 뮤테이션 캐시를 전부 비움
- 쓰는 때
  - 로그아웃, 사용자 전환

## prefetchQuery

- 데이터를 미리 받아 캐시에 저장. 결과를 반환하지 않고 에러도 던지지 않음
- 쓰는 때
  - 링크에 마우스를 올렸을 때 다음 화면 데이터
  - 페이지네이션의 다음 페이지
  - 모달을 열기 전

```tsx
<Link
  to={`/posts/${id}`}
  onMouseEnter={() => queryClient.prefetchQuery(postQueries.detail(id))}
/>
```

## 참고자료

| TITLE | URL |
| --- | --- |
| 함수별 공식 동작 정의 | [https://tanstack.com/query/latest/docs/reference/QueryClient](https://tanstack.com/query/latest/docs/reference/QueryClient) |
| 저장 후 무효화 권장 방식 | [https://tanstack.com/query/latest/docs/framework/react/guides/invalidations-from-mutations](https://tanstack.com/query/latest/docs/framework/react/guides/invalidations-from-mutations) |
| setQueryData로 응답을 반영하는 방법과 불변 갱신 | [https://tanstack.com/query/latest/docs/framework/react/guides/updates-from-mutation-responses](https://tanstack.com/query/latest/docs/framework/react/guides/updates-from-mutation-responses) |
| 무효화와 직접 갱신 선택 기준 | [https://tkdodo.eu/blog/mastering-mutations-in-react-query](https://tkdodo.eu/blog/mastering-mutations-in-react-query) |
| removeQueries가 리렌더하지 않는 이유 | [https://github.com/TanStack/query/discussions/3399](https://github.com/TanStack/query/discussions/3399) |
| 활성 쿼리를 removeQueries로 지워도 리렌더 시 재조회 | [https://github.com/TanStack/query/discussions/3169](https://github.com/TanStack/query/discussions/3169) |
| resetQueries가 비활성 쿼리를 재조회에서 거르는 소스 | [https://github.com/TanStack/query/blob/main/packages/query-core/src/queryClient.ts](https://github.com/TanStack/query/blob/main/packages/query-core/src/queryClient.ts) |
| prefetchQuery를 부르는 시점 | [https://tanstack.com/query/latest/docs/framework/react/guides/prefetching](https://tanstack.com/query/latest/docs/framework/react/guides/prefetching) |
