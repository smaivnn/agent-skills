# 플랫폼과 좌표 관리 예시

지원 OS 범위에 따른 구현 배치와 공유 좌표 규칙의 소유권을 보여주는 설계 예시다. 처음 두 사례는 같은 파일 도구를 복수 OS와 단일 OS 조건에서 비교하고, 마지막 사례는 여러 행동이 좌표 계산과 창 제어를 공유하는 경우를 다룬다.

## Windows와 macOS를 함께 지원하는 파일 도구

가정: UI에서 선택한 로컬 파일 하나를 기본 앱으로 열거나 파일 관리자에서 그 위치를 표시한다. 각 요청의 성공·실패를 돌려받으며, 두 OS에서 같은 제품 조건과 처리 순서를 사용한다.

crate 전체가 파일 도구라는 하나의 기능 영역이므로 별도의 영역 폴더 없이 `src/features/`부터 시작한다. UI 등록이 짧은 초기화 작업이면 `main.rs`에서 처리하고, 별도 조립 폴더는 만들지 않는다.

```text
src/
├── main.rs                      # 앱 초기화, UI 호출 등록, 루트 모듈 선언
└── features/
    ├── mod.rs                   # 행동 모듈 선언과 등록에 필요한 항목 재공개
    ├── open_file/               # 선택 파일을 기본 앱으로 여는 행동
    │   ├── mod.rs               # cfg로 OS 선택, 실행 함수·진입점 공개 범위
    │   ├── command.rs           # UI 입력을 Rust 경로로 변환하고 응답 변환
    │   ├── execute.rs           # 열기 조건 확인, OS 요청, 행동 결과·오류
    │   ├── windows/
    │   │   └── mod.rs           # Windows 열기 흐름·OS 규칙·오류 변환
    │   └── macos/
    │       └── mod.rs           # macOS 열기 흐름·OS 규칙·오류 변환
    └── reveal_file/             # 파일 관리자에서 선택 파일의 위치 표시
        ├── mod.rs               # cfg로 OS 선택, 실행 함수·진입점 공개 범위
        ├── command.rs           # UI 입력을 Rust 경로로 변환하고 응답 변환
        ├── execute.rs           # 위치 표시 조건 확인, OS 요청, 행동 결과·오류
        ├── windows/
        │   └── mod.rs           # Windows 위치 표시 흐름·OS 규칙·오류 변환
        └── macos/
            └── mod.rs           # macOS 위치 표시 흐름·OS 규칙·오류 변환
```

`open_file`과 `reveal_file`은 요청 결과와 실패 의미가 달라 각각 자신의 OS 구현을 소유한다. 두 행동이 함께 관리할 상태나 규칙이 없어 `resources/`는 두지 않았다.

호출은 각각 `UI → command.rs → execute.rs → 선택된 OS 모듈 → OS`로 흐른다. `command.rs`는 UI 입력·응답을 맡고, `execute.rs`는 두 OS에서 같은 조건을 확인하고 처리 순서를 관리한다. OS 전용 실행과 오류 변환은 각 OS의 `mod.rs`에 담았다. 작은 실행 계약·오류 타입은 행동의 `mod.rs` 또는 `execute.rs`에 두고, UI 전용 타입은 `command.rs`에 둔다.

각 행동의 `mod.rs`가 `cfg`로 OS를 선택하고 실행 함수와 등록 경로를 공개한다. 소비자는 이 공개 API를 통해 호출한다.

구체적인 변경 범위는 다음과 같다.

1. **Windows에서 파일 위치를 표시하는 방식을 수정한다.** `reveal_file/windows/mod.rs`와 인접 테스트를 수정한다. 공개 입력·결과가 그대로라면 변경은 이 OS 구현에 머문다.
2. **기본 앱으로 열 수 있는 파일 확장자 규칙을 추가한다.** `open_file/execute.rs`에 조건과 오류를 추가하고, `open_file/command.rs`에서 새 오류를 UI 응답으로 변환한다. 규칙이 커지면 같은 행동 안의 `policy.rs`로 분리한다.

## 단일 OS 파일 도구

