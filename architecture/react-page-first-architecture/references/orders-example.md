# 주문 목록·상세 예시

여러 페이지와 공유 행동의 전체 배치를 판단할 때 읽는다. 요구사항은 주문 목록·상세, URL 목록 필터, 두 화면의 동일한 주문 취소, 공통 세션이다. React Query를 사용하는 예시이며 폴더 전체를 복제하는 템플릿은 아니다.

```text
src/
├── app/
│   ├── router/
│   └── providers/
├── pages/
│   ├── orders-list/
│   │   ├── OrdersListPage.tsx
│   │   ├── ui/
│   │   │   ├── OrdersFilters.tsx
│   │   │   └── OrdersTable.tsx
│   │   ├── model/
│   │   │   ├── useOrdersFilters.ts
│   │   │   └── useOrdersList.ts
│   │   ├── api/
│   │   │   ├── orders.api.ts
│   │   │   └── orders.queries.ts
│   │   └── lib/
│   │       └── parseOrdersFilters.ts
│   └── order-detail/
│       ├── OrderDetailPage.tsx
│       ├── ui/OrderDetails.tsx
│       ├── model/useOrderDetail.ts
│       └── api/
│           ├── orderDetail.api.ts
│           └── orderDetail.queries.ts
├── features/
│   └── cancel-order/
│       ├── index.ts
│       ├── ui/CancelOrderDialog.tsx
│       ├── model/useCancelOrder.ts
│       └── api/
│           ├── cancelOrder.api.ts
│           └── cancelOrder.mutations.ts
├── entities/
│   ├── order/
│   │   ├── index.ts
│   │   ├── model/order.types.ts
│   │   └── api/order.keys.ts
│   └── session/
│       ├── index.ts
│       └── model/
│           ├── SessionProvider.tsx
│           └── useSession.ts
└── shared/
    ├── api/httpClient.ts
    └── ui/Button.tsx
```

## 흐름과 경계

1. `OrdersListPage`는 `useOrdersFilters`가 관리하는 URL 조건을 `useOrdersList`에 전달한다. `useOrdersList`는 페이지 `api/`의 query 훅을 호출하고, 페이지는 결과와 핸들러를 UI에 연결한다.
2. 상세는 `useOrderDetail`에서 상세 페이지의 query 훅을 사용한다. 두 페이지의 전용 요청·query는 각 페이지 안에 남는다.
3. 목록·상세 query와 취소 mutation은 `order`의 `index.ts`가 공개한 key 정의를 함께 사용한다. 목록·상세 및 조회 조건에 따라 key 값은 구분한다.
4. 취소를 시작하는 UI와 확인창이 취소 대상·상태를 공유하므로, 공통 상위인 각 페이지에서 feature가 공개한 `useCancelOrder`를 한 번 호출한다. 반환된 상태와 핸들러를 취소 시작 UI와 공개 UI인 `CancelOrderDialog`에 필요한 만큼 전달한다. 각 페이지의 취소 상태는 독립적이다.
5. `useCancelOrder`는 feature `api/`의 mutation 훅을 호출한다. mutation 훅은 취소 성공 시 공유 key 정의를 사용해 영향받는 목록·상세 캐시를 갱신한다.
6. 성공 후 확인창 닫기와 취소 대상 초기화는 `useCancelOrder`에서 처리한다. 이 예시에서는 실패 시 확인창과 취소 대상을 유지하고, mutation의 오류 상태를 모델 훅을 통해 UI에 전달해 표시한다.
7. `app/`은 `session`이 공개한 `SessionProvider`를 연결한다. 세션이 필요한 모델 훅은 공개된 `useSession`을 사용한다.

## 배치 근거

- `cancel-order`는 두 화면이 같은 취소 행동과 처리 규칙을 공유하므로 feature다.
- 이 예시에서 `order`는 실제 공유 타입과 key만 소유한다. key를 공유하기 위해 페이지 전용 요청까지 옮기지 않는다.
- 취소가 상세 한 곳에서만 필요하면 취소 UI·모델·요청·mutation도 상세 페이지에 둔다.
- 이 예시에서는 페이지가 책임별 훅을 직접 호출하고 필요한 값을 전달한다. 별도로 분리할 조정 로직이 없어 `useOrdersPage`를 추가하지 않는다.
