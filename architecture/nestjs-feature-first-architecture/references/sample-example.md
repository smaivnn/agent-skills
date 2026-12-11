# Sample 모듈 예시

독립 UseCase, 자원, DI와 조회 경계를 함께 배치할 때 참고한다. `sample`과 `item`은 배치 설명을 위한 이름이며 실제 적용할 때는 해당 업무 이름을 사용한다.

## 요구와 가정

- 항목 수정과 단건 항목 조회는 호출자가 독립적으로 요청하는 결과다.
- HTTP와 메시지 진입점이 같은 수정 정책을 실행한다.
- 두 기능은 같은 항목 상태와 저장·조회 책임을 사용한다.
- 항목 수정은 소유권과 현재 상태를 확인하고 동시 변경에도 수정 가능 조건을 보호해야 한다.
- 이 예시의 수정은 DB 상태만 변경한다. 외부 API 호출이나 알림 전달은 요구하지 않는다.

## 관련 구조

```text
src/modules/sample/
├── sample.module.ts
├── features/
│   ├── update-item/
│   │   ├── update-item.controller.ts
│   │   ├── update-item.consumer.ts
│   │   ├── update-item.use-case.ts
│   │   └── update-item.use-case.spec.ts
│   └── get-item/
│       ├── get-item.controller.ts
│       └── get-item.use-case.ts
└── resources/
    └── item/
        ├── item.ts
        ├── item.repository.ts
        └── item.spec.ts
```

## 소유권과 호출 흐름

| 위치 | 이 예시에서 맡는 책임 |
| --- | --- |
| `update-item.controller.ts` | 작은 HTTP DTO, 런타임 입력 검증 연결, 인증 정보 전달, HTTP 성공 응답 변환 |
| `update-item.consumer.ts` | 메시지 입력 검증·인증 정보 연결·전송 결과 처리. 같은 `UpdateItemUseCase` 호출 |
| `update-item.use-case.ts` | 입력·결과 타입, 항목 조회·수정 인가·상태 변경의 실행 흐름과 원자성 범위 |
| `get-item.use-case.ts` | 조회 권한 판단, 검색 조건 결정, 반환 결과 조합 |
| `resources/item/item.ts` | 항목 상태와 허용되는 상태 전이 같은 자원 고유 불변 조건. Repository·Nest·전송 DTO를 참조하지 않음 |
| `resources/item/item.repository.ts` | 항목 저장·복원·조회 구현. 항목 가시성과 전달받은 검색 조건을 조회에 적용하고 조건부 변경을 구현 |
| `sample.module.ts` | 두 Controller, consumer, UseCase와 Repository를 각 역할에 맞게 등록하고 업무 모듈 밖의 DB 기반 모듈 연결 |

consumer의 등록 방식은 실제 전송 통합에 맞춘다. 예를 들어 메시지 decorator를 가진 Controller인지 작업 provider인지에 따라 Nest 등록 위치가 달라진다. `.consumer.ts`라는 이름만으로 등록 방식을 정하지 않는다.

수정 흐름은 진입점 → `UpdateItemUseCase.execute()` → 항목 조회·소유권 확인 → 항목 상태 전이 → Repository의 조건부 변경 → 결과 순서다. 조회 이후 다른 요청이 상태를 바꿀 수 있으므로 저장 시점에도 필요한 조건을 보장한다. 복수 저장 작업이 함께 성공해야 한다면 UseCase가 원자성 범위를 정하고 같은 로컬 트랜잭션으로 참여시킨다.

Repository는 현재 별도 교체·격리 계약이 필요하지 않으므로 구체 provider로 주입한다. 수정·조회는 공유 자원을 사용하지만 서로의 UseCase나 private 구현을 호출하지 않는다. 모듈 밖 소비 요구가 없으므로 Repository나 Entity를 공개할 필요도 없다.

## 오류 정의와 전달

`src/errors/sample.error-codes.ts`:

```typescript
import type { BusinessErrorDefinition } from '../business-error';

export const SampleErrorCodes = {
  SampleNotFound: {
    statusCode: 404,
    code: 'SAMPLE_NOT_FOUND',
    message: '샘플 항목을 찾을 수 없습니다.',
  },
} as const satisfies Record<string, BusinessErrorDefinition>;
```

