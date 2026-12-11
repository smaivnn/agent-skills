# Agent Skills

[English](README.md) | 한국어

AI 코딩 에이전트와 함께 작업하기 위한 스킬 모음입니다.

각 스킬은 특정 작업에 필요한 지침을 제공합니다. 프로젝트와 작업 방식에 맞는 스킬을 선택해 사용하세요.

## 스킬 목록

### 아키텍처

| 스킬 | 주요 내용 |
| --- | --- |
| [React Page-first Architecture](architecture/react-page-first-architecture/SKILL.md) | 페이지 중심 소유권, 공용 모듈, UI와 모델 훅, 상태, API 호출, 캐시, Effect |
| [NestJS Feature-first Architecture](architecture/nestjs-feature-first-architecture/SKILL.md) | 업무 모듈, Feature·UseCase·Resource, 의존성 주입, 공개 API, 트랜잭션, 외부 연동 |
| [Rust Feature-first Architecture](architecture/rust-feature-first-architecture/SKILL.md) | 기능 영역, 행동과 자원, 파일 배치, 공개 API, 플랫폼별 구현 |

## 사용 방법

여러 프로젝트에서 사용할 수 있도록, 사용하는 에이전트가 지원하는
전역 스킬 디렉터리에 각 스킬 폴더를 심볼릭 링크로 연결할 수 있습니다.
각 폴더의 `SKILL.md`와 `references/` 디렉터리를 함께 유지하세요.

개별 작업에서 `SKILL.md`를 제공하고 해당 스킬을 따르도록 요청할 수도 있습니다.

예시:

> react-page-first-architecture를 적용해 주문 페이지에 필터 기능을 추가해줘.
> 기존 데이터 조회 방식을 따르고, 이 기능에 필요한 범위만 변경해줘.

> nestjs-feature-first-architecture를 기준으로 결제 취소 흐름을 리뷰해줘.
> 코드 소유권과 의존 경계를 확인하고, 각 지적에 위치와 구체적인 영향을 포함해줘.

각 스킬은 `SKILL.md`에서 시작하며, 구체적인 판단에 필요한 참조 문서로 연결됩니다.

## 아키텍처 설계 철학

작업 범위를 먼저 좁히고, 그 안에서 책임을 나눕니다.

페이지·기능·업무 단위로 관련 코드를 모아, 에이전트가 명확한 경계 안에서
동작을 이해하고 수정할 수 있도록 합니다. 그 경계 안에서는 기술의 특성에
맞게 UI, 실행 흐름, 상태, 외부 연동 등의 책임을 구분합니다.

함께 변경되는 코드를 가까이 두면 에이전트가 살펴보고 수정할 범위도
작고 명확해집니다. 작업에 공용 코드나 다른 영역의 변경이 필요한 경우에는
소유권과 의존 관계를 명시해 연결합니다.
