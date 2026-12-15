# StayReady REST API v1

지점 운영자는 당일 입실 현황을 조회하고, 문제가 있는 예약의 처리 근거를 확인한 뒤 제안된 객실 변경을 승인한다. 이 문서는 MVP 구현을 위한 HTTP 계약이다. 예약 생성·취소의 원본은 PMS이며, 지점 운영자가 StayReady에서 수행하는 변경은 제안 승인이다. [요구사항](MVP-Requirements) · [도메인 모델](Domain-Model) · [이벤트 계약](Domain-Events)

## 경로와 공통 표현

아래 표의 경로 앞에 `/api/v1`을 붙인다. ID는 불투명한 문자열이다. 객실은 지점과 객실 ID로 식별하고 호수는 표시용으로만 사용한다. 시각은 오프셋이 있는 RFC 3339 문자열로, 당일은 지점 현지 날짜로 표현한다. 요청·응답 본문은 JSON이다. 목록은 `items`와 `nextCursor`를 반환하며 마지막 페이지의 커서는 null이다. 목록 요청은 선택적으로 `cursor`와 `limit`(기본 50, 최대 100)을 받는다. 조회는 외부 변경 명령을 발생시키지 않는다.

## 운영 화면

아래에서 `P`는 `/properties/{propertyId}`, `R`은 `P/arrivals/{reservationId}`이다. 경로에 다른 지점의 예약·제안 ID가 들어오면 404를 반환한다.

| 메서드와 경로 | 입력 | 성공 응답 |
|---|---|---|
| GET /properties | 현재 운영자가 접근할 수 있는 지점 | 200. 목록 항목은 id, name, timeZone |
| GET P/readiness-summary | 지점 현지의 오늘 | 200. localDate, asOf, total, ready, notReady, urgent. 취소는 제외하고 urgent는 우선순위로 별도 집계한다. |
| GET P/arrivals | priority(예: urgent), readiness(ready 또는 not-ready) 선택. 함께 지정하면 두 조건을 모두 적용한다. | 200. 예약별 reservationId, checkInAt, roomId(미배정은 null), readiness, priority, reasonCodes. 입실 시각과 예약 ID 순으로 조회한다. |
| GET R | 당일 유효 예약 ID | 200. 목록 항목에 reservationVersion, lastCheckedAt, conditions, recommendedAction, activeRoomChangeId를 더한다. 처리할 조치나 변경 건이 없으면 해당 값은 null이다. |
| GET P/reservations/{reservationId}/history | 예약 ID. 취소되어 당일 목록에서 빠진 예약도 조회 가능하다. | 200. 최신순 항목에 occurredAt, kind, result, reason, operationKey, roomChangeId를 제공한다. 해당 없는 값은 null이다. |
| GET P/room-changes/{changeId} | 변경 건 ID | 200. reservationId, stage, blockedReason, proposals, operations. 각 제안에는 id, roomId, roomLabel, expectedReservationVersion, status가 있다. 작업별 kind, status, lastUpdatedAt을 제공한다. |

예약 상세의 conditions는 reservation, assignment, housekeeping, access, notice 다섯 항목을 항상 포함한다. 각 항목의 status는 met, unmet, unknown 중 하나이며 reasonCode, lastConfirmedAt을 함께 제공한다. 확인 이력이 없으면 lastConfirmedAt은 null이다. 오래된 근거는 unknown으로 반환하고 전체 준비 완료를 해제한다. priority 값은 normal, watch, urgent다. 예를 들어 16시 입실 전 검수가 끝나지 않았다면 15:30의 정비 조건은 unmet이고 예약의 priority는 urgent다.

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

서버는 승인 직전에 예약 버전과 후보의 등급·전 기간 가용성·고장·정비 상태를 확인한다. 같은 변경 건에서 경쟁하는 승인은 하나만 수락한다. 승인 기록과 PMS 명령 예정 기록을 함께 저장하며, PMS는 실제 배정 시에도 버전과 가용성을 검사한다. 승인 응답은 운영자의 결정이 저장됐다는 뜻이다. 이후 진행 상황은 changeHref에서 조회한다.

