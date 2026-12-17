# 서비스 간 REST API E2E 인수 케이스

## 실행과 판정

Git, Bash, JDK 21, Python 3.12 이상과 venv, Docker를 준비한다. 저장소 루트에서 아래 명령으로 [개별 검사](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/tests/e2e/test_services.py)를 실행한다. 전체 검사는 `bash tools/e2e/run.sh`를 사용한다.

```sh
bash tools/e2e/run.sh -k test_command_concurrent_replay -v
```

[실행기](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/tools/e2e/run.sh)는 임시 환경을 구성한다. HTTP 사례는 별도 MySQL과 로컬 모의 서비스를 사용하므로 실행 중인 Compose에 요청할 필요가 없다. [테스트 환경과 DB 검증](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/tests/e2e/README.md)

[공통 픽스처와 DB 비교 절차](E2E-REST)를 사용한다. 각 서비스 URL에는 해당 서비스 호스트와 /api/v1을 붙인다. 같은 상대 경로라도 요청을 받은 서비스의 원본 DB를 확인한다.

## 원본 조회

아래 GET은 독립 실행 시 전부 Δ0이다. 응답의 sourceVersion과 observedAt도 시드 값에 대조한다. 목록에는 공통 페이지·커서·권한 시험을 적용한다. 원본 장애를 주입할 때는 503과 Δ0을 확인한 뒤 별도 통합 실행에서 StayReady가 해당 조건을 unknown으로 처리하는지 검사한다.

| ID · 수신자 · GET 경로 | 요청과 입력 변형 | 기대 응답·비교할 행 |
|---|---|---|
| S01 PMS P/reservations | ?arrivalDate=2026-12-16, 전날·다음 날, 형식 오류 | 200 items의 id·status·reservationVersion·입퇴실일·등급이 mock_reservation에서 날짜로 선택한 행과 일치. 형식 오류 400 |
| S02 PMS P/reservations/A | 전 기간 배정, 첫날만, 미배정, import 중복, 취소, 없는 예약 | 200. mock_reservation의 두 버전과 mock_assignment의 객실·기간·겹침 범위를 대조. 미배정은 빈 구간, 취소는 원본 상태 cancelled. 없음 404 |
| S03 PMS P/available-rooms | grade, checkInDate=2026-12-16, checkOutDate=2026-12-18. 같은 등급 빈 방·둘째 밤 선점·퇴실일 경계·다른 등급·역전 기간 | 200. mock_room과 활성 mock_assignment를 반열린 기간으로 대조. 둘째 밤 선점 제외, 경계만 맞닿은 후보 포함. 잘못된 기간 400. 청소·검수는 S04와 별도 대조 |
| S04 정비 P/rooms/{id}/condition | 청소만 누락·검수만 누락·고장·정상·담당자 없음·다른 지점 객실 | 200의 cleaned, inspected, outOfService, assigneeId가 mock_room_condition과 동일. 타 지점 전용 ID 404 |
| S05 출입 P/grants | ?reservationId=A, assignmentVersion 생략/7/8. 활성·회수 완료·빈 결과, 두 번째 페이지 실패·스냅샷 변경 | 200. mock_access_grant의 방·버전·grantId·revoked_at에 따른 상태와 정확히 일치. 만료 커서 409. 별도 통합 실행에서는 조회 불완전 동안 새 권한 생성 0(TC-37·43) |
| S06 안내 P/notices | ?reservationId=A&assignmentVersion=8. pending/succeeded/failed, 미접수, 누락된 필수 버전 | 200. mock_guest_notice의 operation_key·상태·성공 기록 ID·시각 또는 실패 retryable 확인. 과거 버전 제외. 누락 400. 원본이 pending이면 재발송 0, 작업 GET까지 미접수일 때만 새 요청 1(TC-17·43) |

## 명령 PUT, 상태 GET, 재시도 PUT

아래 행에서 W는 **해당 행에 적힌 전체 리소스 경로**다. 같은 표기인 GET W와 PUT W/retry-attempts/{attemptNo}를 각각의 외부 서비스 호스트·경로에 대입해 개별 케이스로 실행한다. B01은 StayReady 자체의 주기 검사이며 외부 명령 재시도 경로의 적용 대상은 B02~B06이다.

