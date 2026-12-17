# REST API E2E 인수 케이스

## 실행과 판정

Git, Bash, JDK 21, Python 3.12 이상과 venv, Docker를 준비한다. 저장소 루트에서 아래 명령으로 [개별 검사](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/tests/e2e/test_operator.py)를 실행한다. 전체 검사는 `bash tools/e2e/run.sh`를 사용한다.

```sh
bash tools/e2e/run.sh -k test_u01_properties -v
```

[실행기](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/tools/e2e/run.sh)는 임시 환경을 구성한다. HTTP 사례는 별도 MySQL과 로컬 모의 서비스를 사용하므로 실행 중인 Compose에 요청할 필요가 없다. [테스트 환경과 DB 검증](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/tests/e2e/README.md)

실제 HTTP 클라이언트에서 StayReady와 네 모의 서비스에 요청하고 별도 MySQL 연결로 커밋된 데이터를 읽는다. 각 행과 행에 열거한 변형은 초기 데이터를 복구한 뒤 **각각 독립 실행**한다. 응답만 일치하거나 최종 행 개수만 일치하면 통과 처리하지 않는다. [REST API](REST-API) · [이벤트 본문](Domain-Events) · [MySQL DDL](Database-DDL) · [업무 시나리오](Test-Scenarios)

## 실행 조건과 DB 대조 방법

- 실제 시각을 서울 2026-12-16 15:30으로 고정한다. 운영자는 p1만 접근한다. p2에는 같은 예약·객실 표시 번호를 둔다. p1의 A는 오늘 16시 입실, 18일 퇴실, 1203호, 예약 버전 12, 배정 버전 7이다. 새 후보는 같은 등급 1205호, 제안 q1, 변경 건 c1이다. 정상 자료와 고장·미확인·취소 등 변형을 섞지 않고 케이스마다 준비한다.
- 두 E2E 문서의 표에 적힌 상대 경로는 수신 서비스 호스트 뒤에 /api/v1을 한 번만 붙인다. 예를 들어 H02의 실제 경로는 /api/v1/webhooks/housekeeping이다. 서버가 반환한 Location·changeHref가 이미 /api/v1로 시작하면 그대로 사용한다. P=/properties/p1, R=P/arrivals/A, C=P/room-changes/c1, Q=C/proposals/q1/approval이다. 각 변형에서 URL, 호출자, 헤더, 본문, 응답 코드·헤더·JSON, DB 전·후 결과를 함께 보관한다. 본문 생략 GET은 요청 본문이 없다.
- **Δ0**은 해당 요청 전후에 업무 테이블의 키 집합과 모든 업무 열 값이 같다는 뜻이다. 빈 목록도 비교한다. 조회·인증 거부 시 생성된 작업, 발송, 이벤트도 0이어야 한다. 조회와 오류 검사는 작업자를 멈추고 실행한다. 각 쓰기에서 요청 대상 밖 지점은 Δ0이다. 기본 대상은 p1이며, 두 지점 격리 시험만 별도의 복수 지점 허용 계정을 사용한다.
- **비동기**는 작업자를 멈춘 상태에서 요청 → 새 DB 연결에서 접수 기록 확인 → 작업자 재개 → 해당 작업 키·예약의 기대 상태까지 제한 시간 안에 조회 → 새 연결에서 원본과 후속 기록 비교 순서로 검사한다. 제한 시간을 넘기면 실패다. 자료 준비용 SQL이나 장애 주입이 만든 변경은 요청 직전 스냅샷에 포함한다.
- 아래 예시처럼 키로 행을 제한하고 명시적 순서로 비교한다. 통상적인 INSERT/UPDATE 외에도 기존 성공 기록의 덮어쓰기, 추가 작업 생성, 승인자·객실·버전 오염을 검사한다.

```sql
SELECT * FROM arrival WHERE property_id='p1' AND reservation_id='A';
SELECT * FROM readiness_check WHERE property_id='p1' AND reservation_id='A' ORDER BY generation;
SELECT c.* FROM condition_observation c JOIN readiness_check r USING(check_id)
 WHERE r.property_id='p1' AND r.reservation_id='A' ORDER BY c.check_id,c.condition_kind;
SELECT * FROM operation WHERE property_id='p1' AND reservation_id='A' ORDER BY operation_key;
SELECT * FROM mock_guest_notice WHERE property_id='p1' AND reservation_id='A' ORDER BY operation_key;
-- H02 기본 입력. 다른 웹훅은 실제 전송한 봉투의 두 값으로 설정한다.
SET @producer='housekeeping', @event_id='e1';
SELECT * FROM event_inbox WHERE producer=@producer AND event_id=@event_id;
SELECT * FROM subscriber_receipt WHERE producer=@producer AND event_id=@event_id ORDER BY subscriber;
```

