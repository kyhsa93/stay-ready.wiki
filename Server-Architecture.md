# 서버 코드 아키텍처

StayReady 서버는 Kotlin과 Spring Boot로 만든 단일 애플리케이션이다. 하나의 Gradle 모듈 안에서 업무별로 패키지를 나누고 MySQL에 상태를 저장한다. PMS·정비·출입·메시지 시스템은 모의 HTTP API로 연결한다.

**객실 변경 승인이 성공해도 새 객실 배정은 아직 진행 중일 수 있다.** 서버는 승인과 배정 변경 작업을 저장한 뒤 응답한다. 이후 워커가 외부 시스템의 처리 결과를 확인하고, 준비 상태를 다시 검사한다. 이 경계를 기준으로 코드를 따라가면 승인 이후 어디에서 처리가 멈췄는지 알 수 있다.

기준 소스는 [검토 시점 0875b8c](https://github.com/kyhsa93/stay-ready/tree/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready)이다. 아래 패키지 링크는 모두 이 시점의 `backend/src/main/kotlin/stayready`를 가리킨다.

## 업무별 코드 위치

| 패키지 | 담당하는 결정과 데이터 | 먼저 읽을 코드 |
| --- | --- | --- |
| [delivery](https://github.com/kyhsa93/stay-ready/tree/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/delivery) | 웹훅 중복·충돌 판정, 발행 대기와 구독자별 처리 기록 | `WebhookReceipt`, `JdbcEventStore` |
| [readiness](https://github.com/kyhsa93/stay-ready/tree/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/readiness) | 예약·배정·정비·출입·안내의 관측 결과, 준비 판정과 문제 추적 | `ReadinessCase`, `ReadinessPolicy`, `ExecuteCheckCommandHandler` |
| [change](https://github.com/kyhsa93/stay-ready/tree/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/change) | 대체 객실 후보, 운영자 승인, 배정 변경부터 최종 확인까지의 상태 | `CandidatePolicy`, `RoomChange`, `ApproveRoomCommandHandler` |
| [dispatch](https://github.com/kyhsa93/stay-ready/tree/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/dispatch) | 외부 작업의 접수·시도·결과 기록과 재시도 시점 | `Operation`, `RecoveryPolicy`, `ExecuteOperationCommandHandler` |
| [reporting](https://github.com/kyhsa93/stay-ready/tree/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/reporting) | 운영 화면 조회 진입점, 예약 이력과 평가 지표, 백그라운드 작업 조율 | `ArrivalDetailController`, `HistoryProjection`, `WorkflowWorker` |

[shared](https://github.com/kyhsa93/stay-ready/tree/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/shared)는 메시지 전달(`cqrs`), 트랜잭션 계약과 DB 구성(`transaction`, `persistence`), 접근 범위(`security`), 시계(`clock`), 모의 API 통신과 원본 조회(`http`, `integration`), 영업일 계산과 예약 잠금(`arrival`)을 제공한다. 준비 완료나 승인 가능 여부는 해당 업무 패키지에서 결정한다.

## 패키지 안의 의존 방향

```text
interfaces ──▶ application ──▶ domain
                    ▲             ▲
                    └─ infrastructure ─┘
```

화살표는 코드가 참조하는 방향이다. 런타임에는 Spring이 인터페이스에 구현체를 주입한다. 객실 변경 승인을 예로 들면 다음과 같다.

| 계층 | 역할 | 구현 예 |
| --- | --- | --- |
| interfaces | HTTP 입력을 검증하고 명령 결과를 상태 코드와 응답으로 변환한다. | [ApprovalController](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/change/interfaces/ApprovalController.kt) |
| application | 최신 근거 수집, 잠금, 도메인 호출, 저장과 후속 작업 등록을 조율한다. | [ApproveRoomCommandHandler](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/change/application/command/ApproveRoomCommandHandler.kt) |
| domain | 프레임워크와 독립적으로 승인 가능 여부와 상태 전이를 결정하고 저장소 계약을 정의한다. | [RoomChange](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/change/domain/RoomChange.kt), `RoomChangeRepository` |
| infrastructure | 저장소와 조회 포트를 구현하고 SQL·외부 통신을 처리한다. | [RoomChangeRepositoryImpl](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/change/infrastructure/persistence/RoomChangeRepositoryImpl.kt)은 JPA로 저장하고 `JdbcApprovalState`는 JDBC로 승인 대상을 읽는다. |

### 조회와 쓰기는 어떻게 나뉘나

[동기 메시지 버스](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/shared/cqrs/infrastructure/SynchronousBuses.kt)는 명령과 조회를 각각 한 처리기에 전달한다. 이벤트는 등록된 여러 처리기를 순서대로 호출할 수 있다. 세 버스 모두 호출한 스레드에서 실행된다.

예를 들어 `GET /api/v1/properties/{propertyId}/arrivals/{reservationId}`는 `reporting`의 [ArrivalDetailController](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/reporting/interfaces/ArrivalDetailController.kt)에서 시작한다. `QueryBus`가 `GetArrivalQuery`를 **readiness**의 [GetArrivalQueryHandler](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/readiness/application/query/GetArrivalQueryHandler.kt)에 전달한다. 처리기는 지점 접근 범위를 확인하고 `ArrivalReadPort`로 상세 데이터를 읽는다. 조회 결과를 수정할 때는 컨트롤러에서 전달하는 조회 타입으로 처리기를 찾으면 된다.

## 1203호 고장부터 1205호 안내까지

### 1. 고장을 접수하고 준비 상태를 다시 판정한다

[ReceiveWebhookCommandHandler](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/delivery/application/command/ReceiveWebhookCommandHandler.kt)는 발신자와 이벤트 ID로 기존 수신 기록을 찾는다. 지점·이벤트 종류·본문까지 같으면 `REPLAY`, 같은 키에 다른 내용이 오면 `CONFLICT`로 판정한다. 웹훅 접수 시점과 검사 완료 시점은 다르다.

[WorkflowScheduler](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/reporting/infrastructure/WorkflowScheduler.kt)가 [WorkflowWorker](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/reporting/application/worker/WorkflowWorker.kt)를 주기적으로 호출한다. 워커는 웹훅 전달, 검사, 후보 갱신, 외부 작업 등을 가상 스레드에서 병행한다. 작업 목록의 순서만으로 완료 순서를 보장할 수 없으므로 각 단계는 저장된 상태와 근거를 확인한다.

[JdbcEventStore](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/delivery/infrastructure/JdbcEventStore.kt)는 내부 발행 대기 건을 `event_outbox`에서 `event_inbox`로 전달하고, 구독자별 처리 여부를 `subscriber_receipt`에 남긴다. 이벤트가 접수됐는데 화면이 바뀌지 않으면 해당 구독자의 처리 기록과 후속 검사 결과를 차례로 확인한다.

### 2. 대체 객실을 제안하고 승인을 저장한다

배정 문제가 확인되면 `AssignmentProblemWorker`와 `ProposalRefreshWorker`가 변경 건과 후보를 처리한다. [CandidatePolicy](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/change/domain/CandidatePolicy.kt)에서 숙박 기간과 객실 조건에 따른 후보 선정 규칙을 확인할 수 있다.

`PUT /api/v1/properties/{propertyId}/room-changes/{changeId}/proposals/{proposalId}/approval` 요청은 다음 순서로 처리된다.

1. `ApprovalController`가 지점 접근 권한과 `expectedReservationVersion`을 확인하고 `ApproveRoomCommand`를 전달한다.
2. 처리기는 기존 승인 여부를 확인한 뒤 최신 예약과 후보 근거를 수집한다. 외부 조회를 먼저 끝내 예약 행의 잠금 시간을 줄인다.
3. [JdbcArrivalLock](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/shared/arrival/infrastructure/JdbcArrivalLock.kt)이 쓰기 트랜잭션에서 지점 ID와 예약 ID로 `arrival` 행을 찾아 `SELECT … FOR UPDATE`로 잠근다. 처리기는 대상과 기존 승인을 다시 읽고 `RoomChange.approve`에 판단을 맡긴다.
4. 승인되면 변경 건을 저장하고 `OperationLedger.schedule`로 `assignment-change` 작업을 등록한다. 이 잠금은 해당 예약 행에 적용되므로 다른 예약의 1205호 선점 여부는 PMS의 변경 결과까지 확인해야 한다.

최초 승인은 **201**, 같은 제안과 버전의 승인 재요청은 **200**이다. 승인 거절 중 근거가 불확실한 경우는 **503**, 버전 충돌 등은 **409**다. 응답의 `changeHref`에서 후속 진행 상태를 조회할 수 있다.

### 3. 외부 처리 결과를 확인하고 재검사한다

[ExecuteOperationCommandHandler](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/dispatch/application/command/ExecuteOperationCommandHandler.kt)는 실행할 작업을 확보하고 `CommandGateway`로 요청을 제출하거나 기존 결과를 조회한다. 배정 변경과 이전 권한 회수가 확인되면 새 출입 권한 준비와 안내 발송을 진행한다. `AccessPreparationWorker`, `ChangeNoticeWorker`, `FinalCheckWorker`에서 각 단계의 진입 조건을 추적할 수 있다.

| 관측된 상황 | 서버의 처리 |
| --- | --- |
| 제출 응답 유실 | `unknown`으로 기록하고 작업 키로 결과를 조회한다. 최초 요청 미접수 또는 직전 시도의 재시도 가능한 실패가 확인되면 실행 조건을 다시 검사해 재제출한다. |
| 일시적 실패 | [RecoveryPolicy](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/dispatch/domain/RecoveryPolicy.kt)는 시도 번호 0·1·2에 각각 10·30·60초의 대기 시간을 적용한다. 이후에는 해당 상태에서 자동 재시도를 예약하지 않는다. |
| 고객 안내 기록 불일치 | 작업 키·객실·배정 버전과 발송 결과를 대조한다. 기록이 충돌하면 `notice-conflict`로 남기고 성공 처리를 보류한다. |

최종 준비 판정은 [ReadinessPolicy](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/readiness/domain/ReadinessPolicy.kt)에서 확인한다. 새 안내가 성공했더라도 예약·배정·정비·출입·안내 다섯 조건이 모두 충족돼야 준비 완료다.

## 변경 후 검증

저장소 루트에서 JDK 21 환경으로 실행한다.

```sh
(cd backend && ./gradlew test)
bash tools/architecture/check.sh
```

[서버 테스트](https://github.com/kyhsa93/stay-ready/tree/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/test/kotlin/stayready) 중 메시지 등록은 `BusTests`, 승인 경합은 `ApprovalTests`, 외부 응답 유실은 `OperationExecutorTests`, 수신·전달은 `EventStoreTests`부터 살펴본다. [계층 검사 기준](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/docs/architecture-checks.md)은 패키지 위치와 허용 의존성을 설명한다.

관련 문서 · [도메인 모델](Domain-Model) · [이벤트](Domain-Events) · [REST API](REST-API) · [DB 구조](Database-DDL) · [서비스 간 E2E](E2E-Service-API)

## 가상 스레드와 종료 처리

[HTTP 실행 모드 검사](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/tests/kotlin/MvcVirtualThreadTests.kt)와 [워크플로 실행기](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/reporting/infrastructure/VirtualWorkflowTasks.kt)를 구분한다. 실행기는 작업마다 가상 스레드를 사용하며 종료 시 새 작업 인계를 막는다. 진행 중인 작업은 `WORKFLOW_SHUTDOWN_GRACE_MS` 동안 기다린 뒤 인터럽트를 요청한다. 기본값은 3,000ms, 범위는 0~30,000ms다. 외부 접수 직후 종료되면 재기동 후 처리 이력을 먼저 조회해 중복 안내를 방지한다. [성능 및 재시작 검증](Performance)