가정: macOS 전용 앱에서 선택한 파일 하나를 기본 앱으로 열거나 파일 관리자에서 그 위치를 표시한다. crate 전체가 이 파일 도구를 맡는다. 저장 기능은 없고, 각 행동의 OS와 무관한 조건 확인과 결과 처리는 작다.

```text
src/
├── main.rs                   # 앱 초기화, UI 호출 등록, 루트 모듈 선언
└── features/
    ├── mod.rs                # 행동 모듈 선언과 필요한 항목 재공개
    ├── open_file/
    │   ├── mod.rs            # 작은 실행 흐름·계약, cfg로 macOS 선택
    │   ├── command.rs        # UI 입력 변환, 실행 호출, 응답 변환
    │   └── macos/
    │       └── mod.rs        # macOS 열기 흐름·OS 규칙·오류 변환
    └── reveal_file/
        ├── mod.rs            # 작은 실행 흐름·계약, cfg로 macOS 선택
        ├── command.rs        # UI 입력 변환, 실행 호출, 응답 변환
        └── macos/
            └── mod.rs        # macOS 위치 표시 흐름·OS 규칙·오류 변환
```

`open_file`은 기본 앱으로 열기를, `reveal_file`은 위치 표시를 소유한다. 호출은 `UI → command.rs → 행동의 실행 함수 → macos 모듈 → OS`로 흐른다. OS와 무관한 조건 확인·결과 처리와 작은 계약은 행동의 `mod.rs`에, macOS 전용 실행과 오류 변환은 바로 아래 `macos/mod.rs`에 담았다.

Windows 전용 앱도 같은 구조에서 `macos/` 대신 각 행동 바로 아래 `windows/`를 사용한다. 부모인 행동의 `mod.rs`가 지원 OS를 선택한다. 두 경우 모두 실제 지원하는 OS 폴더만 둔다.

기본 앱으로 열 수 없는 경우를 UI에서 구별해야 한다면 `open_file/mod.rs`의 오류 계약, `open_file/macos/mod.rs`의 OS 오류 변환과 테스트, `open_file/command.rs`의 응답 변환을 수정한다. 이 변경은 열기 행동 안에서 이루어진다.

## 좌표와 다중 모니터를 다루는 창 배치

### 요구와 가정

Windows와 macOS에서 동작하는 데스크톱 편집기에 두 행동이 있다. 사용자는 창을 지정 모니터 중앙으로 이동하거나 화면 밖 창을 보이는 영역으로 복원한다. 이 책임은 `window_placement` 영역이 소유한다.

배치 기준은 창의 외곽 경계와 모니터의 작업 영역이다. 작은 창은 전체가, 작업 영역보다 큰 창은 상단 조작 영역이 보이게 한다. 복원할 때 이미 충분히 보이는 창은 그대로 두고, 나머지는 가장 가까운 작업 영역으로 옮긴다. 창 크기는 바꾸지 않으며 모니터 구성은 요청마다 읽는다.

### 관련 구조

```text
src/
├── main.rs                            # 앱 시작
├── app/
│   └── mod.rs                         # UI 연결·OS 자원 조립
└── window_placement/
    ├── mod.rs                         # 두 행동과 호출에 필요한 타입 공개
    ├── features/
    │   ├── center_window/
    │   │   ├── mod.rs                 # 실행 함수·입력·결과 재공개
    │   │   ├── command.rs             # UI 입력과 결과 변환
    │   │   ├── execute.rs             # 조회 → 계산 → 이동 순서
    │   │   └── policy.rs              # 지정 작업 영역에 중앙 배치
    │   └── restore_window/
    │       ├── mod.rs                 # 실행 함수·입력·결과 재공개
    │       ├── command.rs             # UI 입력과 결과 변환
    │       ├── execute.rs             # 조회 → 필요 판단 → 계산 → 이동
    │       └── policy.rs              # 복원 대상 모니터 선택·가시 영역 확보
    └── resources/
        ├── geometry/
        │   ├── mod.rs                 # 영역 내부용 순수 좌표 API
        │   ├── model.rs               # 좌표계·단위·사각형·유효 배율
        │   ├── conversion.rs          # 단위 변환·반올림·범위 검사
        │   └── visibility.rs          # 창 크기에 따라 확보할 공통 가시 영역
        └── window_system/
            ├── mod.rs                 # cfg로 OS 선택, 스냅샷 조회·창 이동 API
            ├── model.rs               # 창·모니터 식별자, 관측값·연동 오류
            ├── windows/
            │   └── mod.rs             # Windows 조회·이동 흐름, 좌표 해석·OS 호출
            └── macos/
                └── mod.rs             # macOS 조회·이동 흐름, 좌표 해석·OS 호출
```

