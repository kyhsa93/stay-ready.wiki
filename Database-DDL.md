# MVP 데이터베이스 DDL

시연용 스키마는 SQLite 3.38 이상을 기준으로 한다. [DDL 전문](#ddl-전문)의 SQL 블록을 mvp.sql로 저장한 뒤 빈 DB에 한 번 적용한다.

```sh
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

## DDL 전문

```sql
-- StayReady MVP 시연용 초기 스키마. SQLite 3.38 이상, 빈 DB에서 한 번 적용한다.
PRAGMA foreign_keys = ON;
BEGIN IMMEDIATE;

-- StayReady가 보유한 예약 투영이다. PMS의 원본 예약·배정과 독립적으로 갱신한다.
CREATE TABLE property (
    property_id TEXT PRIMARY KEY NOT NULL,
    name TEXT NOT NULL,
    time_zone TEXT NOT NULL
) STRICT;

CREATE TABLE arrival (
    property_id TEXT NOT NULL REFERENCES property(property_id),
    reservation_id TEXT NOT NULL,
    reservation_version INTEGER NOT NULL CHECK (reservation_version >= 0),
    assignment_version INTEGER CHECK (assignment_version >= 0),
    room_id TEXT,
    required_room_grade TEXT NOT NULL,
    check_in_at TEXT NOT NULL,
    check_in_date TEXT NOT NULL,
    check_out_date TEXT NOT NULL,
    reservation_status TEXT NOT NULL CHECK (reservation_status IN ('confirmed','cancelled')),
    readiness TEXT NOT NULL CHECK (readiness IN ('ready','not-ready','excluded')),
    priority TEXT NOT NULL CHECK (priority IN ('normal','watch','urgent')),
    last_checked_at TEXT,
    check_generation INTEGER NOT NULL DEFAULT 0 CHECK (check_generation >= 0),
    row_version INTEGER NOT NULL DEFAULT 0 CHECK (row_version >= 0),
    PRIMARY KEY (property_id, reservation_id),
    CHECK (check_in_date < check_out_date),
    CHECK (reservation_status <> 'cancelled' OR readiness = 'excluded')
) STRICT;
CREATE INDEX arrival_dashboard ON arrival(property_id, check_in_date, priority, check_in_at, reservation_id);

CREATE TABLE readiness_check (
    check_id TEXT PRIMARY KEY NOT NULL,
    property_id TEXT NOT NULL,
    reservation_id TEXT NOT NULL,
    generation INTEGER NOT NULL CHECK (generation > 0),
    trigger_kind TEXT NOT NULL CHECK (trigger_kind IN ('manual','scheduled','event','final')),
    request_key TEXT,
    assignment_version INTEGER CHECK (assignment_version >= 0),
    notice_id TEXT,
    requested_at TEXT NOT NULL,
    finished_at TEXT,
    status TEXT NOT NULL CHECK (status IN ('pending','completed','failed','superseded')),
    verdict TEXT CHECK (verdict IN ('ready','not-ready','excluded')),
    error_code TEXT,
    superseded_by TEXT,
    FOREIGN KEY (property_id, reservation_id) REFERENCES arrival(property_id, reservation_id),
    UNIQUE (property_id, reservation_id, check_id),
    UNIQUE (property_id, reservation_id, generation),
    UNIQUE (property_id, reservation_id, request_key),
    FOREIGN KEY (property_id, reservation_id, superseded_by)
        REFERENCES readiness_check(property_id, reservation_id, check_id),
    CHECK (trigger_kind <> 'manual' OR request_key IS NOT NULL),
    CHECK (trigger_kind <> 'final' OR (assignment_version IS NOT NULL AND notice_id IS NOT NULL)),
    CHECK ((status = 'pending') = (finished_at IS NULL)),
    CHECK ((status = 'completed') = (verdict IS NOT NULL)),
    CHECK ((status = 'failed') = (error_code IS NOT NULL)),
    CHECK ((status = 'superseded') = (superseded_by IS NOT NULL)),
    CHECK (superseded_by IS NULL OR superseded_by <> check_id)
) STRICT;

CREATE TABLE condition_observation (
    check_id TEXT NOT NULL REFERENCES readiness_check(check_id),
    condition_kind TEXT NOT NULL CHECK (condition_kind IN ('reservation','assignment','housekeeping','access','notice')),
    status TEXT NOT NULL CHECK (status IN ('met','unmet','unknown')),
    reason_code TEXT,
    source_id TEXT,
    source_version INTEGER CHECK (source_version >= 0),
    observed_at TEXT NOT NULL,
    last_confirmed_at TEXT,
    evidence_json TEXT CHECK (evidence_json IS NULL OR json_valid(evidence_json)),
    PRIMARY KEY (check_id, condition_kind),
    CHECK (status = 'met' OR reason_code IS NOT NULL)
) STRICT;

CREATE TABLE readiness_problem (
    problem_id TEXT PRIMARY KEY NOT NULL,
    property_id TEXT NOT NULL,
    reservation_id TEXT NOT NULL,
    target_key TEXT NOT NULL,
    reason_code TEXT NOT NULL,
    opened_at TEXT NOT NULL,
    closed_at TEXT,
    UNIQUE (property_id, reservation_id, problem_id),
    FOREIGN KEY (property_id, reservation_id) REFERENCES arrival(property_id, reservation_id)
) STRICT;
CREATE UNIQUE INDEX one_open_problem ON readiness_problem(property_id, reservation_id, target_key, reason_code)
    WHERE closed_at IS NULL;

CREATE TABLE change_case (
    change_id TEXT PRIMARY KEY NOT NULL,
    property_id TEXT NOT NULL,
    reservation_id TEXT NOT NULL,
    problem_id TEXT NOT NULL UNIQUE,
    original_room_id TEXT,
    stage TEXT NOT NULL CHECK (stage IN ('review','awaiting-confirmations','preparing-access',
        'dispatching-notice','rechecking','completed','blocked','cancelled')),
    blocked_reason TEXT,
    confirmed_assignment_version INTEGER CHECK (confirmed_assignment_version >= 0),
    notice_id TEXT,
    last_applied_generation INTEGER NOT NULL DEFAULT 0 CHECK (last_applied_generation >= 0),
    row_version INTEGER NOT NULL DEFAULT 0 CHECK (row_version >= 0),
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    UNIQUE (property_id, reservation_id, change_id),
    FOREIGN KEY (property_id, reservation_id, problem_id)
        REFERENCES readiness_problem(property_id, reservation_id, problem_id),
    CHECK ((stage = 'blocked') = (blocked_reason IS NOT NULL))
) STRICT;

CREATE TABLE room_proposal (
    proposal_id TEXT PRIMARY KEY NOT NULL,
    change_id TEXT NOT NULL REFERENCES change_case(change_id),
    room_id TEXT NOT NULL,
    room_label TEXT NOT NULL,
    expected_reservation_version INTEGER NOT NULL CHECK (expected_reservation_version >= 0),
    check_in_date TEXT NOT NULL,
    check_out_date TEXT NOT NULL,
    proposed_at TEXT NOT NULL,
    status TEXT NOT NULL CHECK (status IN ('pending','approved','invalidated','superseded')),
    invalidation_reason TEXT,
    CHECK (check_in_date < check_out_date),
    CHECK (status NOT IN ('invalidated','superseded') OR invalidation_reason IS NOT NULL)
) STRICT;
CREATE UNIQUE INDEX one_approved_proposal ON room_proposal(change_id) WHERE status = 'approved';

-- superseded 이후에도 최초의 승인 URI·승인자·시각을 조회한다.
CREATE TABLE proposal_approval (
    proposal_id TEXT PRIMARY KEY NOT NULL REFERENCES room_proposal(proposal_id),
    approved_by TEXT NOT NULL,
    approved_at TEXT NOT NULL
) STRICT;

-- 외부 명령을 예약하는 트랜잭션에 작업 행을 함께 삽입한다.
CREATE TABLE operation (
    operation_key TEXT PRIMARY KEY,
    property_id TEXT NOT NULL,
    reservation_id TEXT NOT NULL,
    change_id TEXT,
    kind TEXT NOT NULL CHECK (kind IN (
        'assignment-change', 'access-revocation', 'access-grant',
        'guest-notice', 'housekeeping-alert'
    )),
    basis_version INTEGER NOT NULL CHECK (basis_version >= 0),
    -- 제안 ID, 권한 ID, 확정 객실 ID 또는 문제 ID와 알림 단계의 정규화된 조합.
    target_ref TEXT NOT NULL,
    request_json TEXT NOT NULL CHECK (json_valid(request_json)),
    status TEXT NOT NULL DEFAULT 'scheduled' CHECK (status IN (
        'scheduled', 'in-flight', 'unknown', 'succeeded',
        'transient-failure', 'permanent-failure', 'cancelled'
    )),
    result_json TEXT CHECK (result_json IS NULL OR json_valid(result_json)),
    created_at TEXT NOT NULL,
    updated_at TEXT NOT NULL,
    UNIQUE (property_id, reservation_id, kind, basis_version, target_ref),
    UNIQUE (property_id, reservation_id, operation_key),
    FOREIGN KEY (property_id, reservation_id) REFERENCES arrival(property_id, reservation_id),
    FOREIGN KEY (property_id, reservation_id, change_id)
        REFERENCES change_case(property_id, reservation_id, change_id)
) STRICT;

CREATE INDEX operation_dispatch_queue ON operation(status, created_at)
    WHERE status IN ('scheduled', 'unknown', 'transient-failure');

CREATE TABLE operation_attempt (
    operation_key TEXT NOT NULL REFERENCES operation(operation_key),
    attempt_no INTEGER NOT NULL CHECK (attempt_no >= 0),
    status TEXT NOT NULL CHECK (status IN (
        'scheduled', 'in-flight', 'unknown', 'succeeded',
        'transient-failure', 'permanent-failure', 'cancelled'
    )),
    scheduled_at TEXT NOT NULL,
    handed_off_at TEXT,
    finished_at TEXT,
    reason_code TEXT,
    PRIMARY KEY (operation_key, attempt_no)
) STRICT;

CREATE UNIQUE INDEX operation_one_active_attempt ON operation_attempt(operation_key)
    WHERE status IN ('scheduled', 'in-flight', 'unknown');
CREATE UNIQUE INDEX operation_one_successful_attempt ON operation_attempt(operation_key)
    WHERE status = 'succeeded';

-- 같은 시도 번호의 재요청은 기존 행을 조회한 뒤 응답한다.
CREATE TRIGGER operation_attempt_sequence
BEFORE INSERT ON operation_attempt
WHEN NEW.attempt_no <> COALESCE((
        SELECT MAX(attempt_no) + 1 FROM operation_attempt WHERE operation_key = NEW.operation_key
    ), 0)
    OR (NEW.attempt_no > 0 AND (
        (SELECT status FROM operation WHERE operation_key = NEW.operation_key) <> 'transient-failure'
        OR (SELECT status FROM operation_attempt WHERE operation_key = NEW.operation_key
            AND attempt_no = NEW.attempt_no - 1) <> 'transient-failure'
    ))
BEGIN
    SELECT RAISE(ABORT, 'retry requires the next number and confirmed transient failure');
END;

-- 발행자는 원본 변경과 함께 기록한다. 동일 event_id로 재전송한다.
CREATE TABLE event_outbox (
    producer TEXT NOT NULL,
    event_id TEXT NOT NULL,
    property_id TEXT NOT NULL REFERENCES property(property_id),
    event_type TEXT NOT NULL,
    envelope_json TEXT NOT NULL CHECK (json_valid(envelope_json)),
    created_at TEXT NOT NULL,
    next_attempt_at TEXT NOT NULL,
    delivery_attempts INTEGER NOT NULL DEFAULT 0 CHECK (delivery_attempts >= 0),
    delivered_at TEXT,
    PRIMARY KEY (producer, event_id)
) STRICT;

CREATE INDEX event_outbox_due ON event_outbox(next_attempt_at) WHERE delivered_at IS NULL;

-- 외부 웹훅과 내부 통합 이벤트를 영속 수신한다. 발신 권한·봉투 검증 및
-- 전체 JSON 값의 동등성 비교는 수신 어댑터에서 처리한다.
CREATE TABLE event_inbox (
    producer TEXT NOT NULL,
    event_id TEXT NOT NULL,
    property_id TEXT NOT NULL REFERENCES property(property_id),
    event_type TEXT NOT NULL,
    envelope_json TEXT NOT NULL CHECK (json_valid(envelope_json)),
    received_at TEXT NOT NULL,
    PRIMARY KEY (producer, event_id)
) STRICT;

CREATE TABLE subscriber_receipt (
    subscriber TEXT NOT NULL CHECK (subscriber IN ('readiness', 'room-change')),
    producer TEXT NOT NULL,
    event_id TEXT NOT NULL,
    processed_at TEXT NOT NULL,
    PRIMARY KEY (subscriber, producer, event_id),
    FOREIGN KEY (producer, event_id) REFERENCES event_inbox(producer, event_id)
) STRICT;

-- 수신 영속화, 구독자별 상태 전이, 처리 이력 저장의 트랜잭션 경계는 이벤트 계약을 따른다.
CREATE TABLE reservation_history (
    history_id INTEGER PRIMARY KEY,
    property_id TEXT NOT NULL,
    reservation_id TEXT NOT NULL,
    change_id TEXT,
    operation_key TEXT,
    occurred_at TEXT NOT NULL,
    kind TEXT NOT NULL,
    result TEXT NOT NULL,
    reason TEXT,
    FOREIGN KEY (property_id, reservation_id) REFERENCES arrival(property_id, reservation_id),
    FOREIGN KEY (property_id, reservation_id, change_id)
        REFERENCES change_case(property_id, reservation_id, change_id),
    FOREIGN KEY (property_id, reservation_id, operation_key)
        REFERENCES operation(property_id, reservation_id, operation_key)
) STRICT;

CREATE INDEX reservation_history_timeline
    ON reservation_history(property_id, reservation_id, occurred_at DESC, history_id DESC);

-- 모의 PMS의 예약 원본과 현재 배정. 지점 내부 식별자는 다른 지점에서 재사용할 수 있다.
CREATE TABLE mock_room (
    property_id TEXT NOT NULL REFERENCES property(property_id),
    room_id TEXT NOT NULL,
    label TEXT NOT NULL,
    grade TEXT NOT NULL,
    PRIMARY KEY (property_id, room_id)
) STRICT;

CREATE TABLE mock_reservation (
    property_id TEXT NOT NULL REFERENCES property(property_id),
    reservation_id TEXT NOT NULL,
    reservation_version INTEGER NOT NULL CHECK (reservation_version >= 0),
    assignment_version INTEGER NOT NULL CHECK (assignment_version >= 0),
    status TEXT NOT NULL CHECK (status IN ('confirmed', 'cancelled')),
    required_grade TEXT NOT NULL,
    check_in_at TEXT NOT NULL,
    check_in_date TEXT NOT NULL,
    check_out_date TEXT NOT NULL CHECK (check_in_date < check_out_date),
    observed_at TEXT NOT NULL,
    PRIMARY KEY (property_id, reservation_id)
) STRICT;

-- 배정 단위는 [입실일, 퇴실일). 잘못된 PMS 원본도 시연하도록 import를 허용한다.
-- 승인 경로는 같은 트랜잭션에서 이전 구간 제거, 버전 확인, 새 구간 추가를 수행한다.
CREATE TABLE mock_assignment (
    segment_id INTEGER PRIMARY KEY,
    property_id TEXT NOT NULL,
    reservation_id TEXT NOT NULL,
    room_id TEXT NOT NULL,
    starts_on TEXT NOT NULL,
    ends_on TEXT NOT NULL CHECK (starts_on < ends_on),
    origin TEXT NOT NULL CHECK (origin IN ('import', 'approved')),
    FOREIGN KEY (property_id, reservation_id) REFERENCES mock_reservation(property_id, reservation_id),
    FOREIGN KEY (property_id, room_id) REFERENCES mock_room(property_id, room_id)
) STRICT;
CREATE INDEX mock_assignment_availability ON mock_assignment(property_id, room_id, starts_on, ends_on);

CREATE TRIGGER mock_assignment_check_insert
BEFORE INSERT ON mock_assignment
WHEN NEW.origin = 'approved' AND EXISTS (
    SELECT 1 FROM mock_assignment AS a
    JOIN mock_reservation AS r USING (property_id, reservation_id)
    WHERE a.property_id = NEW.property_id AND r.status = 'confirmed'
      AND (a.room_id = NEW.room_id OR a.reservation_id = NEW.reservation_id)
      AND a.starts_on < NEW.ends_on AND NEW.starts_on < a.ends_on
)
BEGIN
    SELECT RAISE(ABORT, 'assignment conflict');
END;
CREATE TRIGGER mock_assignment_immutable
BEFORE UPDATE ON mock_assignment
BEGIN
    SELECT RAISE(ABORT, 'replace assignment segments in one transaction');
END;

CREATE TABLE mock_room_condition (
    property_id TEXT NOT NULL,
    room_id TEXT NOT NULL,
    cleaned INTEGER NOT NULL CHECK (cleaned IN (0, 1)),
    inspected INTEGER NOT NULL CHECK (inspected IN (0, 1)),
    out_of_service INTEGER NOT NULL CHECK (out_of_service IN (0, 1)),
    assignee_id TEXT,
    source_version INTEGER NOT NULL CHECK (source_version >= 0),
    observed_at TEXT NOT NULL,
    PRIMARY KEY (property_id, room_id),
    FOREIGN KEY (property_id, room_id) REFERENCES mock_room(property_id, room_id)
) STRICT;

CREATE TABLE mock_access_grant (
    property_id TEXT NOT NULL,
    grant_id TEXT NOT NULL,
    reservation_id TEXT NOT NULL,
    assignment_version INTEGER NOT NULL CHECK (assignment_version >= 0),
    room_id TEXT NOT NULL,
    prepare_key TEXT NOT NULL,
    revoke_key TEXT,
    prepared_at TEXT NOT NULL,
    revoked_at TEXT,
    source_version INTEGER NOT NULL CHECK (source_version >= 0),
    PRIMARY KEY (property_id, grant_id),
    UNIQUE (property_id, prepare_key),
    UNIQUE (property_id, revoke_key),
    CHECK ((revoke_key IS NULL) = (revoked_at IS NULL)),
    FOREIGN KEY (property_id, reservation_id) REFERENCES mock_reservation(property_id, reservation_id),
    FOREIGN KEY (property_id, room_id) REFERENCES mock_room(property_id, room_id)
) STRICT;

CREATE TABLE mock_guest_notice (
    property_id TEXT NOT NULL,
    operation_key TEXT NOT NULL,
    reservation_id TEXT NOT NULL,
    assignment_version INTEGER NOT NULL CHECK (assignment_version >= 0),
    room_id TEXT NOT NULL,
    notice_kind TEXT NOT NULL,
    status TEXT NOT NULL CHECK (status IN ('pending', 'succeeded', 'failed')),
    retryable INTEGER CHECK (retryable IN (0, 1)),
    notice_id TEXT,
    dispatched_at TEXT,
    source_version INTEGER NOT NULL CHECK (source_version >= 0),
    PRIMARY KEY (property_id, operation_key),
    UNIQUE (property_id, notice_id),
    UNIQUE (property_id, reservation_id, assignment_version, room_id, notice_kind),
    CHECK ((status = 'failed') = (retryable IS NOT NULL)),
    CHECK ((status = 'succeeded') = (notice_id IS NOT NULL)),
    CHECK ((status = 'succeeded') = (dispatched_at IS NOT NULL)),
    FOREIGN KEY (property_id, reservation_id) REFERENCES mock_reservation(property_id, reservation_id),
    FOREIGN KEY (property_id, room_id) REFERENCES mock_room(property_id, room_id)
) STRICT;

CREATE TABLE mock_housekeeping_alert (
    property_id TEXT NOT NULL,
    operation_key TEXT NOT NULL,
    problem_id TEXT NOT NULL,
    reservation_id TEXT NOT NULL,
    room_id TEXT NOT NULL,
    assignee_id TEXT NOT NULL,
    priority TEXT NOT NULL CHECK (priority IN ('watch', 'urgent')),
    sent_at TEXT NOT NULL,
    PRIMARY KEY (property_id, operation_key),
    UNIQUE (property_id, reservation_id, problem_id, priority),
    FOREIGN KEY (property_id, reservation_id) REFERENCES mock_reservation(property_id, reservation_id),
    FOREIGN KEY (property_id, room_id) REFERENCES mock_room(property_id, room_id)
) STRICT;

-- 시연 표본 및 두 운영 방식의 측정 결과 (TC-19, TC-35, TC-45)
CREATE TABLE evaluation_run (
    run_id TEXT PRIMARY KEY NOT NULL,
    started_at TEXT NOT NULL,
    sample_size INTEGER NOT NULL CHECK (sample_size >= 0)
) STRICT;

CREATE TABLE evaluation_property (
    run_id TEXT NOT NULL REFERENCES evaluation_run,
    property_id TEXT NOT NULL REFERENCES property,
    PRIMARY KEY (run_id, property_id)
) STRICT;

CREATE TABLE evaluation_sample (
    run_id TEXT NOT NULL,
    property_id TEXT NOT NULL,
    reservation_id TEXT NOT NULL,
    check_in_at TEXT NOT NULL,
    cancelled INTEGER NOT NULL CHECK (cancelled IN (0, 1)),
    PRIMARY KEY (run_id, property_id, reservation_id),
    FOREIGN KEY (run_id, property_id) REFERENCES evaluation_property
) STRICT;

CREATE TABLE evaluation_problem (
    run_id TEXT NOT NULL,
    property_id TEXT NOT NULL,
    reservation_id TEXT NOT NULL,
    problem_id TEXT NOT NULL,
    expected_result TEXT NOT NULL,
    PRIMARY KEY (run_id, property_id, reservation_id, problem_id),
    FOREIGN KEY (run_id, property_id, reservation_id) REFERENCES evaluation_sample
) STRICT;

CREATE TABLE evaluation_comparison (
    run_id TEXT NOT NULL REFERENCES evaluation_run,
    comparison_id TEXT NOT NULL,
    exception_fraction REAL NOT NULL CHECK (exception_fraction BETWEEN 0 AND 1),
    review_seconds INTEGER NOT NULL CHECK (review_seconds >= 0),
    method TEXT NOT NULL CHECK (method IN ('full-review', 'exception-review')),
    PRIMARY KEY (run_id, comparison_id)
) STRICT;

CREATE TABLE evaluation_metric (
    run_id TEXT NOT NULL,
    comparison_id TEXT NOT NULL,
    metric TEXT NOT NULL CHECK (metric IN
        ('on-time-readiness', 'review-time-reduction', 'automatic-resolution', 'miss-rate', 'false-alarm-rate')),
    numerator REAL NOT NULL,
    denominator REAL NOT NULL CHECK (denominator >= 0),
    value REAL GENERATED ALWAYS AS (numerator / NULLIF(denominator, 0)) VIRTUAL,
    PRIMARY KEY (run_id, comparison_id, metric),
    FOREIGN KEY (run_id, comparison_id) REFERENCES evaluation_comparison,
    CHECK (metric = 'review-time-reduction' OR numerator BETWEEN 0 AND denominator)
) STRICT;

CREATE TABLE evaluation_case (
    run_id TEXT NOT NULL,
    comparison_id TEXT NOT NULL,
    case_id TEXT NOT NULL,
    property_id TEXT NOT NULL,
    reservation_id TEXT NOT NULL,
    problem_id TEXT,
    notice_id TEXT,
    kind TEXT NOT NULL CHECK (kind IN ('wrong-room-notice', 'miss', 'false-alarm')),
    occurred_at TEXT NOT NULL,
    expected_result TEXT NOT NULL,
    observed_result TEXT NOT NULL,
    PRIMARY KEY (run_id, comparison_id, case_id),
    FOREIGN KEY (run_id, comparison_id) REFERENCES evaluation_comparison,
    FOREIGN KEY (run_id, property_id, reservation_id) REFERENCES evaluation_sample,
    FOREIGN KEY (run_id, property_id, reservation_id, problem_id) REFERENCES evaluation_problem,
    CHECK (kind <> 'wrong-room-notice' OR notice_id IS NOT NULL),
    CHECK (kind <> 'miss' OR problem_id IS NOT NULL),
    CHECK (kind <> 'false-alarm' OR problem_id IS NULL)
) STRICT;

-- 모의 서비스별 명령 접수증. PMS 성공 결과는 확정한 두 버전과 객실을 보존한다.
CREATE TABLE mock_command_receipt (
    service TEXT NOT NULL CHECK (service IN ('pms','housekeeping','access','messaging')),
    property_id TEXT NOT NULL REFERENCES property,
    operation_key TEXT NOT NULL,
    request_json TEXT NOT NULL CHECK (json_valid(request_json)),
    status TEXT NOT NULL CHECK (status IN ('pending','succeeded','failed')),
    retryable INTEGER CHECK (retryable IN (0,1)),
    result_json TEXT CHECK (result_json IS NULL OR json_valid(result_json)),
    last_attempt_no INTEGER NOT NULL DEFAULT 0 CHECK (last_attempt_no >= 0),
    updated_at TEXT NOT NULL,
    PRIMARY KEY (service, property_id, operation_key),
    CHECK ((status = 'failed') = (retryable IS NOT NULL)),
    CHECK (status <> 'succeeded' OR result_json IS NOT NULL)
) STRICT;

CREATE TABLE scheduled_property_check (
    property_id TEXT NOT NULL REFERENCES property,
    check_id TEXT NOT NULL,
    local_date TEXT NOT NULL,
    status TEXT NOT NULL CHECK (status IN ('pending','succeeded','failed')),
    updated_at TEXT NOT NULL,
    PRIMARY KEY (property_id, check_id)
) STRICT;

COMMIT;
```
