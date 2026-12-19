# Docker Compose 외부 시스템 시뮬레이션 설계

일반 실행은 예제 구성 하나를 사용한다. 저장소 루트에서 `docker compose up --build --wait`으로 기동하고 `docker compose down`으로 종료한다. 이전 컨테이너가 남아 있으면 [복구 절차](Operations)를 따른다. [기본 실습과 고정 데모](User-Guide) · [로그와 복구](Operations)

기본 모드는 빈 볼륨에 서울과 부산 각각 20건을 등록한다. 10초마다 지점을 바꿔 모의 원본을 갱신하고 웹훅을 보낸다. 지점별로 청소 필요, 검수 필요와 입실 시각 변경, 정비 완료와 객실 배정 교환, 고장, 수리와 별도 예약 취소·보충 순으로 진행한다. 교환 시 이전 권한을 회수하고 새 객실 권한과 안내를 발급·발송한다. 같은 입실일에 재기동하면 마지막으로 저장한 단계에 이어 진행한다. 기본 실습 예약 5건과 대체 객실 1209호는 제외한다. 두 지점의 모의 원본을 현재 시각으로 조회하며 서버가 매분 당일 예약을 다시 검사한다. 서울 1207호의 고장은 이미 접수돼 있다. 격리 테스트는 기본 예제와 분리된 데이터와 가상 시계를 사용한다. demo는 고정 고장 한 건, random은 설정한 범위의 사건, chaos는 여기에 전달 지연·중복 등 장애를 더한다. 같은 demo 데이터를 다시 시작해도 고장이 반복되지 않는다.

서울 자정 이후 첫 10초 순환이나 재기동 시 기본 예제가 온전하면 당일 입실 예약을 지점별 20건씩 생성한다. 실행하지 않은 날은 건너뛴다. 이전 예약·배정·승인 이력은 보존하고 각 날짜의 객실을 별도로 생성한다. 당일 예약의 대체 후보에는 지난 객실이 섞이지 않는다. 같은 날 다시 실행해도 중복 생성하지 않으며 일부 자료가 없거나 키가 충돌하면 덮어쓰지 않는다.

서울 1318호와 부산 919호는 일반 예제에만 제공한다. 승인 후 비어 있는 원객실은 정비 순환 대상으로 남는다. 원객실에 다른 예약이 들어오면 그 객실은 건드리지 않고 별도 예제의 입실 시각 변경으로 순번을 이어 간다. 동일 배정에서 회수한 권한은 원장에 남긴다. 유효 권한이 있으면 다른 키로 중복 발급할 수 없다.