트리에서는 선언만 하는 `features/mod.rs`와 `resources/mod.rs`를 생략했다. `window_system/mod.rs`가 `cfg`로 OS를 선택하고 조회·이동 API를 제공한다.

### 소유권과 호출 흐름

`geometry`는 두 행동이 함께 사용하는 좌표 계약과 순수 변환을 소유한다. 계약에는 논리·물리 단위, 모니터 로컬·데스크톱 기준계, 위치·크기의 구별을 포함한다. 변환은 해당 모니터의 배율과 기준계 정보를 사용한다.

OS의 원점·축·작업 영역·창 경계를 이 계약으로 해석하는 일은 `window_system/windows/`와 `window_system/macos/`가 맡는다. 순수 계산과 OS 연동은 변경 이유가 달라 두 자원으로 나눴다. `window_system`도 필요한 순수 변환은 `geometry`를 호출해 사용한다.

중앙 좌표 계산은 `center_window/policy.rs`, 복원 여부와 대상 모니터 선택은 `restore_window/policy.rs`에 둔다. 복원 대상의 거리와 동률 처리도 복원 행동이 소유한다. 두 행동이 함께 지킬 ‘작은 창은 전체, 큰 창은 상단 조작 영역을 노출한다’는 규칙은 `geometry/visibility.rs`가 소유하며, 두 정책에서 이 규칙을 호출한다.

두 행동의 흐름은 다음과 같다.

1. UI 입력 → 영역의 공개 진입점 → 해당 행동의 일반 Rust 실행 함수.
2. 실행 함수 → `window_system` 공개 API → OS 구현에서 현재 창과 모니터 정보를 읽고 내부 좌표 계약으로 정규화.
3. 실행 함수 → 행동 전용 정책 → `geometry` 공개 API로 필요한 단위 변환·검증 → 목표 배치값 반환.
4. 실행 함수 → `window_system` 공개 API → OS 구현이 목표값을 네이티브 계약으로 변환하여 이동 요청 → 결과 반환.

조회와 이동 사이에 모니터가 사라지거나 창이 닫힐 수 있다. `window_system`은 조회 실패와 이동 실패, 이동 요청 수락과 위치 확인 완료를 구별해 반환한다. 행동은 이를 사용자 요청의 결과로 해석한다. 이동 후 배율 변화로 재관측·보정이 필요하면 그 흐름과 재시도 한도를 정한다. OS 전용 보정은 해당 OS 폴더에, 두 OS에서 같은 보정은 자원 루트에 둔다.

### 규칙·구현 변경의 작업 범위

| 변경 | 주된 수정 위치 | 함께 확인할 경계 |
| --- | --- | --- |
| 배율 변환 규칙 수정 | `resources/geometry/conversion.rs`, 불변 조건이 바뀌면 `model.rs` | 두 행동이 같은 변환을 사용하는지 확인한다. 음수 위치 보존, 서로 다른 모니터 배율·기준계, 반올림 경계, 유한한 양수 배율, 표현 범위를 검증한다. |
| Windows 창 이동 구현 수정 | `resources/window_system/windows/mod.rs`와 인접 테스트 | 네이티브 단위·축·창 경계 해석, 이동 오류와 결과 확인을 Windows 환경에서 검증한다. 내부 좌표 계약이 유지되면 변경은 Windows 구현에 머문다. |

OS가 보고하는 배율을 잘못 해석했다면 해당 OS 폴더에서 고친다. 공유 변환 계약이 바뀌었다면 `geometry`와 필요한 소비자까지 함께 수정한다.
