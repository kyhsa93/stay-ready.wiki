# 도메인 이벤트와 통합 이벤트

1203호에 고장이 접수되었다는 사실은 정비가 소유한다. 그 고장 때문에 예약 A에 객실 변경이 필요하다는 판단은 입실 준비가 소유한다. 1205호로 배정해 달라는 요청의 수신자는 PMS이고, 배정이 실제 바뀌었다는 사실을 확정하는 주체도 PMS다. 이 차이를 기준으로 이벤트와 명령의 경계를 정한다. [도메인 모델](Domain-Model) · [MVP 요구사항](MVP-Requirements)

## 애그리거트가 기록하는 도메인 이벤트

도메인 이벤트는 모델이 상태 전이를 받아들였을 때 남기는 과거형 사실이다. 자식 엔티티의 전이도 루트를 통해 기록한다. 내부 핸들러는 이를 이용해 이력을 만들거나 후속 작업을 예약한다. 통합 이벤트가 필요한 전이만 발행 어댑터가 별도 계약으로 변환한다.

| 발생 주체 | 도메인 이벤트 | 발생 조건과 사용처 |
|---|---|---|
| ReadinessCase | ReadinessAssessmentChanged | 준비 판정, 실패·미확인 사유 또는 우선순위가 달라졌다. 이전 값, 새 값, 근거 시각을 지점 현황과 예약 이력에 반영한다. 같은 판정의 재검사도 마지막 확인 시각과 검사 이력은 갱신한다. |
| ReadinessCase | AssignmentProblemDetected | 최신 배정에서 변경이 필요한 고장·중복·미배정을 새로 확인했다. 동일 문제가 지속되는 재검사는 기존 문제 ID를 유지한다. 재발은 새 문제 ID로 추적한다. |
| ReadinessCase | HousekeepingAlertBecameDue | 정비 미완료 상태가 주의 또는 긴급 단계에 진입했다. 해당 단계의 작업 키로 담당자 알림 명령을 예약한다. |
| RoomChangeCase / RoomProposal | RoomChangeProposed, RoomChangeApproved, RoomProposalInvalidated | 적격 후보 제시, 최신 근거로 운영자 승인 수락, 예약 버전 변경·후보 선점 등에 의한 제안 폐기를 각각 기록한다. 승인만으로 PMS 성공을 기록할 수 없다. 후보가 없으면 변경 건에 탐색 결과와 보류 사유를 남긴다. |
| 두 루트 / Operation | OperationOutcomeRecorded | 외부 처리 결과를 작업 키별로 기록한다. 성공, 확인된 실패, 결과 불명을 구별한다. 변경 건은 배정 성공과 이전 권한 정리(회수 대상 없음 또는 전부 회수)를 확인한 뒤에만 새 권한 준비를 예약한다. |
| 두 루트 | PendingOperationsCancelled | 최신 예약 취소를 반영하고 남아 있는 작업·재시도를 취소했다. 취소된 작업 키와 원인을 이력에 남긴다. |

승인, 권한 회수 요청, 안내 발송 요청은 지정된 수신자에게 행동을 요구하는 **명령**이다. 후보 조회와 결과 조회는 **질의**다. 운영자 승인 후 발생하는 RoomChangeApproved는 변경 컨텍스트 내부에서 PMS 명령을 만들 때 사용한다. 모든 내부 이벤트를 외부에 공개할 필요는 없다.

## 컨텍스트 간 통합 이벤트 계약

