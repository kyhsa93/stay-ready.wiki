# MVP 데이터베이스 DDL

[DDL 원본 열기](https://github.com/kyhsa93/stay-ready/blob/9c07f5e9c6ffe5011277f0c33a60eccf52cb38fa/contracts/database/mvp.sql) · [SQL 다운로드](https://raw.githubusercontent.com/kyhsa93/stay-ready/9c07f5e9c6ffe5011277f0c33a60eccf52cb38fa/contracts/database/mvp.sql) · [변경 PR](https://github.com/kyhsa93/stay-ready/pull/29)

DB 엔진이 지정되지 않아 시연용으로 SQLite 3.38 이상을 선택했다. 위 파일 전체를 빈 DB에 한 번 적용한다. 새 디렉터리에서 다음 명령으로 고정된 판본을 재현할 수 있다.

```sh
curl -fL https://raw.githubusercontent.com/kyhsa93/stay-ready/9c07f5e9c6ffe5011277f0c33a60eccf52cb38fa/contracts/database/mvp.sql -o mvp.sql
sqlite3 -bail stayready.db ".read mvp.sql"
sqlite3 stayready.db "PRAGMA integrity_check; PRAGMA foreign_key_check;"
```

첫 검사는 ok, 두 번째 검사는 0행이 기대값이다. 애플리케이션은 연결마다 PRAGMA foreign_keys = ON을 설정한다. 날짜는 지점 현지 YYYY-MM-DD, 저장 시각은 한 가지 UTC 형식으로 정규화한다. 시연에서는 도메인과 모의 원본을 한 DB에 두고 모의 서비스별 API를 통해 읽고 쓴다.

| 영역 | 주요 테이블 | 제약과 검증 사례 |
|---|---|---|
| 입실 준비 | arrival, readiness_check, condition_observation, readiness_problem | 지점·예약별 검사 세대와 요청 키가 유일하다. 검사마다 조건 종류별 관측값을 하나씩 보존한다. TC-30, TC-47 |
| 객실 변경 | change_case, room_proposal, proposal_approval | 문제당 변경 건 하나, 변경 건당 현재 승인된 제안 하나를 허용한다. 폐기된 제안의 승인 이력은 보존한다. TC-21, TC-32 |
| 외부 작업 | operation, operation_attempt, mock_command_receipt | 같은 논리 작업의 중복을 제한한다. 재시도는 확인된 일시 실패 이후 다음 번호로 생성한다. TC-22, TC-28 |
| 이벤트와 이력 | event_outbox, event_inbox, subscriber_receipt, reservation_history | 발신자·이벤트 ID와 구독자별 수신 기록을 각각 유일하게 둔다. TC-33, TC-40 |
| 모의 원본 | mock_reservation, mock_assignment, mock_room_condition, mock_access_grant, mock_guest_notice | 승인 경로는 겹치는 배정을 거절한다. import 경로에는 잘못된 원본도 재현할 수 있어 이중 배정 감지 테스트가 가능하다. TC-16, TC-37 |
| 효과 지표 | evaluation_run, evaluation_sample, evaluation_problem, evaluation_metric, evaluation_case | 실험마다 예약과 문제를 구분한다. 분모가 0인 지표 값은 NULL이다. TC-19, TC-35, TC-45 |

## 저장 시 지킬 경계

- 준비 판정은 최신 검사 세대와 원본 버전을 대조한 후 다섯 조건을 같은 트랜잭션에서 확정한다. 조건 행의 유일 제약만으로 다섯 조건 충족을 판정할 수는 없다.
- PMS 배정 변경은 트랜잭션 안에서 기대 예약 버전과 취소 상태를 확인하고 이전 구간 교체·새 버전·결과 접수증·발행 예정 이벤트를 함께 저장한다. 승인된 새 배정의 기간은 입실일을 포함하고 퇴실일을 제외한다.
- 승인 수락은 제안 상태, 승인 기록과 작업 생성을 함께 커밋한다. 최신 배정·회수 결과를 재확인하고 취소와 명령 인계의 순서를 직렬화한다. 외부 HTTP 호출은 커밋 후 실행한다.
- 웹훅은 인증·본문 검증 후 수신함 커밋이 끝나면 202를 반환한다. 같은 키의 본문 동등성 판별은 수신 어댑터가 담당한다. 구독자는 자신의 수신 기록과 도메인 변경·후속 명령을 같은 트랜잭션에 저장한다.

[도메인 모델](Domain-Model) · [이벤트 계약](Domain-Events) · [REST API](REST-API) · [인수 시나리오](Test-Scenarios)
