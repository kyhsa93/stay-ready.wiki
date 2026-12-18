# StayReady REST API v1

## 로컬 조회 예시

[사용법](User-Guide)의 기본 모드에서 첫 요청은 Next.js를 거친다. 두 번째 요청은 백엔드에 모의 운영자 토큰을 직접 전달한다. 토큰을 바꿨다면 기동할 때와 같은 환경 변수를 사용한다. 브라우저 코드에 토큰을 넣지 않는다.

```sh
curl -fsS http://127.0.0.1:3000/api/v1/properties
curl -fsS -H "Authorization: Bearer ${STAYREADY_OPERATOR_TOKEN:-local-operator}" http://127.0.0.1:8080/api/v1/properties
```

두 응답에서 서울과 부산을 확인한다. 고정 데모에서 예약 A의 상세를 보려면 `curl -fsS http://127.0.0.1:13001/api/v1/properties/p1/arrivals/A`를 사용한다. [운영 API 검사](E2E-REST)

지점 운영자는 당일 입실 현황을 조회하고, 문제가 있는 예약의 처리 근거를 확인한 뒤 제안된 객실 변경을 승인한다. 이 문서는 MVP 구현을 위한 HTTP 계약이다. 예약 생성·취소의 원본은 PMS이며, 지점 운영자는 예약의 준비 상태 재평가를 요청하고 객실 변경 제안을 승인할 수 있다. [요구사항](MVP-Requirements) · [도메인 모델](Domain-Model) · [이벤트 계약](Domain-Events)

## 경로와 공통 표현

이미 /api/v1로 시작하는 예시와 웹훅 경로는 완전 경로다. 나머지 표의 경로에는 /api/v1을 한 번 붙인다. ID는 불투명한 문자열이다. 객실은 지점과 객실 ID로 식별하고 호수는 표시용으로만 사용한다. 시각은 오프셋이 있는 RFC 3339 문자열로, 당일은 지점 현지 날짜로 표현한다. 요청·응답 본문은 JSON이다. 목록은 `items`와 `nextCursor`를 반환하며 마지막 페이지의 커서는 null이다. 목록 요청은 선택적으로 `cursor`와 `limit`(기본 50, 최대 100)을 받는다. 조회는 외부 변경 명령을 발생시키지 않는다.

## 운영 화면

아래에서 `P`는 `/properties/{propertyId}`, `R`은 `P/arrivals/{reservationId}`이다. 경로에 다른 지점의 예약·제안 ID가 들어오면 404를 반환한다.

| 메서드와 경로 | 입력 | 성공 응답 |
|---|---|---|
| GET /properties | 현재 운영자가 접근할 수 있는 지점 | 200. 목록 항목은 id, name, timeZone |
| GET P/readiness-summary | 지점 현지의 오늘 | 200. localDate, asOf, total, ready, notReady, urgent. 취소는 제외하고 urgent는 우선순위로 별도 집계한다. |
| GET P/arrivals | priority(예: urgent), readiness(ready 또는 not-ready) 선택. 함께 지정하면 두 조건을 모두 적용한다. | 200. 예약별 reservationId, checkInAt, roomId(미배정은 null), readiness, priority, reasonCodes. 입실 시각과 예약 ID 순으로 조회한다. |
| GET R | 당일 유효 예약 ID | 200. 목록 항목에 reservationVersion, lastCheckedAt, conditions, recommendedAction, activeRoomChangeId를 더한다. 처리할 조치나 변경 건이 없으면 해당 값은 null이다. |
| GET P/reservations/{reservationId}/history | 예약 ID. 취소되어 당일 목록에서 빠진 예약도 조회 가능하다. | 200. 최신순 항목에 occurredAt, kind, result, reason, operationKey, roomChangeId를 제공한다. 외부 사건은 kind가 external-event이고 result가 received이며 event에 알림과 같은 공개 정보를 담는다. occurredAt은 수신 시각이다. 배정 변경 시 previousRoomId가 있으면 이동 전 객실과 현재 객실을 함께 표시한다. |
| GET P/room-changes/{changeId} | 변경 건 ID | 200. reservationId, stage, blockedReason, proposals, operations. 각 제안에는 id, roomId, roomLabel, expectedReservationVersion, status가 있다. 작업별 kind, status, lastUpdatedAt을 제공한다. |

