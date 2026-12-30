# queryOptions

- [정의](#정의)
- [왜 쓰는가](#왜-쓰는가)
- [파일을 묶는 단위](#파일을-묶는-단위)
- [Next.js의 use client 경계](#nextjs의-use-client-경계)
- [참고자료](#참고자료)

## 정의

`queryKey`와 `queryFn`을 한 객체로 묶어 여러 곳에서 재사용하게 하는 v5 헬퍼. 런타임에는 받은 객체를 그대로 반환하고, 타입 추론만 더함.

```ts
import { noop, queryOptions, useQuery } from '@tanstack/react-query'

// features/user/queries.ts ('use client' 없음)
export const userQueries = {
  all: () => ['users'],
  detail: (id: string) =>
    queryOptions({
      queryKey: [...userQueries.all(), id],
      queryFn: () => getUser(id),
    }),
}

useQuery(userQueries.detail(id)) // 클라이언트 컴포넌트
await queryClient.query(userQueries.detail(id)).catch(noop) // 서버 컴포넌트에서 프리페치
```

## 왜 쓰는가

- `queryFn`이 쓰는 값은 `queryKey`에도 있어야 하므로 둘을 떨어뜨리지 않음
- `useQuery`만 감싼 커스텀 훅은 컴포넌트와 훅 안에서만 호출 가능. 옵션 객체는 [`queryClient.query`](./useQueryClient.md#query) 같은 함수 호출에도 사용
- `getQueryData(userQueries.detail(id).queryKey)`의 반환 타입까지 추론

## 파일을 묶는 단위

| 단위 | 예시 | 특징 |
| --- | --- | --- |
| 종류별 | `apis/`, `hooks/` | 기능 하나를 고칠 때 여러 폴더 이동 |
| 엔드포인트별 | `get-user.ts`, `update-user.ts` | 관련 코드는 모이지만 엔드포인트 수만큼 파일 증가 |
| 기능별 | `features/user/queries.ts` | 수정과 삭제 범위가 한곳. 파일 수도 적음 |

- 기능이 늘어날수록 한곳만 고치면 되는 기능별 묶기가 유리
- 쿼리 키도 전역 파일에 모으지 않고 [기능 폴더의 쿼리 옆에](https://tkdodo.eu/blog/effective-react-query-keys) 둠

## Next.js의 use client 경계

- `useQuery`, `useMutation`은 클라이언트 전용이지만 `queryFn`은 서버 프리페치에서도 실행
- `'use client'` 파일이 내보낸 함수는 [서버에서 호출 불가](https://react.dev/reference/rsc/use-client). 훅과 `queryFn`을 그 파일에 함께 두면 서버 프리페치에 못 씀
- `queryOptions`는 `'use client'` 없는 파일에 두고, 훅은 클라이언트 컴포넌트에서 호출

## 참고자료

| TITLE | URL |
| --- | --- |
| queryKey와 queryFn을 묶어 공유하는 헬퍼 | [https://tanstack.com/query/latest/docs/framework/react/guides/query-options](https://tanstack.com/query/latest/docs/framework/react/guides/query-options) |
| 커스텀 훅 대신 queryOptions를 쓰는 이유와 팩토리 패턴 | [https://tkdodo.eu/blog/the-query-options-api](https://tkdodo.eu/blog/the-query-options-api) |
| 쿼리 키와 쿼리를 기능 폴더에 함께 두는 구조 | [https://tkdodo.eu/blog/effective-react-query-keys](https://tkdodo.eu/blog/effective-react-query-keys) |
| 서버 컴포넌트에서 프리페치하는 방법 | [https://tanstack.com/query/latest/docs/framework/react/guides/advanced-ssr](https://tanstack.com/query/latest/docs/framework/react/guides/advanced-ssr) |
| use client 모듈의 값을 서버에서 쓸 때의 제약 | [https://react.dev/reference/rsc/use-client](https://react.dev/reference/rsc/use-client) |
