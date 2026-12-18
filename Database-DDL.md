# MVP 데이터베이스 DDL

## 현재 서버에 적용하는 순서

최신 [스키마](https://github.com/kyhsa93/stay-ready/blob/main/database/schema.sql)는 알림 조회용 inbox_notifications 인덱스를 포함한다. 기존 볼륨에는 [추가 SQL](https://github.com/kyhsa93/stay-ready/blob/main/database/notification-index.sql)을 적용할 수 있다.

아래 전문은 30개 테이블로 구성된 기준 스키마다. [Compose](https://github.com/kyhsa93/stay-ready/blob/e0aeb5b3745f7f4de810c362d2191524c02006b5/compose.yaml)는 새 볼륨에서 다음 파일을 순서대로 적용한다.

1. [기본 스키마](https://github.com/kyhsa93/stay-ready/blob/e0aeb5b3745f7f4de810c362d2191524c02006b5/database/schema.sql)는 입실 목록과 대기열 인덱스를 포함한다.
2. [수신 재시도](https://github.com/kyhsa93/stay-ready/blob/e0aeb5b3745f7f4de810c362d2191524c02006b5/contracts/events/inbox-retry.sql)와 [미처리 키](https://github.com/kyhsa93/stay-ready/blob/e0aeb5b3745f7f4de810c362d2191524c02006b5/database/pending.sql)를 적용한다. 각 구독자가 처리할 이벤트 키는 수신·처리 기록과 같은 트랜잭션에서 갱신한다.
3. [발신 격리](https://github.com/kyhsa93/stay-ready/blob/e0aeb5b3745f7f4de810c362d2191524c02006b5/contracts/events/outbox-quarantine.sql)로 발신 실패 사유를 보존한다.
4. [두 지점](https://github.com/kyhsa93/stay-ready/blob/e0aeb5b3745f7f4de810c362d2191524c02006b5/database/properties.sql)과 [예제](https://github.com/kyhsa93/stay-ready/blob/e0aeb5b3745f7f4de810c362d2191524c02006b5/database/examples.sql)를 등록한다. 기본 Compose는 기존 볼륨도 기본 지점만 있고 업무 데이터가 비어 있으면 기본 5건을 등록하고 모의 서비스가 예제를 추가해 지점별 20건을 채운다. 상세 조건과 입실일 확인은 [사용법](User-Guide)을 따른다.

## 기존 데이터베이스

전체 초기화 SQL을 다시 실행하지 않는다. 작업 전 백업하고 쓰기 주체를 정지한다. 기준 DDL 전문만 적용한 경우 아래 두 필수 보완 SQL을 각각 한 번 적용한다. 기존 Compose에서 이미 적용했다면 건너뛴다.

```sh
mysql -u root -p stayready < contracts/events/inbox-retry.sql
mysql -u root -p stayready < contracts/events/outbox-quarantine.sql
```

```sql
SHOW TABLES LIKE 'subscriber_retry';
SHOW COLUMNS FROM event_outbox LIKE 'quarantine_reason';
```

각 조회에서 한 행이 나와야 한다. 두 필수 보완 후 기본 테이블은 31개다. 전체 초기화 시에는 미처리 키 테이블까지 32개와 준비 상태 뷰 1개다.

기존 볼륨의 성능 개선은 [대기열 인덱스](https://github.com/kyhsa93/stay-ready/blob/e0aeb5b3745f7f4de810c362d2191524c02006b5/database/queue-indexes.sql)와 [입실 인덱스](https://github.com/kyhsa93/stay-ready/blob/e0aeb5b3745f7f4de810c362d2191524c02006b5/database/arrival-index.sql)를 해당 DB에 적용한다. 미처리 키는 관리자가 트리거·뷰 권한을 확인한 후 [재구성·검증 절차](https://github.com/kyhsa93/stay-ready/blob/e0aeb5b3745f7f4de810c362d2191524c02006b5/tests/README.md)의 #462 절을 따른다. 준비 뷰가 없는 동안은 서버가 기존 수신 이력을 대조한다.

[격리 동작과 검증](Domain-Events)

## 기준 DDL 단독 검증

기준 버전은 **MySQL Community Server 26.10.0.1 (Innovation GA)**이다(2026-12-16 확인). [공식 다운로드](https://dev.mysql.com/downloads/mysql/) · [릴리스 노트](https://dev.mysql.com/doc/relnotes/mysql/26.10/en/)

[DDL 전문](#ddl-전문)을 mvp.sql로 저장하고 전용 빈 데이터베이스에 mysql 클라이언트로 한 번 적용한다. 각 DDL 문이 개별 커밋되므로 적용 실패 시 오류를 수정하고 빈 스키마에서 다시 검증한다.

```sh
mysql -u root -p -e "CREATE DATABASE stayready CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_bin"
mysql -u root -p stayready < mvp.sql
mysql -u root -p stayready -e "SELECT VERSION(); SELECT COUNT(*) FROM information_schema.tables WHERE table_schema=DATABASE() AND table_type='BASE TABLE';"
```

공식 macOS ARM64 26.10.0.1 배포본에서 SQL 전체를 적용해 InnoDB 테이블 30개, 외래 키 39개, 트리거 3개 생성을 확인했다. 해당 배포본의 SELECT VERSION() 결과는 26.10.0이다. 지점 현지 숙박일은 DATE, 순간 시각은 UTC로 변환한 DATETIME(6)에 저장한다. 각 쓰기 연결은 READ COMMITTED와 엄격 SQL 모드를 사용한다. 모의 PMS에서 동일 예약 또는 객실에 영향을 주는 배정 생성·교체·예약 취소는 트랜잭션 시작 시 해당 예약 행과 객실 행을 일정한 순서로 잠근 뒤 최신 상태를 재조회한다. 교착으로 롤백되면 전체 트랜잭션을 같은 작업 키로 재시도한다. 재시도 작업을 생성할 때도 먼저 부모 operation 행을 잠근다. 조건부 유일성은 활성 행에만 1을 반환하는 생성 열과 UNIQUE 인덱스로 보장한다.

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
SET SESSION TRANSACTION ISOLATION LEVEL READ COMMITTED;
SET SESSION time_zone = '+00:00';

-- StayReady가 보유한 예약 투영이다. PMS의 원본 예약·배정과 독립적으로 갱신한다.
CREATE TABLE property (
    property_id VARCHAR(128) PRIMARY KEY NOT NULL,
    name VARCHAR(128) NOT NULL,
    time_zone VARCHAR(128) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE arrival (
    property_id VARCHAR(128) NOT NULL,
    reservation_id VARCHAR(128) NOT NULL,
    reservation_version BIGINT NOT NULL CHECK (reservation_version >= 0),
    assignment_version BIGINT CHECK (assignment_version >= 0),
    room_id VARCHAR(128),
    required_room_grade VARCHAR(128) NOT NULL,
    check_in_at DATETIME(6) NOT NULL,
    check_in_date DATE NOT NULL,
    check_out_date DATE NOT NULL,
    reservation_status VARCHAR(128) NOT NULL CHECK (reservation_status IN ('confirmed','cancelled')),
    readiness VARCHAR(128) NOT NULL CHECK (readiness IN ('ready','not-ready','excluded')),
    priority VARCHAR(128) NOT NULL CHECK (priority IN ('normal','watch','urgent')),
    last_checked_at DATETIME(6),
    check_generation BIGINT NOT NULL DEFAULT 0 CHECK (check_generation >= 0),
    row_version BIGINT NOT NULL DEFAULT 0 CHECK (row_version >= 0),
    PRIMARY KEY (property_id, reservation_id),
    CHECK (check_in_date < check_out_date),
    CHECK (reservation_status <> 'cancelled' OR readiness = 'excluded'),
    FOREIGN KEY (property_id) REFERENCES property(property_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
CREATE INDEX arrival_dashboard ON arrival(property_id, check_in_date, priority, check_in_at, reservation_id);

CREATE TABLE readiness_check (
    check_id VARCHAR(128) PRIMARY KEY NOT NULL,
    property_id VARCHAR(128) NOT NULL,
    reservation_id VARCHAR(128) NOT NULL,
    generation BIGINT NOT NULL CHECK (generation > 0),
    trigger_kind VARCHAR(128) NOT NULL CHECK (trigger_kind IN ('manual','scheduled','event','final')),
    request_key VARCHAR(128),
    assignment_version BIGINT CHECK (assignment_version >= 0),
    notice_id VARCHAR(128),
    requested_at DATETIME(6) NOT NULL,
    finished_at DATETIME(6),
    status VARCHAR(128) NOT NULL CHECK (status IN ('pending','completed','failed','superseded')),
    verdict VARCHAR(128) CHECK (verdict IN ('ready','not-ready','excluded')),
    error_code VARCHAR(128),
    superseded_by VARCHAR(128),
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
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE condition_observation (
    check_id VARCHAR(128) NOT NULL,
    condition_kind VARCHAR(128) NOT NULL CHECK (condition_kind IN ('reservation','assignment','housekeeping','access','notice')),
    status VARCHAR(128) NOT NULL CHECK (status IN ('met','unmet','unknown')),
    reason_code VARCHAR(128),
    source_id VARCHAR(128),
    source_version BIGINT CHECK (source_version >= 0),
    observed_at DATETIME(6) NOT NULL,
    last_confirmed_at DATETIME(6),
    evidence_json JSON,
    PRIMARY KEY (check_id, condition_kind),
    CHECK (status = 'met' OR reason_code IS NOT NULL),
    FOREIGN KEY (check_id) REFERENCES readiness_check(check_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE readiness_problem (
    problem_id VARCHAR(128) PRIMARY KEY NOT NULL,
    property_id VARCHAR(128) NOT NULL,
    reservation_id VARCHAR(128) NOT NULL,
    target_key VARCHAR(128) NOT NULL,
    reason_code VARCHAR(128) NOT NULL,
    opened_at DATETIME(6) NOT NULL,
    closed_at DATETIME(6),
    UNIQUE (property_id, reservation_id, problem_id),
    FOREIGN KEY (property_id, reservation_id) REFERENCES arrival(property_id, reservation_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
ALTER TABLE readiness_problem
    ADD COLUMN one_open_problem_flag TINYINT GENERATED ALWAYS AS
        (CASE WHEN closed_at IS NULL THEN 1 ELSE NULL END) VIRTUAL,
    ADD UNIQUE INDEX one_open_problem (property_id, reservation_id, target_key, reason_code, one_open_problem_flag);

CREATE TABLE change_case (
    change_id VARCHAR(128) PRIMARY KEY NOT NULL,
    property_id VARCHAR(128) NOT NULL,
    reservation_id VARCHAR(128) NOT NULL,
    problem_id VARCHAR(128) NOT NULL UNIQUE,
    original_room_id VARCHAR(128),
    stage VARCHAR(128) NOT NULL CHECK (stage IN ('review','awaiting-confirmations','preparing-access',
        'dispatching-notice','rechecking','completed','blocked','cancelled')),
    blocked_reason VARCHAR(128),
    confirmed_assignment_version BIGINT CHECK (confirmed_assignment_version >= 0),
    notice_id VARCHAR(128),
    last_applied_generation BIGINT NOT NULL DEFAULT 0 CHECK (last_applied_generation >= 0),
    row_version BIGINT NOT NULL DEFAULT 0 CHECK (row_version >= 0),
    created_at DATETIME(6) NOT NULL,
    updated_at DATETIME(6) NOT NULL,
    UNIQUE (property_id, reservation_id, change_id),
    FOREIGN KEY (property_id, reservation_id, problem_id)
        REFERENCES readiness_problem(property_id, reservation_id, problem_id),
    CHECK ((stage = 'blocked') = (blocked_reason IS NOT NULL))
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE room_proposal (
    proposal_id VARCHAR(128) PRIMARY KEY NOT NULL,
    change_id VARCHAR(128) NOT NULL,
    room_id VARCHAR(128) NOT NULL,
    room_label VARCHAR(128) NOT NULL,
    expected_reservation_version BIGINT NOT NULL CHECK (expected_reservation_version >= 0),
    check_in_date DATE NOT NULL,
    check_out_date DATE NOT NULL,
    proposed_at DATETIME(6) NOT NULL,
    status VARCHAR(128) NOT NULL CHECK (status IN ('pending','approved','invalidated','superseded')),
    invalidation_reason VARCHAR(128),
    CHECK (check_in_date < check_out_date),
    CHECK (status NOT IN ('invalidated','superseded') OR invalidation_reason IS NOT NULL),
    FOREIGN KEY (change_id) REFERENCES change_case(change_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
ALTER TABLE room_proposal
    ADD COLUMN one_approved_proposal_flag TINYINT GENERATED ALWAYS AS
        (CASE WHEN status = 'approved' THEN 1 ELSE NULL END) VIRTUAL,
    ADD UNIQUE INDEX one_approved_proposal (change_id, one_approved_proposal_flag);

-- superseded 이후에도 최초의 승인 URI·승인자·시각을 조회한다.
CREATE TABLE proposal_approval (
    proposal_id VARCHAR(128) PRIMARY KEY NOT NULL,
    approved_by VARCHAR(128) NOT NULL,
    approved_at DATETIME(6) NOT NULL,
    FOREIGN KEY (proposal_id) REFERENCES room_proposal(proposal_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

-- 외부 명령을 예약하는 트랜잭션에 작업 행을 함께 삽입한다.
CREATE TABLE operation (
    operation_key VARCHAR(128) PRIMARY KEY,
    property_id VARCHAR(128) NOT NULL,
    reservation_id VARCHAR(128) NOT NULL,
    change_id VARCHAR(128),
    kind VARCHAR(128) NOT NULL CHECK (kind IN (
        'assignment-change', 'access-revocation', 'access-grant',
        'guest-notice', 'housekeeping-alert'
    )),
    basis_version BIGINT NOT NULL CHECK (basis_version >= 0),
    -- 제안 ID, 권한 ID, 확정 객실 ID 또는 문제 ID와 알림 단계의 정규화된 조합.
    target_ref VARCHAR(128) NOT NULL,
    request_json JSON NOT NULL,
    status VARCHAR(128) NOT NULL DEFAULT 'scheduled' CHECK (status IN (
        'scheduled', 'in-flight', 'unknown', 'succeeded',
        'transient-failure', 'permanent-failure', 'cancelled'
    )),
    result_json JSON,
    created_at DATETIME(6) NOT NULL,
    updated_at DATETIME(6) NOT NULL,
    UNIQUE (property_id, reservation_id, kind, basis_version, target_ref),
    UNIQUE (property_id, reservation_id, operation_key),
    FOREIGN KEY (property_id, reservation_id) REFERENCES arrival(property_id, reservation_id),
    FOREIGN KEY (property_id, reservation_id, change_id)
        REFERENCES change_case(property_id, reservation_id, change_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE INDEX operation_dispatch_queue ON operation(status, created_at);

CREATE TABLE operation_attempt (
    operation_key VARCHAR(128) NOT NULL,
    attempt_no BIGINT NOT NULL CHECK (attempt_no >= 0),
    status VARCHAR(128) NOT NULL CHECK (status IN (
        'scheduled', 'in-flight', 'unknown', 'succeeded',
        'transient-failure', 'permanent-failure', 'cancelled'
    )),
    scheduled_at DATETIME(6) NOT NULL,
    handed_off_at DATETIME(6),
    finished_at DATETIME(6),
    reason_code VARCHAR(128),
    PRIMARY KEY (operation_key, attempt_no),
    FOREIGN KEY (operation_key) REFERENCES operation(operation_key)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

ALTER TABLE operation_attempt
    ADD COLUMN operation_one_active_attempt_flag TINYINT GENERATED ALWAYS AS
        (CASE WHEN status IN ('scheduled', 'in-flight', 'unknown') THEN 1 ELSE NULL END) VIRTUAL,
    ADD UNIQUE INDEX operation_one_active_attempt (operation_key, operation_one_active_attempt_flag);
ALTER TABLE operation_attempt
    ADD COLUMN operation_one_successful_attempt_flag TINYINT GENERATED ALWAYS AS
        (CASE WHEN status = 'succeeded' THEN 1 ELSE NULL END) VIRTUAL,
    ADD UNIQUE INDEX operation_one_successful_attempt (operation_key, operation_one_successful_attempt_flag);

-- 같은 시도 번호의 재요청은 기존 행을 조회한 뒤 응답한다.
DELIMITER $$
CREATE TRIGGER operation_attempt_sequence BEFORE INSERT ON operation_attempt
FOR EACH ROW
BEGIN
    DECLARE parent_status VARCHAR(128);
    DECLARE next_no BIGINT;
    SELECT status INTO parent_status FROM operation
        WHERE operation_key = NEW.operation_key FOR UPDATE;
    SELECT COALESCE(MAX(attempt_no) + 1, 0) INTO next_no
        FROM operation_attempt WHERE operation_key = NEW.operation_key;
    IF NEW.attempt_no <> next_no OR (next_no > 0 AND
        (parent_status <> 'transient-failure' OR NOT EXISTS (
            SELECT 1 FROM operation_attempt WHERE operation_key = NEW.operation_key
              AND attempt_no = next_no - 1 AND status = 'transient-failure'
        ))) THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'invalid retry sequence or prior outcome';
    END IF;
END$$
DELIMITER ;

-- 발행자는 원본 변경과 함께 기록한다. 동일 event_id로 재전송한다.
CREATE TABLE event_outbox (
    producer VARCHAR(128) NOT NULL,
    event_id VARCHAR(128) NOT NULL,
    property_id VARCHAR(128) NOT NULL,
    event_type VARCHAR(128) NOT NULL,
    envelope_json JSON NOT NULL,
    created_at DATETIME(6) NOT NULL,
    next_attempt_at DATETIME(6) NOT NULL,
    delivery_attempts BIGINT NOT NULL DEFAULT 0 CHECK (delivery_attempts >= 0),
    delivered_at DATETIME(6),
    PRIMARY KEY (producer, event_id),
    FOREIGN KEY (property_id) REFERENCES property(property_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE INDEX event_outbox_due ON event_outbox(delivered_at, next_attempt_at);

-- 외부 웹훅과 내부 통합 이벤트를 영속 수신한다. 발신 권한·봉투 검증 및
-- 전체 JSON 값의 동등성 비교는 수신 어댑터에서 처리한다.
CREATE TABLE event_inbox (
    producer VARCHAR(128) NOT NULL,
    event_id VARCHAR(128) NOT NULL,
    property_id VARCHAR(128) NOT NULL,
    event_type VARCHAR(128) NOT NULL,
    envelope_json JSON NOT NULL,
    received_at DATETIME(6) NOT NULL,
    PRIMARY KEY (producer, event_id),
    FOREIGN KEY (property_id) REFERENCES property(property_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE subscriber_receipt (
    subscriber VARCHAR(128) NOT NULL CHECK (subscriber IN ('readiness', 'room-change')),
    producer VARCHAR(128) NOT NULL,
    event_id VARCHAR(128) NOT NULL,
    processed_at DATETIME(6) NOT NULL,
    PRIMARY KEY (subscriber, producer, event_id),
    FOREIGN KEY (producer, event_id) REFERENCES event_inbox(producer, event_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

-- 수신 영속화, 구독자별 상태 전이, 처리 이력 저장의 트랜잭션 경계는 이벤트 계약을 따른다.
CREATE TABLE reservation_history (
    history_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    property_id VARCHAR(128) NOT NULL,
    reservation_id VARCHAR(128) NOT NULL,
    change_id VARCHAR(128),
    operation_key VARCHAR(128),
    occurred_at DATETIME(6) NOT NULL,
    kind VARCHAR(128) NOT NULL,
    result VARCHAR(128) NOT NULL,
    reason TEXT,
    FOREIGN KEY (property_id, reservation_id) REFERENCES arrival(property_id, reservation_id),
    FOREIGN KEY (property_id, reservation_id, change_id)
        REFERENCES change_case(property_id, reservation_id, change_id),
    FOREIGN KEY (property_id, reservation_id, operation_key)
        REFERENCES operation(property_id, reservation_id, operation_key)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE INDEX reservation_history_timeline
    ON reservation_history(property_id, reservation_id, occurred_at DESC, history_id DESC);

-- 모의 PMS의 예약 원본과 현재 배정. 지점 내부 식별자는 다른 지점에서 재사용할 수 있다.
CREATE TABLE mock_room (
    property_id VARCHAR(128) NOT NULL,
    room_id VARCHAR(128) NOT NULL,
    label VARCHAR(128) NOT NULL,
    grade VARCHAR(128) NOT NULL,
    PRIMARY KEY (property_id, room_id),
    FOREIGN KEY (property_id) REFERENCES property(property_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE mock_reservation (
    property_id VARCHAR(128) NOT NULL,
    reservation_id VARCHAR(128) NOT NULL,
    reservation_version BIGINT NOT NULL CHECK (reservation_version >= 0),
    assignment_version BIGINT NOT NULL CHECK (assignment_version >= 0),
    status VARCHAR(128) NOT NULL CHECK (status IN ('confirmed', 'cancelled')),
    required_grade VARCHAR(128) NOT NULL,
    check_in_at DATETIME(6) NOT NULL,
    check_in_date DATE NOT NULL,
    check_out_date DATE NOT NULL,
    CHECK (check_in_date < check_out_date),
    observed_at DATETIME(6) NOT NULL,
    PRIMARY KEY (property_id, reservation_id),
    FOREIGN KEY (property_id) REFERENCES property(property_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

-- 배정 단위는 [입실일, 퇴실일). 잘못된 PMS 원본도 시연하도록 import를 허용한다.
-- 승인 경로는 같은 트랜잭션에서 이전 구간 제거, 버전 확인, 새 구간 추가를 수행한다.
CREATE TABLE mock_assignment (
    segment_id BIGINT AUTO_INCREMENT PRIMARY KEY,
    property_id VARCHAR(128) NOT NULL,
    reservation_id VARCHAR(128) NOT NULL,
    room_id VARCHAR(128) NOT NULL,
    starts_on DATE NOT NULL,
    ends_on DATE NOT NULL,
    CHECK (starts_on < ends_on),
    origin VARCHAR(128) NOT NULL CHECK (origin IN ('import', 'approved')),
    FOREIGN KEY (property_id, reservation_id) REFERENCES mock_reservation(property_id, reservation_id),
    FOREIGN KEY (property_id, room_id) REFERENCES mock_room(property_id, room_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
CREATE INDEX mock_assignment_availability ON mock_assignment(property_id, room_id, starts_on, ends_on);

DELIMITER $$
CREATE TRIGGER mock_assignment_check_insert BEFORE INSERT ON mock_assignment
FOR EACH ROW
BEGIN
    DECLARE locked_id VARCHAR(128);
    SELECT reservation_id INTO locked_id FROM mock_reservation
        WHERE property_id = NEW.property_id AND reservation_id = NEW.reservation_id FOR UPDATE;
    SELECT room_id INTO locked_id FROM mock_room
        WHERE property_id = NEW.property_id AND room_id = NEW.room_id FOR UPDATE;
    IF NEW.origin = 'approved' AND EXISTS (
        SELECT 1 FROM mock_assignment a
        JOIN mock_reservation r USING (property_id, reservation_id)
        WHERE a.property_id = NEW.property_id AND r.status = 'confirmed'
          AND (a.room_id = NEW.room_id OR a.reservation_id = NEW.reservation_id)
          AND a.starts_on < NEW.ends_on AND NEW.starts_on < a.ends_on
    ) THEN
        SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'assignment conflict';
    END IF;
END$$
CREATE TRIGGER mock_assignment_immutable BEFORE UPDATE ON mock_assignment
FOR EACH ROW
    SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'replace assignment segments in one transaction'$$
DELIMITER ;

CREATE TABLE mock_room_condition (
    property_id VARCHAR(128) NOT NULL,
    room_id VARCHAR(128) NOT NULL,
    cleaned BIGINT NOT NULL CHECK (cleaned IN (0, 1)),
    inspected BIGINT NOT NULL CHECK (inspected IN (0, 1)),
    out_of_service BIGINT NOT NULL CHECK (out_of_service IN (0, 1)),
    assignee_id VARCHAR(128),
    source_version BIGINT NOT NULL CHECK (source_version >= 0),
    observed_at DATETIME(6) NOT NULL,
    PRIMARY KEY (property_id, room_id),
    FOREIGN KEY (property_id, room_id) REFERENCES mock_room(property_id, room_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE mock_access_grant (
    property_id VARCHAR(128) NOT NULL,
    grant_id VARCHAR(128) NOT NULL,
    reservation_id VARCHAR(128) NOT NULL,
    assignment_version BIGINT NOT NULL CHECK (assignment_version >= 0),
    room_id VARCHAR(128) NOT NULL,
    prepare_key VARCHAR(128) NOT NULL,
    revoke_key VARCHAR(128),
    prepared_at DATETIME(6) NOT NULL,
    revoked_at DATETIME(6),
    source_version BIGINT NOT NULL CHECK (source_version >= 0),
    PRIMARY KEY (property_id, grant_id),
    UNIQUE (property_id, prepare_key),
    UNIQUE (property_id, revoke_key),
    CHECK ((revoke_key IS NULL) = (revoked_at IS NULL)),
    FOREIGN KEY (property_id, reservation_id) REFERENCES mock_reservation(property_id, reservation_id),
    FOREIGN KEY (property_id, room_id) REFERENCES mock_room(property_id, room_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE mock_guest_notice (
    property_id VARCHAR(128) NOT NULL,
    operation_key VARCHAR(128) NOT NULL,
    reservation_id VARCHAR(128) NOT NULL,
    assignment_version BIGINT NOT NULL CHECK (assignment_version >= 0),
    room_id VARCHAR(128) NOT NULL,
    notice_kind VARCHAR(128) NOT NULL,
    status VARCHAR(128) NOT NULL CHECK (status IN ('pending', 'succeeded', 'failed')),
    retryable BIGINT CHECK (retryable IN (0, 1)),
    notice_id VARCHAR(128),
    dispatched_at DATETIME(6),
    source_version BIGINT NOT NULL CHECK (source_version >= 0),
    PRIMARY KEY (property_id, operation_key),
    UNIQUE (property_id, notice_id),
    UNIQUE (property_id, reservation_id, assignment_version, room_id, notice_kind),
    CHECK ((status = 'failed') = (retryable IS NOT NULL)),
    CHECK ((status = 'succeeded') = (notice_id IS NOT NULL)),
    CHECK ((status = 'succeeded') = (dispatched_at IS NOT NULL)),
    FOREIGN KEY (property_id, reservation_id) REFERENCES mock_reservation(property_id, reservation_id),
    FOREIGN KEY (property_id, room_id) REFERENCES mock_room(property_id, room_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE mock_housekeeping_alert (
    property_id VARCHAR(128) NOT NULL,
    operation_key VARCHAR(128) NOT NULL,
    problem_id VARCHAR(128) NOT NULL,
    reservation_id VARCHAR(128) NOT NULL,
    room_id VARCHAR(128) NOT NULL,
    assignee_id VARCHAR(128) NOT NULL,
    priority VARCHAR(128) NOT NULL CHECK (priority IN ('watch', 'urgent')),
    sent_at DATETIME(6) NOT NULL,
    PRIMARY KEY (property_id, operation_key),
    UNIQUE (property_id, reservation_id, problem_id, priority),
    FOREIGN KEY (property_id, reservation_id) REFERENCES mock_reservation(property_id, reservation_id),
    FOREIGN KEY (property_id, room_id) REFERENCES mock_room(property_id, room_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

-- 시연 표본 및 두 운영 방식의 측정 결과 (TC-19, TC-35, TC-45)
CREATE TABLE evaluation_run (
    run_id VARCHAR(128) PRIMARY KEY NOT NULL,
    started_at DATETIME(6) NOT NULL,
    sample_size BIGINT NOT NULL CHECK (sample_size >= 0)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE evaluation_property (
    run_id VARCHAR(128) NOT NULL,
    property_id VARCHAR(128) NOT NULL,
    PRIMARY KEY (run_id, property_id),
    FOREIGN KEY (run_id) REFERENCES evaluation_run(run_id),
    FOREIGN KEY (property_id) REFERENCES property(property_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE evaluation_sample (
    run_id VARCHAR(128) NOT NULL,
    property_id VARCHAR(128) NOT NULL,
    reservation_id VARCHAR(128) NOT NULL,
    check_in_at DATETIME(6) NOT NULL,
    cancelled BIGINT NOT NULL CHECK (cancelled IN (0, 1)),
    PRIMARY KEY (run_id, property_id, reservation_id),
    FOREIGN KEY (run_id, property_id) REFERENCES evaluation_property(run_id, property_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE evaluation_problem (
    run_id VARCHAR(128) NOT NULL,
    property_id VARCHAR(128) NOT NULL,
    reservation_id VARCHAR(128) NOT NULL,
    problem_id VARCHAR(128) NOT NULL,
    expected_result TEXT NOT NULL,
    PRIMARY KEY (run_id, property_id, reservation_id, problem_id),
    FOREIGN KEY (run_id, property_id, reservation_id) REFERENCES evaluation_sample(run_id, property_id, reservation_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE evaluation_comparison (
    run_id VARCHAR(128) NOT NULL,
    comparison_id VARCHAR(128) NOT NULL,
    exception_fraction DOUBLE NOT NULL CHECK (exception_fraction BETWEEN 0 AND 1),
    review_seconds BIGINT NOT NULL CHECK (review_seconds >= 0),
    method VARCHAR(128) NOT NULL CHECK (method IN ('full-review', 'exception-review')),
    PRIMARY KEY (run_id, comparison_id),
    FOREIGN KEY (run_id) REFERENCES evaluation_run(run_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE evaluation_metric (
    run_id VARCHAR(128) NOT NULL,
    comparison_id VARCHAR(128) NOT NULL,
    metric VARCHAR(128) NOT NULL CHECK (metric IN
        ('on-time-readiness', 'review-time-reduction', 'automatic-resolution', 'miss-rate', 'false-alarm-rate')),
    numerator DOUBLE NOT NULL,
    denominator DOUBLE NOT NULL CHECK (denominator >= 0),
    value DOUBLE GENERATED ALWAYS AS (numerator / NULLIF(denominator, 0)) VIRTUAL,
    PRIMARY KEY (run_id, comparison_id, metric),
    FOREIGN KEY (run_id, comparison_id) REFERENCES evaluation_comparison(run_id, comparison_id),
    CHECK (metric = 'review-time-reduction' OR numerator BETWEEN 0 AND denominator)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE evaluation_case (
    run_id VARCHAR(128) NOT NULL,
    comparison_id VARCHAR(128) NOT NULL,
    case_id VARCHAR(128) NOT NULL,
    property_id VARCHAR(128) NOT NULL,
    reservation_id VARCHAR(128) NOT NULL,
    problem_id VARCHAR(128),
    notice_id VARCHAR(128),
    kind VARCHAR(128) NOT NULL CHECK (kind IN ('wrong-room-notice', 'miss', 'false-alarm')),
    occurred_at DATETIME(6) NOT NULL,
    expected_result TEXT NOT NULL,
    observed_result TEXT NOT NULL,
    PRIMARY KEY (run_id, comparison_id, case_id),
    FOREIGN KEY (run_id, comparison_id) REFERENCES evaluation_comparison(run_id, comparison_id),
    FOREIGN KEY (run_id, property_id, reservation_id) REFERENCES evaluation_sample(run_id, property_id, reservation_id),
    FOREIGN KEY (run_id, property_id, reservation_id, problem_id) REFERENCES evaluation_problem(run_id, property_id, reservation_id, problem_id),
    CHECK (kind <> 'wrong-room-notice' OR notice_id IS NOT NULL),
    CHECK (kind <> 'miss' OR problem_id IS NOT NULL),
    CHECK (kind <> 'false-alarm' OR problem_id IS NULL)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

-- 모의 서비스별 명령 접수증. PMS 성공 결과는 확정한 두 버전과 객실을 보존한다.
CREATE TABLE mock_command_receipt (
    service VARCHAR(128) NOT NULL CHECK (service IN ('pms','housekeeping','access','messaging')),
    property_id VARCHAR(128) NOT NULL,
    operation_key VARCHAR(128) NOT NULL,
    request_json JSON NOT NULL,
    status VARCHAR(128) NOT NULL CHECK (status IN ('pending','succeeded','failed')),
    retryable BIGINT CHECK (retryable IN (0,1)),
    result_json JSON,
    last_attempt_no BIGINT NOT NULL DEFAULT 0 CHECK (last_attempt_no >= 0),
    updated_at DATETIME(6) NOT NULL,
    PRIMARY KEY (service, property_id, operation_key),
    CHECK ((status = 'failed') = (retryable IS NOT NULL)),
    CHECK (status <> 'succeeded' OR result_json IS NOT NULL),
    FOREIGN KEY (property_id) REFERENCES property(property_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;

CREATE TABLE scheduled_property_check (
    property_id VARCHAR(128) NOT NULL,
    check_id VARCHAR(128) NOT NULL,
    local_date DATE NOT NULL,
    status VARCHAR(128) NOT NULL CHECK (status IN ('pending','succeeded','failed')),
    updated_at DATETIME(6) NOT NULL,
    PRIMARY KEY (property_id, check_id),
    FOREIGN KEY (property_id) REFERENCES property(property_id)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_bin;
```