아래 이름은 이 위키에서 정의하는 v1 계약이다. 발행자는 자신이 확정한 사실을 전달하고, 구독자는 자신의 모델에서 다시 판단한다. PMS·정비·출입·안내 서비스는 StayReady의 발신자별 HTTP 웹훅으로 변경을 전달한다. 수신 어댑터는 영속 수신 후 각 구독자에게 내부 전달한다. 구독자별로 처리한 이벤트와 상태 변경을 함께 커밋한다. AssignmentProblemIdentified와 ReadinessCheckCompleted는 StayReady 내부 컨텍스트 간 계약이다. [웹훅 요청·응답](REST-API#외부-변경-통지-웹훅)

| 계약 · 발행자 | 수신자 | 본문에 필요한 정보 | 수신 시 행동 |
|---|---|---|---|
| ReservationChanged / ReservationCancelled · PMS | 입실 준비, 객실 변경 | 예약 참조, 예약 버전, 상태, 입실 시각·숙박 기간 | 당일 대상을 다시 평가한다. 변경 건은 낡은 제안을 폐기한다. 취소이면 대기 명령·재시도를 중단한다. |
| AssignmentChanged · PMS | 입실 준비, 객실 변경 | 예약 참조, 확정 예약 버전과 배정 버전, 이전·현재 객실, 적용 기간, 명령에 따른 변경이면 작업 키 | 준비 건은 현재 배정을 재평가한다. 변경 건은 자신의 작업 결과와 일치할 때만 배정 단계를 성공 처리한다. |
| RoomConditionChanged · 객실 정비 | 입실 준비, 객실 변경 | 지점·객실 ID, 정비 원본 버전, 청소·검수·고장 상태 | 현재 배정된 예약을 찾아 평가한다. 변경 건은 후보 적격성을 갱신하고 승인 시 원본을 재확인한다. |
| AccessGrantPrepared / AccessGrantRevoked · 출입 관리 | 입실 준비, 객실 변경 | 예약·객실 참조, 권한 ID, 적용 배정 버전, 관련 작업 키 | 권한 관측값을 갱신한다. 해당 변경 건의 대상·작업과 일치할 때만 준비 또는 회수를 확인한다. |
| GuestNoticeDispatched · 안내 발송 | 입실 준비, 객실 변경 | 예약·객실 참조, 배정 버전, 작업 키, 발송 기록 ID·시각 | 변경 건은 해당 발송 작업의 성공을 기록한다. 입실 준비는 최신 원본 다섯 조건을 재조회하고 아래 ReadinessCheckCompleted로 결과를 전달한다. 발송 성공만으로 준비 완료를 선언할 수 없다. |
| AssignmentProblemIdentified · 입실 준비 | 객실 변경 | 문제 ID, 예약 참조·버전, 현재 객실(미배정이면 없음), 대상 기간, 원인, 근거 시각 | AssignmentProblemDetected에서 변환한다. 현재 유효한 문제인지 확인하고 같은 문제 ID에 변경 건 하나를 연결한다. 안내된 객실의 고장이면 기존 권한 회수를 요청한다. |

별도 ‘변경 안내 완료’ 통합 이벤트 없이도 두 컨텍스트가 GuestNoticeDispatched를 각각 소비할 수 있다. 응답 유실 후 결과 조회에서 먼저 발송 성공을 확인한 경로도 같은 발송 기록 ID로 처리하고 재검증을 예약한다. 모의 서비스가 이벤트를 누락한 경우 주기 검사가 최신 원본을 다시 읽는다.

## 전달과 복구

- **식별과 계약 버전.** 공통 봉투에는 eventId, eventType, schemaVersion, producer, occurredAt, 지점 ID, 원본 대상 ID·버전을 둔다. 예약 버전과 정비 원본 버전은 각 소유자 안에서만 비교한다. 버전을 제공하지 않는 원본은 관측 시각을 기록하고 최신 상태를 조회한다. 원인 이벤트 또는 명령 ID와 변경 건 ID는 연결 가능한 경우 함께 전달한다. 출입 비밀값이나 실제 안내 본문은 계약에 넣지 않는다.
- **커밋과 발행.** 발행 측은 상태 전이와 통합 이벤트 발행 예정 기록(outbox)을 같은 트랜잭션으로 저장한다. 롤백된 전이는 발행하지 않는다. 전달 실패 시 같은 eventId로 재발행한다. 수신 측은 (subscriber, producer, eventId) 처리 기록, 로컬 상태 변경, 후속 명령의 예정 기록을 함께 커밋한다.
- **중복과 역순.** (producer, eventId)는 메시지 재전송을, 작업 키는 이벤트·명령 응답·주기 검사에서 같은 외부 작업을 다시 시작하는 일을 막는다. 서로 다른 원본 사이에 전역 순서를 가정하지 않는다. 과거 버전은 최신 판정을 되돌리지 않는다. 뒤늦게 확인된 과거 작업의 실제 결과는 해당 작업 이력에만 연결하고 취소된 후속 작업을 되살리지 않는다.
- **응답 유실.** 시간 초과는 외부 실패 확정이 아니다. 동일 작업 키로 결과를 조회하고, 확인된 일시 실패만 재시도한다. 취소 여부와 최신 배정을 명령 실행 직전에 다시 확인한다. 작업 성공 이벤트와 질의 응답이 경합해도 후속 명령은 한 번만 생성한다.

## 계약 인수 기준

| 검증 상황 | 관측할 결과 | 기존 시나리오 |
|---|---|---|
| 고장 이벤트가 동일 객실 번호를 쓰는 두 지점 중 한 곳에서 발생 | 해당 지점 예약만 긴급으로 바뀐다. 동일 문제를 재전달해도 변경 건과 기존 권한 회수 작업은 각각 하나다. | SC-02, TC-24 |
| PMS 배정 성공과 이전 권한 회수의 도착 순서를 교환 | 첫 성공만으로 새 권한·안내 요청은 0건이다. 두 성공 후 새 권한 준비, 그 성공 후 변경 안내가 각각 한 번 실행된다. | SC-02, SC-04, TC-18 |
| 안내 성공·취소·이전 버전 이벤트가 지연 또는 중복 | 최신 예약에 필요한 안내만 한 번 발송된다. 취소 후 대기 작업은 재개되지 않는다. | SC-05–06, TC-22–23 |
| 발송 직후 검수 철회 또는 원본 이벤트 누락 | 최종 재검증 또는 다음 주기 검사에서 준비 완료가 해제된다. | TC-10, TC-25 |
| 전달 장애를 발행 커밋 전·후, 수신 커밋 후 확인 응답 전에 각각 주입 | 롤백 시 외부 발행은 0건이다. 커밋 후 발행 장애는 복구 후 전달되고 수신 확인 유실로 재전달돼도 같은 작업의 실제 성공은 1건이다. | TC-33 |

## 최종 검사 결과의 전달

GuestNoticeDispatched에 연결된 준비 검사를 마치면 ReadinessCase는 판정이 이전과 같아도 검사 완료 사실을 기록한다. 입실 준비가 발행하는 통합 이벤트 ReadinessCheckCompleted의 본문은 checkId, 예약 참조, assignmentVersion, 발송 기록 ID, 판정(ready, not-ready, excluded), 사유, checkGeneration, checkedAt이다. 객실 변경은 자신이 기다리는 발송 기록과 배정 버전에 맞는 결과만 적용한다. ready는 completed, not-ready는 사유와 함께 blocked, 제외 사유가 취소이면 cancelled로 전이한다. TC-25처럼 근거가 복원되면 같은 배정·발송 기록에 연결된 최신 재검사로 completed가 될 수 있다. 예약별 검사 시작 전에 단조 증가하는 checkGeneration을 부여한다. 최신 세대만 준비 판정과 후속 명령을 커밋할 수 있다. 변경 건도 동일 배정·발송에 이미 적용한 세대 이하를 무시한다. checkedAt은 표시용이다. 원본 자체가 이미 적용한 버전보다 오래된 경우에는 새 검사에서도 그 근거를 채택하지 않고 재조회한다. 취소는 종결 상태다.

최종 검사를 기다리는 변경 건은 예약 참조·배정 버전·발송 기록 ID를 보관한다. 그 검사가 수동·주기·웹훅 검사에 의해 대체되면 최신 실행이 같은 배정과 발송을 검증하는 한 대기 중인 연결 정보를 이어받아 ReadinessCheckCompleted를 발행한다. 대체된 실행에서는 완료 이벤트를 발행하지 않는다. 최신 검사의 실행 자체가 실패하면 준비 판정을 확정하지 않고 연결 정보를 유지해 다음 검사에서 재개한다. 다른 배정으로 바뀐 경우 과거 변경 건은 blocked(assignment-superseded)로 표시하고 과거 배정의 후속 명령을 중단한다.

## 웹훅 v1 JSON 필드

봉투의 eventId, eventType, producer, propertyId, sourceId는 비어 있지 않은 문자열, schemaVersion은 정수 1, occurredAt은 오프셋 포함 RFC 3339 문자열, data는 객체다. sourceVersion은 비음수 정수 또는 null이다. null이면 data.observedAt(RFC 3339)이 필수다. 아래 ID·상태는 문자열, Version 필드는 비음수 정수, 날짜는 지점 현지 YYYY-MM-DD, 시각은 RFC 3339다. 각 행의 필드는 필수이며 예외는 표에 명시했다. propertyId는 봉투에서 상속한다. 본문 대상과 sourceId 불일치 또는 본문에 명시한 지점과 봉투 지점의 불일치는 400이다.

| eventType | sourceId에 해당하는 data 필드 | 나머지 data 필드 |
|---|---|---|
| ReservationChanged | reservationId | reservationVersion, status(confirmed), checkInAt, checkInDate, checkOutDate |
| ReservationCancelled | reservationId | reservationVersion, status(cancelled), checkInAt, checkInDate, checkOutDate |
| AssignmentChanged | reservationId | reservationVersion, assignmentVersion, previousRoomId, roomId, checkInDate, checkOutDate. 이전·현재 객실이 없으면 각각 null. 명령 결과일 때 operationKey 필수 |
| RoomConditionChanged | roomId | cleaned, inspected, outOfService는 불리언 |
| AccessGrantPrepared | grantId | reservationId, roomId, assignmentVersion, operationKey(명령 결과일 때 필수) |
| AccessGrantRevoked | grantId | reservationId, roomId, assignmentVersion, operationKey(명령 결과일 때 필수) |
| GuestNoticeDispatched | noticeId | reservationId, roomId, assignmentVersion, operationKey, dispatchedAt |

선택 필드는 해당되지 않으면 생략한다. operationKey는 문자열이다. sourceVersion은 sourceId의 원본 변경 순서이며, reservationVersion과 assignmentVersion은 각각 예약 사실과 배정 적용 범위의 버전이다.

## 명령 응답과 웹훅의 도착 경합

같은 작업 키·대상·배정에 원본 성공 웹훅이 먼저 도착하면 해당 작업을 성공으로 확정한다. 이후 도착한 접수 응답(pending) 또는 전송 시간 초과는 이미 확인한 성공을 되돌리지 않는다. 성공과 영구 실패처럼 양립할 수 없는 최종 결과가 도착하면 후속 명령을 중복 생성하지 않고 원본 작업 GET으로 대조해 이력을 남긴다. 예약 취소 반영 시 진행 중인 검사의 커밋 권한도 무효화한다. 취소 전 시작한 검사는 실행 기록에 excluded를 남기고 준비 완료나 신규 작업을 발행하지 않는다.

## 전달 실패와 재처리

내부 Outbox는 일시적 수신 실패 시 1초, 3초 간격으로 재시도하고 세 번째 실패에서 격리한다. 같은 키의 본문 충돌은 재처리를 거부한다. Inbox는 구독자별로 시도 횟수와 다음 실행 시각을 보존해 실패한 구독자를 구분한다. [진단 쿼리](Operations) · [저장소 구현](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/backend/src/main/kotlin/stayready/delivery/infrastructure/JdbcEventStore.kt)

JDK 21과 Docker 환경에서 아래 테스트로 수동 복구와 재시작을 검증한다. 실행 중인 프로젝트의 데이터를 변경하는 명령이 아니다.

```sh
(cd backend && ./gradlew test --tests stayready.OutboxRecoveryTests --tests stayready.InboxRecoveryTests)
```