예약 상세의 conditions는 reservation, assignment, housekeeping, access, notice 다섯 항목을 항상 포함한다. 각 항목의 status는 met, unmet, unknown 중 하나이며 reasonCode, lastConfirmedAt을 함께 제공한다. 확인 이력이 없으면 lastConfirmedAt은 null이다. 오래된 근거는 unknown으로 반환하고 전체 준비 완료를 해제한다. priority 값은 normal, watch, urgent다. 예를 들어 16시 입실 전 검수가 끝나지 않았다면 15:30의 정비 조건은 unmet이고 예약의 priority는 urgent다.

## 예약별 준비 상태 재평가

운영자가 예약 상세에서 재평가를 요청하면 서버가 최신 예약·배정·정비·출입·발송 근거를 다시 확인한다. 호출자가 준비 여부나 원본 이벤트 본문을 지정할 필요는 없다.

```http
POST /api/v1/properties/p-1/arrivals/r-42/readiness-checks
Idempotency-Key: check-request-871
Content-Length: 0
```

서버는 실행 기록을 저장하고 201과 Location을 반환한다. 예시 Location은 `/api/v1/properties/p-1/reservations/r-42/readiness-checks/ch-871`이다. 호출자는 같은 의도의 재전송에 같은 Idempotency-Key를 사용한다. 인증과 지점 접근 확인 후 당일 대상 검사보다 먼저 같은 지점·예약의 기존 요청 키를 찾는다. 수락 후 취소됐어도 같은 키면 기존 Location을 반환하고, 새 키로 취소 예약을 요청하면 404다. 같은 지점·예약에서 같은 키를 재사용하면 기존 실행을 200으로 반환하고, 새 검사를 시작하려면 새 키를 쓴다.

동일 예약의 더 최신 검사 세대 때문에 이전 실행의 판정 커밋이 거부되면, 이전 실행 자체는 superseded로 종료하고 supersededByCheckId를 반환한다. 이전 실행의 readiness는 반환하지 않는다. 운영자는 새 실행의 결과를 조회할 수 있다. 취소 반영에 의해 종료된 진행 중 검사는 기존 규칙대로 completed와 excluded를 반환한다.

Location에 GET하면 200과 id, status(pending, completed, failed, superseded), requestedAt을 반환한다. 완료 시 checkedAt과 해당 실행의 readiness·conditions를, 실행 자체가 실패하면 reasonCode를 제공한다. 원본의 일부를 확인할 수 있어도 나머지 근거가 만료됐다면 실행은 완료될 수 있으며 해당 조건은 unknown, 판정은 not-ready다. 검사 도중 취소가 확인되면 결과는 excluded이고 후속 작업은 중단한다. 예약 이력 경로에 실행 기록을 두므로 당일 목록에서 제외된 뒤에도 조회할 수 있다.

정비 변경 등 원본 이벤트를 받은 핸들러도 영향받은 예약에 같은 재평가 로직을 호출한다. 취소 작업 중단과 권한 회수 확인 등 이벤트 고유의 처리는 해당 컨텍스트가 맡는다. 지점의 모든 당일 예약을 검사하는 주기 작업은 아래의 지점 단위 readiness-checks를 사용한다. [통합 이벤트 계약](Domain-Events)

## 객실 변경 승인

승인은 제안당 하나의 리소스다. 변경 건 응답에서 선택한 제안 ID로 아래처럼 요청한다. 승인자는 인증된 운영자 신원에서 결정한다.

```http
PUT /api/v1/properties/p-1/room-changes/c-7/proposals/q-3/approval
Content-Type: application/json

{"expectedReservationVersion":12}
```

최초 승인 저장 시 201과 해당 승인 리소스의 Location을 반환한다. 동일 제안과 동일 본문을 다시 보내면 200과 기존 승인 결과를 반환한다. 이 재전송으로 PMS 명령이 추가되지 않는다. 같은 URI를 GET하면 200으로 승인 기록을 조회할 수 있고 승인 전에는 404다.

```json
{"changeId":"c-7","proposalId":"q-3","roomId":"room-1205","expectedReservationVersion":12,"approvedAt":"2026-12-15T15:32:00+09:00","changeHref":"/api/v1/properties/p-1/room-changes/c-7"}
```