`src/errors/error-codes.ts`에서 `SampleErrorCodes`를 `ErrorCodes`로 통합 공개한다. UseCase는 이 경로에서 가져와 항목이 없으면 `throw new BusinessError(ErrorCodes.SampleNotFound)`로 전달한다.

HTTP와 메시지는 같은 UseCase를 사용하고, 메시지 오류는 해당 전송 경계에서 처리한다. 파일 배치와 공통 처리 기준은 [오류와 응답](state-and-effects.md#오류와-응답)을 따른다.

## 요구가 달라질 때의 배치 판단

- **수정 기능만 남아도** 항목 상태와 고유 규칙은 `resources/item/`에 두고, 저장·조회 구현은 그 안의 `item.repository.ts`에 둔다. 수정 인가와 실행 흐름은 `features/update-item/`에 둔다.
- **기존 업무의 외부 공개:** `batch` 모듈도 같은 항목 수정을 요청하고 기존 UseCase가 입력·결과·권한·실패·트랜잭션 요구를 충족한다면 `UpdateItemUseCase`를 `features/update-item/`에 그대로 두고 공개한다. `SampleModule`은 이를 `exports`하고, `BatchModule`은 `SampleModule`을 `imports`한다. `batch`의 호출 코드는 지정된 공개 경로에서 UseCase를 가져와 생성자로 주입받으며, `BatchModule`의 `providers`에 다시 등록하지 않는다.
- **Auth 자원 기능을 재사용할 때** `sample`의 진입점에서 아직 인증되지 않은 액세스 토큰을 같은 정책과 계약으로 검증해야 하면 Auth 모듈의 공개 Resource 기능을 사용한다. 이미 Guard에서 인증했다면 확인한 사용자 정보를 UseCase에 전달하고 같은 토큰을 다시 검증하지 않는다.
- **sample 전용 확인 링크 토큰이 필요하면** 별도 용도와 만료 정책을 `sample` 모듈의 Resource에서 관리한다. 발급과 검증에는 항목 확인에 필요한 정책만 적용한다.
- **항목 집계 보고서가 생기면** `GetItemSummaryUseCase`에서 조회 권한을 판단하고 집계 조건을 결정한 뒤 `ItemRepository.getSummary()`를 호출해 반환 결과를 조합한다. 기존 `item.repository.ts`에 집계 SQL·ORM 구현을 두고 필요한 권한·테넌트·삭제 상태 조건을 적용한다.
- **다른 모듈 테이블과 JOIN:** 조회 목적과 결과의 업무 의미가 항목에 속하면 `ItemRepository`에서 JOIN을 구현한다. 동일 앱·공유 DB에서 배포와 스키마 변경을 함께 관리한다면 필요한 ORM 스키마·매핑을 참조할 수 있다. 권한·테넌트·삭제 상태 조건을 적용하고 조회 성능과 스키마 변경 영향을 확인한다. 다른 모듈의 상태 변경에는 사용하지 않는다.
- **독립 배포·스키마 호환성·DB 접근 격리가 필요한 경계:** 같은 DB 서버여도 그 경계를 넘어 직접 JOIN하지 않는다. 공개 조회 기능이나 읽기 계약을 사용한다. 상세 조건은 [공유 DB와 모듈 간 조회](state-and-effects.md#공유-db와-모듈-간-조회)를 따른다.
- **외부 API 호출 추가:** 로컬 rollback이 외부 API 호출의 효과를 되돌린다고 가정하지 않는다. 요구한 일관성과 부분 실패 후 상태에 맞춰 재시도·보상·멱등성을 결정한다. 외부 전송 유실 방지가 요구될 때만 outbox 같은 전달 보장을 검토한다.

파일 수가 아니라 변경 원인을 기준으로 평가한다. 수정 인가를 바꿀 때 두 진입점을 각각 수정하거나 항목의 불변 조건과 기본 저장 규칙을 기능마다 반복 수정해야 한다면 소유권을 다시 점검한다.
