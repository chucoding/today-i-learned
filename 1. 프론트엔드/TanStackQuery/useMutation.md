# useMutation

- [사용 이유](#사용-이유)
- [뮤테이션 후 갱신](#뮤테이션-후-갱신)
- [낙관적 업데이트](#낙관적-업데이트)
- [삭제 뮤테이션](#삭제-뮤테이션)
- [참고자료](#참고자료)

서버에 데이터를 보내거나 (POST, PUT, DELETE 등), 상태를 변경하는 "mutation"을 다룰 때 사용(비동기 작업에 대한 상태 관리, 콜백, 에러 처리, 낙관적 업데이트 등을 효율적으로 처리할 수 있게 도와줌)

## 사용 이유

- **비동기 상태 관리 자동화**
    - `isPending`, `isError`, `isSuccess` 같은 상태를 직접 관리하지 않아도 됨
    - 로딩 스피너, 에러 메시지 처리를 쉽게 구현 가능
- **쿼리 무효화 & 리프레시와의 연계**
    - 어떤 데이터를 변경한 후, 관련된 캐시(`useQuery`로 가져온 데이터)를 자동으로 **invalidate → refetch** 가능
    - 예: 게시글 작성(POST) 후 `posts` 리스트 쿼리를 다시 불러오기
- **낙관적 업데이트 (Optimistic Update)**
    - 서버 응답을 기다리지 않고, UI를 먼저 업데이트 → 빠른 사용자 경험 제공
    - 실패 시 `onError`에서 롤백 가능
- **재시도 & 에러 핸들링 내장**
    - `retry`, `retryDelay` 같은 옵션으로 안정적인 API 호출 지원
    - 글로벌 에러 핸들링도 쉽게 연동 가능
- **전역 상태/캐시 관리와 통합**
    - 그냥 API 호출만 하는 게 아니라, **React Query의 캐싱 전략과 완벽하게 통합**된다는 점이 핵심

## 뮤테이션 후 갱신

- 공식 가이드 권장은 [`invalidateQueries`](./useQueryClient.md#invalidatequeries). `onSuccess`에서 호출
- 무효화 Promise를 반환하면 재조회가 끝날 때까지 `isPending` 유지
- 응답에 화면에 필요한 값이 전부 있을 때만 [`setQueryData`](./useQueryClient.md#setquerydata)로 직접 갱신

## 낙관적 업데이트

- 응답 전에 캐시를 먼저 바꿔 즉시 반영하는 방식. 성공 후 처리가 아니라 요청 전 처리
- 좋아요, 토글처럼 즉각 반응이 중요할 때만 사용. 모든 뮤테이션에 필요하지 않음
- `cancelQueries`: 진행 중인 재조회 취소. 늦게 온 응답이 낙관적 데이터를 덮어쓰는 것 방지

1. `onMutate`: `cancelQueries` → 현재 값 저장 → `setQueryData`로 예상 값 기록 → 저장 값 반환
2. `onError`: 저장 값으로 롤백
3. `onSettled`: `invalidateQueries`로 서버와 다시 맞춤

```ts
useMutation({
  mutationFn: likePost,
  onMutate: async (id) => {
    const { queryKey } = postQueries.detail(id)
    await queryClient.cancelQueries({ queryKey })
    const previous = queryClient.getQueryData(queryKey)
    queryClient.setQueryData(queryKey, (prev) => (prev ? { ...prev, liked: true } : prev))
    return { previous }
  },
  onError: (_error, id, context) => {
    queryClient.setQueryData(postQueries.detail(id).queryKey, context?.previous)
  },
  onSettled: (_data, _error, id) => {
    queryClient.invalidateQueries({ queryKey: postQueries.detail(id).queryKey })
  },
})
```

## 삭제 뮤테이션

- 콜백 순서: 훅 정의의 `onSuccess` → `mutate(vars, { onSuccess })`
  - 훅이 캐시를 만지는 시점에는 지운 항목의 상세가 아직 마운트 상태
  - 상세를 `invalidateQueries`하면 바로 재조회해 404
  - `removeQueries`해도 화면을 떠나기 전 리렌더가 끼면 재조회해 404. 배칭 타이밍에 따라 갈림
- 권장: 훅은 목록만 무효화, 지운 상세는 그대로 둠
  - 화면의 이동, 패널 닫기, 선택 해제가 구독을 끊음
  - 남은 캐시는 `gcTime` 뒤 자동 정리
  - 삭제 뮤테이션에서는 무효화 Promise를 반환하지 않음. 반환하면 목록 재조회가 끝날 때까지 `mutate` 콜백의 이동이 밀림
- 함정
  - 루트 키 무효화가 활성 상세까지 휩쓸어 404 재조회
  - 훅이 인자로 받은 `options`를 자기 `onSuccess` 뒤에 펼치면 `options.onSuccess`가 훅의 무효화를 덮어씀. `mutate` 콜백의 `onSuccess`는 덮어쓰지 않음

```ts
export const useDeletePost = () => {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: deletePost,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: postQueries.lists() })
    },
  })
}

// 화면: 떠나는 동작은 mutate 콜백에서
deletePostMutation.mutate(id, {
  onSuccess: () => navigate(POST_LIST_PATH, { replace: true }),
})
```

## 참고자료

| TITLE | URL |
| --- | --- |
| 뮤테이션 후 무효화 권장 방식 | [https://tanstack.com/query/latest/docs/framework/react/guides/invalidations-from-mutations](https://tanstack.com/query/latest/docs/framework/react/guides/invalidations-from-mutations) |
| 낙관적 업데이트의 취소, 기록, 롤백 흐름 | [https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates](https://tanstack.com/query/latest/docs/framework/react/guides/optimistic-updates) |
| 무효화와 직접 갱신 선택 기준 | [https://tkdodo.eu/blog/mastering-mutations-in-react-query](https://tkdodo.eu/blog/mastering-mutations-in-react-query) |
| 구독 정리는 컴포넌트를 내리는 쪽의 몫 | [https://github.com/TanStack/query/discussions/1886](https://github.com/TanStack/query/discussions/1886) |