서버는 승인 직전에 예약 버전과 후보의 등급·전 기간 가용성·고장·정비 상태를 확인한다. 같은 변경 건에서 동시에 실행할 승인은 하나만 수락한다. 저장 후 PMS가 선점으로 거절하면 기존 승인은 감사 기록으로 유지하고 제안을 superseded로 표시한다. 새 후보는 새 승인 URI를 사용한다. 승인 기록과 PMS 명령 예정 기록을 함께 저장하며, PMS는 실제 배정 시에도 버전과 가용성을 검사한다. 승인 응답은 운영자의 결정이 저장됐다는 뜻이다. 이후 진행 상황은 changeHref에서 조회한다.

변경 단계(stage)는 후보 검토(review), 배정·회수 확인 대기(awaiting-confirmations), 새 권한 준비(preparing-access), 변경 안내(dispatching-notice), 재검증(rechecking), 처리 완료(completed), 보류(blocked), 취소(cancelled)로 표시한다. operations는 배정과 이전 권한 회수를 별개로 보여 준다. 배정 성공과 이전 권한 정리(대상 없음 확인 또는 전부 회수)가 확인돼야 새 권한을 준비한다. 최종 검사 실행 실패 후 다음 검사를 기다리는 동안 stage는 rechecking이다. PMS의 최신 배정이 이미 다른 배정이면 이전 변경 건의 stage는 blocked, blockedReason은 assignment-superseded다. 최종 입실 가능 여부는 예약 상세의 최신 readiness에서 확인한다.

승인 전 원본 조회 실패로 503을 반환한 경우 승인 기록과 PMS 명령은 모두 0건이다. 확인된 후보 부적격은 409로 처리한다. 조회 장애만으로 제안이 폐기되지는 않는다. 복구 후 같은 제안과 버전으로 다시 요청하면 최신 근거를 처음부터 확인한다. 이미 수락한 같은 승인의 재전송은 원본을 다시 조회하기 전에 기존 결과를 반환한다.

## 오류와 복구

| HTTP 상태 | 대표 code | 클라이언트 처리 |
|---|---|---|
| 400 | invalid-parameter | 본문·필터·커서 형식을 수정한다. |
| 401 / 403 | authentication-required / access-denied | 인증 상태 또는 지점 접근 권한을 확인한다. |
| 404 | resource-not-found | 해당 지점의 대상 ID와 당일 조회 범위를 확인한다. |
| 409 | reservation-version-changed, proposal-unavailable, reservation-cancelled, approval-conflict | 기존 제안에 대한 승인을 멈추고 변경 건에서 최신 후보·보류 사유를 확인한다. |
| 503 | source-unavailable | 승인 전 원본을 확인할 수 없다. 응답이 유실된 경우에도 먼저 승인 URI를 조회하고 같은 URI와 본문으로 재시도할 수 있다. |

오류 본문 예시는 `{"code":"proposal-unavailable","message":"1205호가 선점되었습니다.","changeId":"c-7"}`이다. 이미 승인된 작업에서 외부 응답이 유실되면 변경 건 조회는 200이고 해당 작업은 unknown이다. 서버가 동일 작업 키로 원본 결과를 조회하고 확인된 일시 실패만 재시도한다.

## 외부 변경 통지 웹훅

네 모의 서비스는 원본 변경을 커밋한 뒤 StayReady에 HTTPS POST로 이벤트를 전달한다. 아래 경로는 모두 **StayReady가 제공하는 수신 주소**다. 웹훅을 받은 핸들러는 관련 예약을 식별해 재평가하거나 대기 작업을 취소·진행한다. 현재 상태를 다시 읽을 때는 모의 서비스의 원본 조회 GET을 사용한다.

| 발신 서비스 | StayReady 수신 경로 | 허용하는 eventType |
|---|---|---|
| PMS | POST /api/v1/webhooks/pms | ReservationChanged, ReservationCancelled, AssignmentChanged |
| 객실 정비 | POST /api/v1/webhooks/housekeeping | RoomConditionChanged |
| 출입 관리 | POST /api/v1/webhooks/access | AccessGrantPrepared, AccessGrantRevoked |
| 고객 안내 발송 | POST /api/v1/webhooks/messaging | GuestNoticeDispatched |

발신자는 서비스별 자격 증명을 Authorization: Bearer 헤더로 전달한다. 수신자는 해당 발신자에게 허용된 경로·지점·이벤트 종류를 검사한다. Content-Type은 application/json이다. 정비 서비스의 요청 본문 예시는 다음과 같다.