| ID · 수신자 · W | PUT 본문 예시 | 처리 후 대조할 MySQL 변화 |
|---|---|---|
| B01 StayReady P/readiness-checks/b1 | {"localDate":"2026-12-16"} | scheduled_property_check(p1,b1) 1행. 실행 후 당일 유효 예약만 재평가해 readiness_check·condition_observation 갱신. 입실 전날·다음 날·취소 예약의 신규 작업 0. 변형은 정상·빈 지점·누락 이벤트·시계만 전진한 정비 경계·검사 실패 |
| B02 PMS P/reservations/A/assignment-changes/k1 | {"expectedReservationVersion":12,"proposalId":"q1","roomId":"1205","checkInDate":"2026-12-16","checkOutDate":"2026-12-18"} | 성공 시 mock_reservation의 새 예약·배정 버전과 mock_assignment의 확정 구간, mock_command_receipt.result_json의 두 버전·객실, AssignmentChanged outbox를 대조. 다른 예약 Δ0. 버전 충돌·기간 선점 409 시 확정 배정·성공 이벤트 0. 수락 후 늦은 충돌은 GET failed와 기존 승인 이력 보존 |
| B03 출입 P/access-revocations/k2 | {"reservationId":"A","assignmentVersion":7,"roomId":"1203","grantId":"g-old"} | mock_access_grant의 정확한 기존 grant에 revoke_key·revoked_at 기록, 성공 접수증·AccessGrantRevoked outbox 각각 1건. 다른 권한 Δ0. 조회 불명·확인된 일시/영구 실패 시 회수 성공 효과 0 |
| B04 출입 P/access-grants/k3 | {"reservationId":"A","assignmentVersion":8,"roomId":"1205","checkInDate":"2026-12-16","checkOutDate":"2026-12-18"} | mock_access_grant에 새 grantId·prepare_key·버전·기간에 맞는 요청 근거(기간은 접수증 request_json) 및 AccessGrantPrepared outbox. 배정과 이전 권한 정리 전에는 StayReady에서 이 PUT 호출 0. 권한 없음 확인과 원본 조회 실패를 각각 TC-27로 검증 |
| B05 안내 P/guest-notices/k4 | {"reservationId":"A","assignmentVersion":8,"roomId":"1205","noticeKind":"room-change"} | mock_guest_notice 한 행의 pending→succeeded와 notice_id·dispatched_at, 접수증과 GuestNoticeDispatched outbox 1건. 실패는 failed와 retryable, 성공 ID 없음. 변경 절차와 단독 복구가 경합해도 같은 배정 안내 실제 성공 1건 |
| B06 정비 P/housekeeping-alerts/k5 | {"problemId":"delay-1","reservationId":"A","roomId":"1203","priority":"urgent","checkInAt":"2026-12-16T16:00:00+09:00"} | mock_housekeeping_alert의 problem_id·assignee_id·priority·sent_at과 접수증 확인. 동일 문제·단계 반복 1건, 주의→긴급은 단계별 1건, 해결 후 재발은 새 문제 1건. 다른 지점 담당자 알림 0 |

각 W에 다음 변형을 각각 적용한다. 비동기 접수와 외부 처리 완료 사이에 작업자를 멈춰 두 시점의 행을 구분한다.

| 변형 · 요청 | 기대 응답 | 데이터 변화 판정 |
|---|---|---|
| C01 PUT W, 유효한 새 키 | 201, Location=W, id·status·updatedAt | B01은 배치 행, B02~06은 서비스·지점·작업 키별 mock_command_receipt 하나. 완료 시 위 표의 효과만 발생 |
| C02 PUT W 재전송·동시 중복, 같은 키·다른 본문 | 동일 입력 200 기존 결과(동시 최초 한 건은 201), 다른 본문 409 | 기존 키와 저장 본문 보존. 원본 효과와 성공 이벤트 추가 0. 잘못된 본문·권한은 공통 400/401/403 및 Δ0 |
| C03 GET W, 접수 전·후·처리 후 | 없음 404. 있음 200 pending/succeeded/failed 각각. 외부 W는 lastAttemptNo, 성공 시 각 원본 결과, 실패 시 reasonCode·retryable | B01은 scheduled_property_check, 나머지는 mock_command_receipt 및 대상 원본과 대조. GET 자체 Δ0 |
| C04 응답 유실 후 GET W, 원래 PUT 재전송 | 이미 성공했으면 GET 200과 원래 결과. 미접수 확정은 GET 404 후 같은 키로 PUT 201. 조회 불능은 503 | 이미 성공한 작업은 효과 1건 유지. 불명 동안 StayReady operation=unknown, 후속 변경·발송 0. 과거 배정의 늦은 성공은 해당 이력만 갱신 |
| C05 외부 W의 PUT W/retry-attempts/1, 기존 시도 0에서 일시 실패 | 최초 201, 재전송 200, 성공 후 같은 URI도 200. 다음 실패 시 번호 2로 반복 | 원래 operation_key 유지, mock_command_receipt.last_attempt_no 증가. StayReady 경유 시 operation_attempt 키·번호별 1행. 활성 시도 최대 1, 실제 성공 최대 1 |
| C06 외부 W의 PUT W/retry-attempts/{n}, pending·성공·취소·영구 실패·번호 건너뜀·같은 번호 동시 요청 | 확인된 일시 실패 외 새 시도 409, 없는 W 404. 같은 유효 번호로 경합하면 201 한 번과 기존 시도 200 | 거절 시 기존 mock_command_receipt의 status·result_json·last_attempt_no, 서비스 원본, outbox와 후속 발송 Δ0. 호출자 결과 불명은 X08에서 따로 시험한다. 성공 뒤 새 번호는 409 |

