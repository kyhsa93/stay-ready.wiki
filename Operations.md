# 운영 및 장애 대응

[사용법](User-Guide)의 로컬 가상 환경을 기준으로 한다. 실행한 터미널에서 프로젝트 이름과 프로필을 확인한다. 값이 비어 있으면 실행 당시 값을 먼저 확인한다.

```sh
docker compose ls
docker compose -p "$project" ps -a
docker compose -p "$project" logs --tail 50 frontend backend
```

| 증상 | 확인 순서 |
|---|---|
| 화면에 접속할 수 없음 | ps에서 공개 포트를 확인한다. 기본 화면은 3000, 가이드 데모는 13001이다. DB와 LocalStack 상태, secret-init의 종료 코드 0, backend와 frontend 상태를 차례로 확인한다. |
| 당일 예약이 없음 | 기본 예제의 최초 기동일과 기존 볼륨 여부를 확인한다. 새 프로젝트에서 다시 실행하면 기존 데이터를 보존할 수 있다. |
| 고장 반영이 늦음 | demo에서 아래 로그의 eventId를 찾고 예약 A를 새로 고친다. 동일 데이터 재기동은 추가 고장을 만들지 않는다. |
| 승인 응답을 받지 못함 | 상세에서 승인 기록과 진행 상태를 조회한다. 결과 확인 전 새 승인을 보내지 않는다. 제안 무효가 확인되면 최신 후보를 다시 연다. |
| 새 안내가 보류됨 | PMS 배정, 기존 권한 회수, 새 권한 발급 순서로 미확인 항목을 찾는다. 발송 결과가 불분명하면 이력부터 확인한다. |

## 사건 전달 확인

시뮬레이션 모드에서만 아래 명령을 실행한다. 로그 공유 전 인증값과 DB 초기화 비밀번호를 제거한다.

```sh
docker compose -p "$project" logs --tail 50 event-generator simulator
```

random에서 계획과 실제 반영을 대조하려면 다음을 실행한다. 계획만 있고 committed가 없으면 원본 반영부터 확인한다. 반영 후에는 전달 시도, 수신 기록, 최종 안내 건수를 구분한다.

```sh
docker compose -p "$project" logs --no-log-prefix --no-color event-generator |
  docker compose -p "$project" exec -T simulator python -m simulator.trace
```

## 격리와 복구

아래 조회는 격리된 내부 발신 이벤트와 구독자 실패를 구분한다. 외부 웹훅 전송 이력은 [사건 추적](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/simulator/trace.md)에서 별도로 확인한다.

```sh
docker compose -p "$project" exec -T database sh -c 'MYSQL_PWD="$MYSQL_PASSWORD" mysql -u stayready stayready' <<'SQL'
SELECT producer,event_id,quarantine_reason FROM event_outbox WHERE quarantine_reason IS NOT NULL;
SELECT subscriber,producer,event_id,attempts,next_attempt_at,quarantined_at FROM subscriber_retry;
SQL
```

동일 ID의 내용 충돌은 원본을 보존하고 발신 기록을 대조한다. 일시적 실패는 의존 서비스 복구 후 예약된 재시도와 성공 이력을 확인한다. 격리된 행을 직접 삭제하거나 상태를 덮어쓰지 않는다. [재처리 검사](Domain-Events)로 충돌 거부와 복구 동작을 재현할 수 있다.

일반 종료는 `docker compose -p "$project" down`이다. 초기 상태가 필요하면 새 프로젝트를 사용한다. 기존 데이터를 지워야 하는 경우에만 [모드별 초기화 범위와 사전 조건](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/simulator/compose.md)을 확인한다.