## 모든 경로에 적용하는 변형

표의 개별 행과 아래 공통 변형을 조합한다. 각 행의 성공 응답은 [REST 응답 필드](REST-API)의 타입·값·null 허용 여부와 대조한다.

| 적용 대상 | 요청 변형 | 기대 HTTP | MySQL |
|---|---|---|---|
| 인증 경로 전체 | 자격 증명 생략·무효, 유효하지만 접근권 없는 지점·서비스 | 각각 401, 403. 오류 code와 message 확인 | Δ0 |
| 단일 리소스 조회·하위 리소스 생성 | 허용 지점에 존재하지 않는 부모/대상 또는 타 지점 전용 ID 지정 | 404. 생성 가능한 PUT의 마지막 새 ID는 정상 생성 케이스로 검사 | Δ0 |
| 목록 | 결과 0개·1개·여러 페이지, limit 생략·1·100, 마지막 커서 | 200. items/nextCursor, 중복·누락 없는 전체 키 집합, 마지막 null | Δ0 |
| 목록 또는 형식화된 입력 | limit=0·101, 불량 커서, 잘못된 열거값·날짜·필수 필드 누락·타입 오류·깨진 JSON을 해당 입력마다 적용 | 400 invalid-parameter 또는 웹훅의 400 오류 | Δ0 |
| 원본 목록 | 동일 snapshotId로 끝까지 조회, 페이지 사이 스냅샷 만료 | 200 연속 또는 409 snapshot-expired. 소비자는 처음부터 재조회 | GET 자체 Δ0. 불완전한 목록으로 권한 정리·안내 생성 0 |
| 고유 키 쓰기 | 첫 응답 유실 후 같은 요청, 동시 중복 두 건, 같은 키에 다른 내용 | 아래 경로별 최초·재전송 코드. 내용 충돌은 계약에 따라 409 | 최초 성공 1건, 기존 본문·결과 보존 |

## 운영자와 실험 API

| ID · 요청 | 준비와 입력 변형 | 응답과 DB 판정 |
|---|---|---|
| U01 GET /properties | p1만 허용, 아무 지점도 허용되지 않는 정상 계정 | 200. 각각 p1만 또는 빈 목록. property의 id/name/time_zone 대조, Δ0 |
| U02 GET P/readiness-summary | 오늘 정상·긴급 각 1건, 취소·내일 건 추가. 전체 빈 날도 실행 | 200. total=2, ready=1, notReady=1, urgent=1 또는 모두 0. localDate/asOf 확인, arrival과 대조, Δ0 |
| U03 GET P/arrivals | priority=urgent, readiness=not-ready, 둘의 교집합·빈 교집합. 입실 시각 동일 2건 | 200. arrival에서 현지 날짜·지점·상태·필터 적용 후 check_in_at,reservation_id 순서와 동일. 취소 제외, Δ0 |
| U04 GET R | 정상, 미배정, 원본 만료, 취소, 다른 날짜 입실 | 유효 대상 200. 조건 5종, 최근 성공 시각·조치·변경 건 ID 확인. 미배정 roomId=null, 만료 unknown/not-ready. 제외 대상 404. arrival/condition_observation/change_case와 대조, Δ0 |
| U05 GET P/reservations/A/history | 작업 없음, 성공·실패·보류·취소 이력, 동일 시각 복수 기록 | 200. 취소 후에도 예약별 이력이 보이고 최신순 및 페이지 간 연속성이 reservation_history와 일치. Δ0 |
| U06 GET C | review, awaiting-confirmations, preparing-access, dispatching-notice, rechecking, completed, blocked, cancelled를 각각 준비 | 200. change_case.stage/blocked_reason, room_proposal.status와 operation.status 대조. blocked 사유에 후보 없음·조회 불명·과거 배정 포함. 작업 상태 7종은 TC-38 적용. Δ0 |
| U07 POST R/readiness-checks | 빈 본문, Idempotency-Key=k1. 최초·재전송·다른 키·동시 같은 키. 최초 접수 후 취소하고 같은 키·새 키 | 최초 201+Location, 재전송 200 같은 Location, 새 유효 요청 201 다른 Location, 취소 후 기존 키 200·새 키 404. readiness_check는 고유 키당 1행, generation은 새 실행에서만 증가 |
| U08 GET P/reservations/A/readiness-checks/{checkId} | U07의 Location을 사용해 pending·completed·failed·superseded 각각 조회. 검사 중 취소·다른 세대와 경합 | 200. completed는 checkedAt 및 ready/not-ready/excluded, 실패는 reasonCode, 대체는 supersededByCheckId. readiness_check 및 조건별 근거와 일치. GET Δ0. 늦은 이전 검사로 arrival 또는 신규 작업이 바뀌지 않는다(TC-46~49) |
| U09 PUT Q | {"expectedReservationVersion":12}. 유효·반복·동시 승인. 버전 변경, 선점, 검수 철회, 취소, 다른 제안 승인, 원본 장애 | 유효 201+Location → 재전송 200. proposal_approval 1행(인증된 승인자), room_proposal=approved, 배정 operation 1행이 함께 커밋. 거절은 409와 원인 코드, 조회 불명은 503. 새 승인·명령 0건. 확인된 무효 제안은 폐기, 503은 보존. 승인 뒤 PMS 선점은 기존 201 보존 후 superseded와 새 제안(TC-32·50) |
| U10 GET Q | 승인 전, 승인 후, PMS 선점으로 제안 폐기 후 | 승인 전 404, 나머지 200. proposal_approval의 최초 시각·제안 ID가 일치하고 GET Δ0 |
| U11 GET /evaluation-runs/{runId} | TC-19·35·45 표본, 분모 0, 없는 실험, 권한 없음, 일부 지점만 허용 | 허용 200. TC-35 비율 2/3, 40/100, 1/2, 1/2, 1/2 및 분모 0의 null을 evaluation_metric과 독립 정답표 양쪽에 대조. cases는 evaluation_case의 문제·발송 ID 일치. 권한 없음 403, 접근 범위 밖 또는 없음 404. Δ0 |

