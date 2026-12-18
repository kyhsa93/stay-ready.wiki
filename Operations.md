# 운영 및 장애 대응

[사용법](User-Guide)의 로컬 가상 환경을 기준으로 한다. 실행한 터미널에서 프로젝트 이름을 확인한다. 값이 비어 있으면 실행 당시 값을 먼저 확인한다.

```sh
docker compose ls
docker compose -p "$project" ps -a
docker compose -p "$project" logs --tail 50 frontend backend
```

| 증상 | 확인 순서 |
|---|---|
| 화면에 접속할 수 없음 | ps에서 공개 포트를 확인한다. 기본 화면은 3000, 가이드 데모는 13001이다. DB와 LocalStack의 정상 상태, simulator와 backend, frontend 상태를 차례로 확인한다. |
| 당일 예약이 없음 | 필터를 해제한 뒤 [사용법](User-Guide)의 예제 진단으로 날짜와 누락을 확인한다. 일반 DB에 기본 지점과 성공한 정기 검사 외의 데이터가 있으면 자동 등록하지 않는다. 새 프로젝트에서 다시 실행하면 기존 데이터를 보존할 수 있다. |
| 기본 예제에서 재검사 중이 계속 표시됨 | `simulator`와 `backend`의 상태를 확인한다. 예제 원본이 없는 구버전 볼륨은 그대로 두고 [새 프로젝트](User-Guide)로 재현한다. |
| 준비 상태에 확인 정보 만료가 표시됨 | 마지막 검사 시각과 모의 서비스 상태를 확인한다. 매분 갱신되며 원본 관측이 120초 이상 지나면 준비 완료가 해제된다. |
| 고장 반영이 늦음 | demo에서 아래 로그의 eventId를 찾고 예약 A를 새로 고친다. 동일 데이터 재기동은 추가 고장을 만들지 않는다. |
| 승인 응답을 받지 못함 | 상세에서 승인 기록과 진행 상태를 조회한다. 결과 확인 전 새 승인을 보내지 않는다. 제안 무효가 확인되면 최신 후보를 다시 연다. |
| 새 안내가 보류됨 | PMS 배정, 기존 권한 회수, 새 권한 발급 순서로 미확인 항목을 찾는다. 발송 결과가 불분명하면 이력부터 확인한다. |

## network not found로 기동이 중단될 때

이전 버전의 격리 테스트 전용 컨테이너가 사라진 네트워크를 참조할 수 있다. 최신 코드에서 프로젝트 이름과 정리 대상을 먼저 확인한다. 일반 예제는 아래와 같이 한 번 정리한다. 기본 프로젝트를 사용했다면 각 명령에서 `-p "$project"`를 생략한다.

```sh
docker compose -p "$project" ps -a
docker compose -p "$project" down --remove-orphans
docker compose -p "$project" up --build --wait
```

같은 프로젝트에서 구성에 없는 컨테이너도 제거된다. 볼륨은 유지한다. 이후 일반 실행에는 `up`과 `down`만 사용한다. 격리 테스트에서는 [테스트 구성](Compose-Simulation) 파일 두 개를 모든 명령에 지정한다.

## LocalStack 초기화와 재시작

LocalStack 한 개에서 `ready.d/local_secret.py`가 기동할 때마다 가상 시크릿을 등록한다. 내부 상태 검사에서 Secrets Manager 준비와 훅 성공을 확인하면 서버와 모의 서비스가 시작된다. 서버는 프로세스당 한 번만 시크릿을 읽는다. 상태 검사에서는 Secrets Manager API를 호출하지 않는다.

운영자 토큰을 바꾸면 같은 프로젝트에서 아래의 전체 기동 명령으로 설정을 갱신한다. LocalStack 교체 후 서버도 재시작한다. `restart --no-deps localstack`으로 LocalStack만 재시작해도 Compose 설정이 자동으로 복원된다. 이미 실행 중인 서버는 기존 값을 계속 사용한다. 서버도 재시작하려면 먼저 LocalStack의 정상 상태를 확인한다. 이전 버전의 `secret-init`이 남아 있다면 같은 프로젝트의 컨테이너 목록을 확인하고 위의 `down --remove-orphans` 절차를 한 번 실행한다.