## 경로를 가로지르는 최종 판정

1. **고장부터 변경 안내까지** — H02로 고장을 전달하고 U04·U06에서 원인과 후보를 확인한다. 고장 직후 B03을 시작하고 U09 승인 후 B02를 시작한다. 두 결과의 도착 순서를 바꿔 반복한 뒤 B04 → B05 → H04 순으로 진행한다. 최종 U04는 1205호·ready, U06은 completed다. PMS 배정, 권한, 발송 기록, 검사 5조건이 같은 배정 버전을 가리키고 U05의 시각·결과는 reservation_history와 일치해야 한다.
2. **취소와 재시도 경합** — B04의 일시 실패 후 H01로 취소한다. 취소 인계 순서를 바꿔 TC-29·46을 재생한다. 당일 목록에서 제외되고 취소 반영 후 신규 인계·발송은 0이다. 이미 인계한 결과만 원래 작업 이력에 연결한다.
3. **수신 장애와 복구** — 원본 변경 커밋 전 롤백, 커밋 후 웹훅 전달 중단, 수신함 저장 후 응답 유실, 한 구독자만 커밋 후 중단을 각각 주입한다. 이벤트 키·구독자 키·작업 키를 따라 DB를 대조한다. 롤백은 발행 0건, 커밋된 사실은 구독자별 1회 반영, 실제 변경 효과 1회다.
4. **승인과 최종 검사 경합** — TC-31·32·42·47~50을 실제 POST/PUT/GET으로 실행한다. 변경 건 stage와 blockedReason, 검사 세대, 발송 건수를 대조한다. superseded 실행이나 뒤늦은 과거 배정 성공이 최신 arrival을 덮어쓰면 실패다.

### 실행 기록

케이스 ID, 적용한 변형 ID, 요청 메서드와 실제 URI, 입력과 시드, HTTP 상태·헤더·JSON, 검사한 테이블 키, 커밋 전후 차이, 작업자 재개 후 최종 차이, 통과/실패를 기록한다. 자격 증명은 기록에서 제외한다. 이 페이지는 실행 명세이며 통과 실적은 실제 서비스와 MySQL에 연결한 실행 기록에서 집계한다.

## 외부 효과를 구별하는 추가 실행

| ID | 사전 상태와 HTTP 요청 | 응답과 MySQL 판정 |
|---|---|---|
| X06 · H02/B03 | 이미 안내된 객실의 고장 웹훅을 POST하고 운영자 승인을 보내지 않는다. 회수 작업만 인계·실행한 뒤 후보 승인 대기 상태에서 관측한다. | POST 202, B03 PUT 201과 GET succeeded. 기존 grant의 revoked_at·revoke_key 및 회수 성공 이벤트 각 1건. proposal_approval, 신규 배정 명령, 새 권한, 새 안내는 각각 0건이다. |
| X07 · B06 | 같은 문제 delay-1·urgent에 k5로 두 번 PUT한다. 정비 완료 확인 후 재발시킨 뒤 delay-2·urgent에 새 키 k6로 PUT한다. 같은 키 k5로 problemId만 바꾸는 실행도 분리한다. | 순서대로 201·200·201. mock_housekeeping_alert는 두 문제에 각각 1행이며 대상 담당자가 일치한다. k5 본문 충돌은 409, 두 원래 행과 접수증 Δ0이다. |
| X08 · C06 | 성공 여부를 모르는 호출자를 만들고 원본 작업 GET에 503을 반환한다. 별도 실행으로 원본이 영구 실패라고 확인된 작업에 새 시도 PUT을 직접 보낸다. | 전자는 GET 503, 호출자 operation=unknown, outbound 로그에서 retry-attempts PUT 0건이다. 후자는 PUT 409다. 두 경우 모두 원본의 last_attempt_no·결과·업무 행·outbox가 요청 전과 같다. |

**직접 호출과 통합 실행의 구분.** B02~B06을 모의 서비스에 직접 PUT할 때는 해당 모의 원본과 접수증을 확인한다. StayReady 쪽 operation과 reservation_history까지 검사하는 실행에서는 운영자 요청 또는 웹훅으로 흐름을 시작하고 실제 발신 요청을 관측한다. 테스트 클라이언트가 같은 외부 명령을 대신 보내서는 안 된다. 웹훅 202 직후와 구독자 커밋 후의 판정은 서로 다른 DB 연결에서 확인한다.

**스냅샷 복구(S01·S03·S05·S06).** 첫 페이지가 200인 상태에서 다음 페이지에 만료 커서 409를 주입한다. 새 첫 페이지부터 다른 snapshotId로 재개해 마지막 nextCursor=null까지 읽는다. 앞선 페이지와 새 페이지의 행을 합치지 않고 최종 스냅샷의 키 집합만 사용해야 한다. S05에서는 구 스냅샷에 없던 활성 권한을 새 스냅샷의 마지막 페이지에 둔다. 그 권한의 회수 확인 전에는 새 권한과 고객 안내 모두 0건이어야 한다.