```json
{
  "eventId": "evt-73",
  "eventType": "RoomConditionChanged",
  "schemaVersion": 1,
  "producer": "housekeeping",
  "propertyId": "p-1",
  "sourceId": "room-1203",
  "sourceVersion": 8,
  "occurredAt": "2026-12-16T15:30:00+09:00",
  "data": {"roomId":"room-1203","cleaned":true,"inspected":true,"outOfService":true}
}
```

인증 실패는 401, 인증된 주체와 경로·producer·지점 권한 불일치는 403이다. 그 검사를 통과한 발신자가 자기 경로에 허용되지 않은 eventType을 보내면 400이다. 같은 내용은 검증된 전체 JSON 값의 동등성으로 판단한다. 객체 키 순서와 공백은 무관하고 배열 순서는 보존한다. 중복 객체 키는 400이다. 409는 기존 수신 기록을 보존한다. 각 서비스의 producer는 경로 마지막 이름과 일치한다. 이벤트별 data는 [통합 이벤트 계약](Domain-Events)을 따른다. 원본 버전을 제공하지 않는 경우 sourceVersion은 null이며 data에 observedAt을 포함한다.

- **202 Accepted**는 이벤트를 수신함에 영속 저장했다는 뜻이다. 응답 본문은 eventId를 반환한다. 후속 업무 처리는 비동기이며, 처리 중 장애가 나면 저장된 이벤트부터 재개한다.
- 같은 (producer, eventId)와 내용의 재전송에는 같은 202를 반환한다. 같은 ID에 다른 내용은 409다. 자격 증명이 없거나 유효하지 않으면 401, 발신 권한 불일치는 403, 잘못된 형식·버전·이벤트 종류는 400이다. 거절된 요청은 업무 처리를 시작하지 않는다.
- 수신함 저장 실패는 503이다. 시간 초과·연결 실패·429·5xx이면 발신자는 같은 ID와 본문으로 지연을 늘려 재전송한다. 429에 Retry-After가 있으면 따른다. 성공 응답 유실이나 동시 재전송에도 후속 작업은 한 번만 생성한다. 400·401·403·409는 원인을 해결한 후 다시 전달한다.

## 서비스 간 변경 요청

아래 경로는 서비스 계정이 각 행의 **수신 서비스**에 호출한다. 각 서비스의 기본 경로는 `/api/v1`이며 P는 같은 지점 경로를 뜻한다. 네 외부 서비스는 MVP에서 모의 API로 동작한다.

| 호출자 → 수신 서비스 | 메서드와 경로 | 요청과 효과 |
|---|---|---|
| 주기 검사기 → StayReady | PUT P/readiness-checks/{checkId} | localDate로 지점의 당일 검사를 예약한다. 예약별 다섯 조건을 원본과 재대조해 누락 이벤트와 정보 만료를 감지한다. 같은 주기 실행은 같은 checkId를 쓴다. |
| 객실 변경 → 모의 PMS | PUT P/reservations/{reservationId}/assignment-changes/{operationKey} | expectedReservationVersion, proposalId, roomId, checkInDate, checkOutDate. 승인된 제안만 요청한다. PMS는 최신 예약과 전체 기간 가용성을 확인한 뒤 배정과 새 버전을 확정한다. 경합 시 409다. |
| 객실 변경 → 모의 출입 관리 | PUT P/access-revocations/{operationKey} | reservationId, assignmentVersion, roomId, grantId. 안내된 객실 고장 시 이전 권한의 회수를 요청한다. 후보 승인 전에도 시작할 수 있다. |
| 객실 변경 → 모의 출입 관리 | PUT P/access-grants/{operationKey} | reservationId, assignmentVersion, roomId, checkInDate, checkOutDate. 새 배정과 이전 권한 정리가 확인된 뒤 새 객실 권한을 준비한다. |
| 객실 변경 또는 입실 준비 → 모의 안내 발송 | PUT P/guest-notices/{operationKey} | reservationId, assignmentVersion, roomId, noticeKind. 새 권한 준비 이후 변경 안내를 발송한다. 안내 누락 복구에서도 같은 배정의 같은 안내에는 동일 키를 쓴다. |
| 입실 준비 → 모의 정비 | PUT P/housekeeping-alerts/{operationKey} | problemId, reservationId, roomId, priority, checkInAt. problemId는 필수이며 원본 알림 기록에 저장한다. 같은 문제·단계는 같은 작업 키를 사용하고 해결 뒤 재발은 새 문제 ID와 키로 전달한다. 정비 미완료 예약이 주의·긴급 단계에 진입하면 해당 객실 담당자에게 단계별 한 번 알린다. |