[사용법](User-Guide)에서 사용한 터미널에서 기존 프로젝트 이름과 DB 비밀번호를 유지한 채 실행한다. 프로젝트 이름을 직접 지정하지 않았다면 각 명령에서 `-p "$project"`를 생략한다.

```sh
docker compose -p "$project" up --wait
docker compose -p "$project" ps -a
curl -fsS "http://127.0.0.1:${FRONTEND_PORT:-3000}/api/v1/properties"
```

훅이 실패하면 LocalStack은 `unhealthy`가 되고 새 서버와 모의 서비스의 기동이 차단된다. `docker compose -p "$project" logs localstack`에서 초기화 오류를 확인한다. 설정을 수정하고 같은 프로젝트에서 다시 기동한다. DB 볼륨은 유지한다. LocalStack에서만 변경한 값은 재시작 시 유지되지 않는다. 로그를 공유할 때는 시크릿 원문과 비밀번호를 제거한다.

화면의 healthy는 페이지 응답 여부를 뜻한다. `docker compose -p "$project" exec -T frontend node /check-api.mjs`로 실제 지점 API를 한 번 확인한다. 401은 토큰, 403은 지점 접근 권한, 502는 서버 연결을 확인한다.

## 입실 검사 교착 복구

MySQL 1213과 SQLSTATE 40001로 검사 완료 트랜잭션이 롤백되면 수집한 근거를 재사용해 최초 포함 최대 3회 시도한다. 한도 도달 경고가 있으면 해당 검사 ID로 readiness_check 상태를 확인한다. 정기 검사는 요청 후 60초 이상 pending이면 작업자가 다시 처리할 수 있다. 최신 세대가 있으면 이전 검사는 superseded로 종료되며 superseded_by로 후속 검사를 확인할 수 있다.

## 사건 전달 확인

시뮬레이션 모드에서만 아래 명령을 실행한다. 로그 공유 전 인증값과 DB 초기화 비밀번호를 제거한다.

```sh
sh tools/simulation.sh "$project" logs --tail 50 event-generator simulator
```

random에서 계획과 실제 반영을 대조하려면 다음을 실행한다. 계획만 있고 committed가 없으면 원본 반영부터 확인한다. 반영 후에는 전달 시도, 수신 기록, 최종 안내 건수를 구분한다.

```sh
sh tools/simulation.sh "$project" logs --no-log-prefix --no-color event-generator |
  sh tools/simulation.sh "$project" exec -T simulator python -m simulator.trace
```

## 격리와 복구

아래 조회는 격리된 내부 발신 이벤트와 구독자 실패를 구분한다. 외부 웹훅 전송 이력은 [사건 추적](https://github.com/kyhsa93/stay-ready/blob/fbe8ca0ce8f82c6dafa191e92eb2cf52b1184ea9/simulator/trace.md)에서 별도로 확인한다.

```sh
docker compose -p "$project" exec -T database sh -c 'MYSQL_PWD="$MYSQL_PASSWORD" mysql -u stayready stayready' <<'SQL'
SELECT producer,event_id,quarantine_reason FROM event_outbox WHERE quarantine_reason IS NOT NULL;
SELECT subscriber,producer,event_id,attempts,next_attempt_at,quarantined_at FROM subscriber_retry;
SQL
```

동일 ID의 내용 충돌은 원본을 보존하고 발신 기록을 대조한다. 일시적 실패는 의존 서비스 복구 후 예약된 재시도와 성공 이력을 확인한다. 격리된 행을 직접 삭제하거나 상태를 덮어쓰지 않는다. [재처리 검사](Domain-Events)로 충돌 거부와 복구 동작을 재현할 수 있다.

일반 종료는 `docker compose -p "$project" down`이다. 초기 상태가 필요하면 새 프로젝트를 사용한다. 기존 데이터를 지워야 하는 경우에만 [모드별 초기화 범위와 사전 조건](https://github.com/kyhsa93/stay-ready/blob/fbe8ca0ce8f82c6dafa191e92eb2cf52b1184ea9/simulator/compose.md)을 확인한다.