## 외부 웹훅

아래 네 URL 각각에 공통 웹훅 시험을 실행한다. v1 봉투와 data는 [이벤트 필드 정의](Domain-Events)를 사용한다. eventId=e1, propertyId=p1, 유효한 발신 토큰으로 최초 POST한 직후 202와 eventId=e1, event_inbox에 (producer,e1) 1행과 전체 봉투가 일치해야 한다. 처리 전 구독자 기록은 0건이다. 처리 후 대상 구독자별 subscriber_receipt 1행과 아래 변화를 확인한다.

| ID · POST URL | 이벤트별 입력 | 처리 후 DB |
|---|---|---|
| H01 /webhooks/pms | A의 ReservationChanged(버전 13), ReservationCancelled, AssignmentChanged(확정 배정 8·1205호)를 각각 전송 | 수정은 arrival의 최신 버전 반영과 재평가, 취소는 excluded와 대기 operation 취소, 배정은 room_id와 assignment_version 반영. 일치하는 작업만 성공하고 과거 배정은 복원되지 않는다. |
| H02 /webhooks/housekeeping | RoomConditionChanged, sourceId=1203호 식별자, outOfService=true | A 준비 해제·urgent, readiness_problem/change_case 각 1건, 이전 권한 회수 작업 1건. 같은 표시 번호의 p2 예약 Δ0 |
| H03 /webhooks/access | AccessGrantRevoked(이전 grantId), AccessGrantPrepared(새 grantId)를 각각 전송. 배정 성공과 회수 도착 순서 교환 | grantId·배정·작업 키가 일치하는 operation만 succeeded. 두 선행 확인 전 새 권한·안내 0, 두 확인 후 권한 준비 1, 새 권한 성공 후 안내 작업 1 |
| H04 /webhooks/messaging | GuestNoticeDispatched(확정 배정 8, noticeId=n1, 해당 작업 키). 발송 직후 검수 철회 변형 | 작업 성공, n1에 연결된 최종 검사와 최신 condition_observation 기록. 정상 completed, 철회면 blocked/not-ready. 이미 확인된 발송의 추가 성공 0 |