**요청 수락과 처리 결과.** 위 PUT은 최초 리소스 저장 시 201과 Location, 같은 ID·같은 내용의 재전송에는 200과 기존 기록을 반환한다. 같은 ID로 다른 내용을 보내면 409를 반환한다. 수락된 리소스는 동일 URI의 GET으로 조회하며, 본문은 id, status, updatedAt을 포함한다. status는 pending, succeeded, failed 중 하나다. 실패 결과에는 reasonCode와 retryable을 포함한다. 배정 성공은 해당 작업이 확정한 reservationVersion, assignmentVersion과 roomId, 권한 작업 성공은 권한 ID, 발송 성공은 발송 기록 ID를 함께 반환한다.

**결과 불명 복구.** 응답을 잃으면 호출자는 작업 상태를 unknown으로 두고 원본에 같은 URI로 조회한다. 저장된 성공은 재사용하고, 조회까지 실패하면 후속 작업을 보류한다. 원본이 미접수를 확정하면 같은 키로 전달한다. 확인된 일시 실패의 재시도는 같은 논리 작업에서 수행하고 실제 성공 효과는 한 번만 허용한다. 취소된 예약의 예정 작업은 실행 직전에도 걸러낸다.

**고장부터 안내까지.** 고장 이벤트 수신 → 입실 준비의 배정 문제 식별 → 변경 건과 제안 생성 → 운영자 승인 → PMS 배정 변경 순서로 진행한다. 이전 권한 회수는 고장 확인 시 병행한다. 배정 성공과 회수 성공이 모두 도착하면 새 권한 준비 → 변경 안내 → 최신 상태 재검증으로 이어진다. 변경 건 생성과 제안 폐기는 도메인 이벤트 처리 중 일어나며, 고객 안내 성공만으로 준비 완료 상태를 기록하지 않는다. [객체별 동작](Domain-Model) · [이벤트별 발행자와 수신자](Domain-Events)

## 자동 처리와 효과 검증

원본 이벤트 수신과 주기 검사가 판정·후보 제안·권한 회수·담당자 알림·누락 안내 복구를 시작한다. 운영 화면은 예약 상세, 변경 건, 이력에서 결과를 읽는다. PMS 취소 후에는 대기 명령을 중단하고 지연 이벤트로 재개하지 않는다. 서비스 간 전달과 중복 처리 규칙은 [통합 이벤트 계약](Domain-Events)에 정의한다.

시연 결과는 `GET /api/v1/evaluation-runs/{runId}`로 조회한다. 저장된 실험은 200으로 runId, sampleSize, comparisons, cases를 반환한다. comparisons에는 조건별 예외 비율·검토 시간, 운영 방식, 다섯 지표의 numerator·denominator·value가 들어간다. value는 비율(0.8은 80%)이며 분모가 0이면 null이다. cases는 실험 정답표의 problemId와 reservationId를 함께 사용한다. 실제 문제가 없는 오탐은 problemId=null이며 예약별로 집계한다. 잘못된 안내는 noticeId로 발송을 식별한다. 사례별로 예약 ID, 발생 시각, 기대값, 관측값을 담는다. 없는 실험 ID는 404다.

## 계약 검증 사례

| 요청 흐름 | 확인할 결과 | 시나리오 |
|---|---|---|
| 지점별 현황 → 긴급 목록 → 상세 | 동일 지점·예약의 수치와 근거가 일치하고, 만료된 근거가 준비 완료로 표시되지 않는다. | TC-10, TC-11, TC-24 |
| 변경 건 → 승인 PUT 두 번 → 진행 조회 | 201 후 200, 승인 1건·PMS 변경 명령 1건. 이전 권한 회수 미확인 동안 신규 안내 0건 | SC-02, SC-04 |
| 추천 후 선점 또는 검수 철회 → 승인 | 409, 해당 후보의 PMS 변경과 안내 0건 | SC-03, TC-21 |
| 예약 취소 → 목록·이력 조회 | 당일 목록에서 제외되고 이력에는 취소와 보류된 작업이 남는다. | SC-06, TC-23 |
| 실험 결과 조회 | 정시 집계 검산 표본의 분자 2, 분모 3. 분모 0인 지표는 산출 불가 | TC-19 |

## 모의 원본 조회