[TC-60과 TC-61 검증](https://github.com/kyhsa93/stay-ready/blob/main/tests/README.md)은 승인 선후, 수리와 재고장, 동일 배정 권한 재발급과 재점유 후 순환을 확인한다.

가상 숙박 시설에서 예약 변경이나 객실 고장이 발생하면 모의 서비스가 웹훅을 보낸다. 운영자는 화면에서 긴급 예약을 찾아 객실 변경을 승인하고, 서버가 권한과 안내를 처리하는 과정을 확인한다.

> [실행 가이드](https://github.com/kyhsa93/stay-ready/blob/main/README.md)와 [테스트별 원장·화면 대조 결과](https://github.com/kyhsa93/stay-ready/blob/main/tests/README.md#모드별-모의-원본과-화면-대조-339)를 함께 본다. 모든 입력은 가상 데이터다.

## 격리 테스트

일반 예제는 상시 서비스 5개만 실행한다. 테스트 환경의 configure, seed, simulator, event-generator는 프로젝트별 빌드 이미지 한 개를 공유한다. 테스트 전용 볼륨에 모드별 DB와 가상 시계 기준을 보존한다.

고정 고장·무작위 사건·장애 주입 검사는 별도 프로젝트에서 [테스트 전용 구성](https://github.com/kyhsa93/stay-ready/blob/main/tests/compose.simulation.yaml)을 추가한다. 고정 데모는 [사용법](User-Guide)을 따른다. 무작위 검사는 아래와 같이 실행한다. 장애 주입 검사는 새 프로젝트에 SIM_MODE=chaos와 해당 장애 설정을 사용한다.

```sh
export SIM_MODE=random FRONTEND_PORT=0 BACKEND_PORT=0
project=sr-test-$(date +%s)
sh tools/simulation.sh "$project" up
sh tools/simulation.sh "$project" logs event-generator
sh tools/simulation.sh "$project" down
```

테스트는 Compose v2.24.4 이상에서 일반 프로젝트와 다른 `sr-` 이름으로 실행한다. 스크립트의 up은 컨테이너를 재생성하며 데이터 볼륨을 보존한다. 일반 down을 잘못 사용했다면 같은 프로젝트로 스크립트의 down과 up을 차례로 실행한다. random·chaos에서는 프로세스 재시작마다 새 실행 ID와 한도를 적용한다. 진행 순번과 남은 한도를 유지하려면 재시작 대신 일시정지와 재개를 사용한다. 설정한 지점 수만큼 시드하며 운영자에게는 존재하는 지점 중 p1과 p2만 표시한다.

## 실행 구조

```mermaid
flowchart LR
    UI[Next.js] -->|운영 API| B[Spring Boot]
    G[event-generator · 격리 테스트 전용] -->|사건 요청| S[simulator]
    S -->|발신자별 웹훅| B
    B -->|원본 조회와 작업 요청| S
    S -->|모의 원본과 Outbox| D[(MySQL)]
    B -->|수신 기록과 준비 상태| D
```

- **simulator**는 기존 Python 프로세스에서 PMS·정비·출입·메시지 API를 각각 제공한다. 업무 데이터와 모의 원본은 소유 주체별로 구분한다.
- **event-generator**는 demo·random·chaos에서만 실행하며 사건의 시점과 대상만 결정한다. 운영자 대신 승인하거나 백엔드 테이블을 직접 수정하지 않는다.
- **테스트 기동 순서**는 MySQL 준비 → 스키마·가상 데이터 초기화 → 모의 API와 서버 준비 확인 → 생성기 시작이다. 실패한 초기화 위에서 사건을 생성하지 않는다.
- **통신 범위**는 로컬 모의 환경으로 제한한다. 기존 127.0.0.1 전용 E2E 경로를 유지하고 Compose에서는 지정한 내부 서비스명과 포트만 허용한다. DB와 제어 API는 호스트에 공개하지 않는다. 발신자별 모의 자격과 운영자 자격을 분리한다.

## 어떤 사건을 보낼 수 있나

| 발신자 | 웹훅 경로 | 이벤트와 발생 조건 |
|---|---|---|
| PMS | `/api/v1/webhooks/pms` | 예약 수정·취소·배정 변경이 확정되면 `ReservationChanged`, `ReservationCancelled`, `AssignmentChanged` |
| 정비 | `/api/v1/webhooks/housekeeping` | 청소·검수·사용 가능 상태가 바뀌면 `RoomConditionChanged` |
| 출입 | `/api/v1/webhooks/access` | 모의 권한 발급·회수 결과에 따라 `AccessGrantPrepared`, `AccessGrantRevoked` |
| 메시지 | `/api/v1/webhooks/messaging` | 해당 안내 작업의 모의 발송이 확인되면 `GuestNoticeDispatched` |

**무작위로 선택하는 대상은 실제로 가능한 상태 변화다.** 예를 들어 이미 취소된 예약에 새 권한을 발급하거나 발송 요청이 없는 예약에 성공 이벤트를 만들지 않는다.

### 1203호 고장 한 건을 추적하는 방법

1. 가상 지점 p1에서 당일 16시 입실 예약 A가 1203호 안내를 받은 상태로 시작한다. 1205호는 숙박 기간 내내 사용 가능한 동일 등급의 후보로 준비한다.
2. 생성기가 정비 서비스에 1203호의 `outOfService=true` 변경을 요청한다. 정비 서비스는 원본과 `event_outbox`를 한 트랜잭션에 저장한다. 롤백되면 웹훅도 없어야 한다.
3. 커밋 후 정비 서비스가 웹훅을 보낸다. 서버는 발신자와 이벤트 ID로 수신을 식별하고 원본을 다시 읽는다. 재전송에는 같은 ID를 사용한다.
4. 화면에서 긴급·미준비로 바뀐 A를 확인한다. 승인 전 PMS 배정 변경은 0건이어야 한다. 운영자가 1205호를 승인하면 서버가 변경을 요청한다.
5. 배정 변경과 이전 권한 회수가 확인되면 새 권한을 준비하고 안내를 발송한다. 회수가 미확인이면 새 안내는 0건이다. 정상 완료 시 신규 안내 1건과 최종 준비 완료를 대조한다.

## 무작위 실행과 재현

[설정 한도](https://github.com/kyhsa93/stay-ready/blob/main/docs/design.md#설정과-상한)와 [장애 및 초기화 안내](https://github.com/kyhsa93/stay-ready/blob/main/simulator/compose.md)를 확인한다.

| 설정 | 예시 | 의미 |
|---|---|---|
| `SIM_SEED` | `stayready` | 사건 선택에 사용할 난수 시드 |
| `SIM_PROPERTY_COUNT`, `SIM_ROOM_COUNT`, `SIM_RESERVATION_COUNT` | 3, 100, 80 | 가상 데이터 규모 |
| `EVENT_INTERVAL_MIN_SECONDS`, `EVENT_INTERVAL_MAX_SECONDS` | 3, 15 | 사건 사이 대기 범위 |
| `EVENT_MAX_COUNT` | 100 | 한 실행의 사건 생성 상한 |
| `WEBHOOK_DUPLICATE_PROBABILITY`, `WEBHOOK_DELAY_PROBABILITY` | 0.05, 0.10 | chaos에서만 적용할 중복·지연 확률 |

- 시작 전에 데이터 규모, 시간 간격, 확률 범위와 전송량 상한을 검증한다. 유효한 대상이 없으면 대기하고 전달 적체 시 생성을 늦춘다.
- 생성기 시간만 흐르면 서버 검사나 발송 재시도가 멈출 수 있다. 모의 원본의 시각, 전달 타이머와 서버의 업무 시계를 같은 기준으로 진행한다.
- 재현 시 초기 데이터 버전, 시드, 설정, 시작 시각과 운영자 입력을 함께 고정한다. 생성 계획의 순서를 먼저 비교하고 네트워크 도착 순서와 처리 결과는 별도로 기록한다.
- 로그에서는 실행 ID → 사건 순번 → 발신자·이벤트 ID → 원본 버전 → 수신·처리 결과를 추적한다. 생성 건수, HTTP 시도 횟수, 실제 안내 발송 건수를 분리한다. 인증값과 요청 원문은 기록하지 않는다.

## 장애 검증 기준

| 주입 상황 | 확인할 결과 |
|---|---|
| 동일 웹훅 중복 전달 | 전달 시도가 늘어도 같은 작업의 실제 효과는 한 번이다. |
| 지연·역순 도착 | 취소나 최신 배정이 과거 이벤트로 되돌아가지 않는다. |
| 안내 성공 직후 응답 유실 | 서버가 작업 결과와 발송 이력을 대조하고 중복 발송하지 않는다. |
| 승인 직전 후보 선점 | 기존 후보 승인을 막고 최신 후보를 다시 제시한다. |
| 일시·영구 실패 | 일시 실패만 정책 범위에서 재시도하고 영구 실패는 사유를 남긴다. |

## 작업 순서와 범위

[Next.js 실행 #325](https://github.com/kyhsa93/stay-ready/issues/325), [화면 동기화 #296](https://github.com/kyhsa93/stay-ready/issues/296), [전체 통합 #299](https://github.com/kyhsa93/stay-ready/issues/299), [브라우저 E2E #300](https://github.com/kyhsa93/stay-ready/issues/300)과 연계한다. 아래 선행 열은 시뮬레이션 이슈 간 의존 관계다.

| 이슈 | 우선순위 | 작업 | 선행 |
|---|---|---|---|
| [#328](https://github.com/kyhsa93/stay-ready/issues/328) | P0 | 시뮬레이션 모드와 사건 생성·재현 계약 정의 | 없음 |
| [#329](https://github.com/kyhsa93/stay-ready/issues/329) | P0 | Compose 시뮬레이션 구현 전 인수 테스트 구축 | #328 |
| [#330](https://github.com/kyhsa93/stay-ready/issues/330) | P0 | 모의 서비스 4종 컨테이너화와 내부 통신 경계 구현 | #329 |
| [#331](https://github.com/kyhsa93/stay-ready/issues/331) | P0 | MySQL 초기화와 가상 숙박 데이터 시드 구성 | #329 |
| [#332](https://github.com/kyhsa93/stay-ready/issues/332) | P0 | Compose 프로필과 서버·모의 서비스 기동 및 시계 동기화 | #330, #331 |
| [#333](https://github.com/kyhsa93/stay-ready/issues/333) | P0 | 모의 원본 변경과 웹훅 발행의 일관성 보장 | #330, #331 |
| [#334](https://github.com/kyhsa93/stay-ready/issues/334) | P0 | 시드 기반 무작위 사건 생성기와 전송량 제한 구현 | #332, #333 |
| [#335](https://github.com/kyhsa93/stay-ready/issues/335) | P0 | 외부 사건 발생 시 운영 화면 자동 갱신 | #329 |
| [#336](https://github.com/kyhsa93/stay-ready/issues/336) | P1 | 1203호 고장부터 1205호 안내까지 고정 데모 제공 | #332, #333 |
| [#337](https://github.com/kyhsa93/stay-ready/issues/337) | P1 | 웹훅 중복·지연·역순과 응답 유실 장애 주입 | #334 |
| [#338](https://github.com/kyhsa93/stay-ready/issues/338) | P1 | 시뮬레이션 사건 추적과 실행 요약 제공 | #334 |
| [#339](https://github.com/kyhsa93/stay-ready/issues/339) | P1 | 무작위 시뮬레이션 통합 검증과 실행 가이드 작성 | #334, #335, #336, #337, #338 |
| [#340](https://github.com/kyhsa93/stay-ready/issues/340) | P2 | 시뮬레이션 일시정지·재개·격리 초기화 도구 제공 | #334 |

관련 문서 · [운영 화면](UI-UX-Design) · [FE 아키텍처](Frontend-Architecture) · [서버 아키텍처](Server-Architecture) · [이벤트 계약](Domain-Events) · [서비스 간 E2E](E2E-Service-API)