각 URL에서 이벤트 종류별 최초·중복·역순을 따로 실행한다. JSON 키 순서만 바꾼 재전송은 202와 기존 행, 같은 키·다른 값은 409와 원본 보존이다. 무자격 401, 타 발신자·지점 403, 미지원 종류·버전·중복 JSON 키·필수값 누락·sourceId 불일치 400은 Δ0이다. 수신함 저장을 실패시키면 503과 롤백, 429 후 Retry-After를 지키거나 202 유실 뒤 재전송하면 최종 실제 효과는 1회다. 서로 다른 발신자가 같은 e1을 사용하면 두 수신 행이 남는다. 외부 원본을 고정하고 웹훅만 뒤늦게 전달해도 오래된 근거로 상태가 되돌아가지 않아야 한다(TC-33·39~42·46).

[모의 서비스와 주기 검사 E2E 케이스](E2E-Service-API)

## 요청 간 경합과 범위 검사

| ID | 사전 상태와 HTTP 요청 | 응답과 MySQL 판정 |
|---|---|---|
| X01 · U09 | 같은 변경 c1에 적격 후보 q1·q2를 만들고, 서로 다른 연결로 두 승인 PUT을 동시에 보낸다. 별도 실행은 q1에 동일 요청을 두 번 보낸다. | 서로 다른 제안은 순서와 무관하게 201 한 건·409 approval-conflict 한 건이다. c1의 proposal_approval과 assignment-change 작업은 각각 한 건이며 대상은 승자의 후보뿐이다. 동일 제안은 201·200과 같은 Location이다. |
| X02 · U06/U09/U10 | 같은 지점의 변경 c1·c2와 c2 소속 q2를 준비한다. c1 상세를 GET하고 c1/proposals/q2/approval에 GET·PUT한다. | 상세 200에는 q2가 없다. 하위 경로는 각각 404다. 양쪽 제안·승인·operation은 Δ0이다. |
| X03 · U07/U08 | 두 지점을 허용한 계정으로 (p1,A), (p1,B), (p2,A)에 같은 키 k1로 POST한다. 첫 검사 ID를 p1/B 아래에서 GET한다. p1 전용 계정으로 p2/A에 다시 POST한다. | 최초 세 요청은 각각 201과 서로 다른 Location, 잘못 조합한 GET은 404, 무권한 POST는 기존 키가 있어도 403이다. 각 범위에 요청 키 1행, 각 예약의 세대는 직전보다 1 증가한다. 거절 후 기존 검사 3행과 세대는 그대로다. |
| X04 · U02/U03/B01 | p1에 16일 예약 A와 17일 예약 B만 둔다. 서울 16일 23:59:59와 17일 00:00:00에 각각 현황·목록 GET 후 해당 localDate와 별개 checkId로 배치 PUT을 보낸다. 두 시각의 UTC 날짜는 모두 16일이다. | 두 GET은 200·Δ0. localDate와 표시 예약이 16일/A에서 17일/B로 바뀐다. 각 배치 201 후 해당 날짜 예약의 검사 세대만 증가한다. scheduled_property_check의 날짜·ID를 확인한다. |
| X05 · H01~04 | 발신자마다 허용된 이벤트에서 sourceVersion=null과 유효한 data.observedAt을 보낸다. 별도 실행으로 observedAt 누락·형식 오류, 경로 권한은 유효하되 봉투와 data의 지점 불일치, 오래된 관측 시각을 시험한다. | 유효한 봉투 202·수신함 1행. 잘못된 세 변형은 각각 400·Δ0이다. 오래된 유효 통지는 접수 후 최신 원본을 조회한다. 현재 예약·작업의 버전·판정·성공 효과가 역행하지 않는다. |

**DB 비교의 전제.** 중복·충돌 변형에서는 최초 정상 접수 직후 실제 요청 키로 원래 행이 정확히 한 건인지 확인하고 원본 내용을 저장한다. 변형 실행 후에도 같은 행 한 건과 같은 값인지 비교한다. 신규 거절 변형에서는 실행 전후 모두 해당 키가 0건인지, 다른 키로 행이 생기지도 않았는지 확인한다.

**응답 연결 검사(U07~U10).** 성공한 승인과 재평가 요청의 Location은 실제 HTTP GET으로 따라간다. 승인 응답의 changeHref도 따라가서 요청의 지점·변경·제안·객실 ID와 DB의 승인 행을 대조한다. 다른 유효한 예약과 변경 건을 함께 시드해 고정 URL을 반환하는 구현을 구별한다. 반복 요청은 최초와 같은 Location과 식별자를 반환해야 한다. superseded 검사에는 이전 readiness가 없어야 하며, supersededByCheckId를 같은 예약 아래에서 조회하면 실제 후속 검사 행이 반환돼야 한다.