각 모의 서비스의 /api/v1 아래에서 P는 지점 경로다. 아래 GET은 작업 키 없이 현재 사실을 조회한다. 응답에는 sourceVersion과 observedAt을 포함한다. 첫 페이지가 목록 전체의 snapshotId를 반환하고 다음 커서는 그 스냅샷에 묶인다. 모든 페이지가 같은 snapshotId로 끝나야 완전하다. 만료된 커서는 409 snapshot-expired다. 식별자가 달라지거나 만료되면 수집분을 버리고 첫 페이지부터 다시 읽으며 그동안 판정은 unknown이다. 만료·503·불완전한 목록은 unknown이다. 정상 응답의 빈 목록만 해당 시점의 대상 없음으로 해석한다.

| 소유자 · GET 경로 | 입력 | 응답의 업무 필드 |
|---|---|---|
| PMS · P/reservations | arrivalDate | 예약별 id, status, reservationVersion, checkInAt, checkOutDate, requiredRoomGrade |
| PMS · P/reservations/{id} | 예약 ID | 같은 예약 필드와 assignmentVersion, 기간별 roomId·시작일·종료일, 중복 기간 |
| PMS · P/available-rooms | grade, checkInDate, checkOutDate | 전체 기간 가용 후보의 roomId, grade. 정비 원본 결과와 교차 확인한다. |
| 정비 · P/rooms/{id}/condition | 객실 ID | cleaned, inspected, outOfService, assigneeId |
| 출입 · P/grants | reservationId, 선택적 assignmentVersion | grantId, roomId, assignmentVersion, status. 이전 권한 정리 시 모든 관련 버전을 조회한다. |
| 안내 · P/notices | reservationId, assignmentVersion | 작업별 operationKey, roomId, status(pending/succeeded/failed), retryable(실패 시), noticeId·dispatchedAt(성공 시) |

## 작업 결과와 접근 범위

외부 작업 리소스 URI를 W라고 할 때 GET W와 동일 본문 PUT W는 저장된 결과를 반환한다. 확인된 일시 실패에만 PUT W/retry-attempts/{attemptNo}로 다음 시도를 예약한다. GET W는 lastAttemptNo를 반환한다(최초 실행 0). 기존 시도 URI에 동일 요청이면 현재 작업이 종료됐어도 200을 먼저 반환한다. 새 번호는 마지막 시도 번호+1이며 동일 번호는 최초 201, 재전송 200이다. 작업 키별로 원자적으로 한 시도만 활성화하고 이미 성공·취소·영구 실패한 작업의 새 시도는 409로 거절한다. 모든 시도는 같은 논리 작업 키를 사용한다.

변경 건 operations.status는 scheduled(인계 전), in-flight(인계 또는 외부 pending), unknown(처리 결과 불명), succeeded, transient-failure, permanent-failure, cancelled(인계 전 취소)다. 외부 failed는 retryable 값으로 두 실패 상태 중 하나에 대응한다. 취소 뒤 도착한 외부 성공은 해당 작업 이력에만 반영한다.

지점 접근권부터 검사한다. 권한 없는 지점은 403, 권한 있는 지점 안에서 찾을 수 없는 예약·제안·검사 ID는 404다. 실험 조회에는 평가 결과 열람 권한이 필요하다. 권한이 없으면 403, 해당 권한이 있어도 결과에 포함된 모든 지점을 열람할 수 없거나 runId가 없으면 404다.

발송 복구는 배정 버전별 전체 목록과 해당 작업 GET을 대조한다. pending이면 기다리고 succeeded이면 성공을 재사용한다. failed면 retryable=true일 때만 다음 시도를 예약한다. 완전한 목록에 기록이 없고 해당 키의 작업도 미접수(404)로 확인되면 원래 키로 한 번 요청한다. 조회 실패·버전 불일치·서로 모순되는 결과는 unknown으로 보류하고 재조회한다.

PMS 명령 응답이 유실되면 작업 GET에 저장된 확정 결과와 현재 예약 원본을 대조한다. 두 배정 버전이 일치할 때만 다음 단계로 진행한다. 현재 배정이 더 최신이면 과거 성공은 이력에만 남기고 오래된 권한·안내 생성을 중단한 뒤 최신 배정으로 재평가한다.

[REST API E2E 요청·응답·DB 검증 케이스](E2E-REST) · [서비스 간 E2E 케이스](E2E-Service-API)