변경 단계(stage)는 후보 검토(review), 배정·회수 확인 대기(awaiting-confirmations), 새 권한 준비(preparing-access), 변경 안내(dispatching-notice), 재검증(rechecking), 처리 완료(completed), 보류(blocked), 취소(cancelled)로 표시한다. operations는 배정과 이전 권한 회수를 별개로 보여 준다. 두 결과가 모두 성공해야 새 권한을 준비한다. 최종 입실 가능 여부는 예약 상세의 최신 readiness에서 확인한다.

## 오류와 복구

| HTTP 상태 | 대표 code | 클라이언트 처리 |
|---|---|---|
| 400 | invalid-parameter | 본문·필터·커서 형식을 수정한다. |
| 401 / 403 | authentication-required / access-denied | 인증 상태 또는 지점 접근 권한을 확인한다. |
| 404 | resource-not-found | 해당 지점의 대상 ID와 당일 조회 범위를 확인한다. |
| 409 | reservation-version-changed, proposal-unavailable, reservation-cancelled, approval-conflict | 기존 제안에 대한 승인을 멈추고 변경 건에서 최신 후보·보류 사유를 확인한다. |
| 503 | source-unavailable | 승인 전 원본을 확인할 수 없다. 응답이 유실된 경우에도 먼저 승인 URI를 조회하고 같은 URI와 본문으로 재시도할 수 있다. |

오류 본문 예시는 `{"code":"proposal-unavailable","message":"1205호가 선점되었습니다.","changeId":"c-7"}`이다. 이미 승인된 작업에서 외부 응답이 유실되면 변경 건 조회는 200이고 해당 작업은 unknown이다. 서버가 동일 작업 키로 원본 결과를 조회하고 확인된 일시 실패만 재시도한다.

## 자동 처리와 효과 검증

원본 이벤트 수신과 주기 검사가 판정·후보 제안·권한 회수·담당자 알림·누락 안내 복구를 시작한다. 운영 화면은 예약 상세, 변경 건, 이력에서 결과를 읽는다. PMS 취소 후에는 대기 명령을 중단하고 지연 이벤트로 재개하지 않는다. 서비스 간 전달과 중복 처리 규칙은 [통합 이벤트 계약](Domain-Events)에 정의한다.

시연 결과는 `GET /api/v1/evaluation-runs/{runId}`로 조회한다. 저장된 실험은 200으로 runId, sampleSize, comparisons, cases를 반환한다. comparisons에는 조건별 예외 비율·검토 시간, 운영 방식, 다섯 지표의 numerator·denominator·value가 들어간다. value는 비율(0.8은 80%)이며 분모가 0이면 null이다. cases는 잘못된 안내·미탐 사례의 예약 ID, 발생 시각, 기대값, 관측값을 담는다. 없는 실험 ID는 404다.

## 계약 검증 사례

| 요청 흐름 | 확인할 결과 | 시나리오 |
|---|---|---|
| 지점별 현황 → 긴급 목록 → 상세 | 동일 지점·예약의 수치와 근거가 일치하고, 만료된 근거가 준비 완료로 표시되지 않는다. | TC-10, TC-11, TC-24 |
| 변경 건 → 승인 PUT 두 번 → 진행 조회 | 201 후 200, 승인 1건·PMS 변경 명령 1건. 이전 권한 회수 미확인 동안 신규 안내 0건 | SC-02, SC-04 |
| 추천 후 선점 또는 검수 철회 → 승인 | 409, 해당 후보의 PMS 변경과 안내 0건 | SC-03, TC-21 |
| 예약 취소 → 목록·이력 조회 | 당일 목록에서 제외되고 이력에는 취소와 보류된 작업이 남는다. | SC-06, TC-23 |
| 실험 결과 조회 | 정시 집계 검산 표본의 분자 2, 분모 3. 분모 0인 지표는 산출 불가 | TC-19 |
