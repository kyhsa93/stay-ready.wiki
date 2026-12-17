# 프론트엔드 아키텍처

[운영 화면 UI/UX](UI-UX-Design) · [서버 아키텍처](Server-Architecture) · [설계 원문](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/docs/design.md) · [OpenAPI](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/contracts/stayready/openapi.yaml)

**0875b8c 구현 기준**으로 [운영 화면](https://github.com/kyhsa93/stay-ready/tree/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/frontend/src/app)과 [API 전달 경로](https://github.com/kyhsa93/stay-ready/tree/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/frontend/src/app/api/v1)를 확인할 수 있다. Next.js 서버가 모의 운영자 자격을 붙인다. 목록의 [사유 번역](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/frontend/src/app/reasons.ts), [승인 복구](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/frontend/src/app/ApprovalRecovery.tsx), [진행 조회](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/frontend/src/app/Progress.tsx), [재검사](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/frontend/src/app/Recheck.tsx)를 각각 확인한다. 아래 캐시·오류 처리 규칙은 설계 기준이며 실제 브라우저 검사는 [운영자 시연](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/docs/operator-demo.md)을 따른다.

## 요청 한 건이 지나가는 경로

```mermaid
sequenceDiagram
    actor User as 운영자
    participant UI as 변경 화면
    participant App as Next.js Route Handler
    participant API as StayReady 서버
    User->>UI: 1205호 승인 확인
    UI->>App: U09 제안과 기대 예약 버전
    App->>API: 검증 후 인증을 붙여 PUT
    alt 승인 기록 수신
        API-->>App: 201 또는 200
        App-->>UI: 검증된 승인 기록
    else 응답 유실
        UI->>App: U10 기존 승인 조회
        App->>API: GET 승인 기록
        API-->>App: 기록 또는 404
        App-->>UI: 승인 확인 또는 미확인
    end
    UI->>App: U04와 U06 최신 상태 조회
    App->>API: GET 예약 상세와 변경 건
    API-->>App: 현재 배정과 진행 단계
    App-->>UI: 검증된 상태 표시
```

U09는 운영자가 확인한 시점에만 실행한다. 승인 기록이 있어도 PMS 배정, 권한 처리, 안내 발송이 남을 수 있다. U10은 승인이 저장됐는지, U06은 변경이 어디까지 진행됐는지, U04는 현재 예약이 준비됐는지 답한다.

## 코드 배치와 의존 방향

`frontend/src` 아래에서 **app → widgets → features → entities → shared** 방향으로 의존한다. 같은 계층의 독립 기능은 상위 계층이 공개 API로 조합한다.

| 계층 | 소유하는 책임 | 객실 변경 예시 |
|---|---|---|
| app | 주소 해석, 화면 진입, 서버 Route Handler | 경로의 지점·예약·변경 ID와 요청 출처 검사 |
| widgets | 조회 결과와 사용자 행동을 한 화면에 조합 | 후보 목록과 진행 단계, 승인 창 배치 |
| features | 사용자의 명시적 동작 | 후보 선택, 승인 잠금, 결과 유실 시 복구 |
| entities | 지점·예약·변경의 조회와 표현 | 활성 변경 ID, 후보 상태와 예약 버전 표시 |
| shared | 공통 UI와 통신, 타입 및 응답 검증 | 생성 타입, openapi-fetch, Zod |

백엔드가 준비 여부·우선순위·후보 적격성을 판정한다. 화면은 서버 결과를 표시하고 현재 상태에서 허용된 조작만 제공한다.

## 서버와 브라우저의 경계

- 브라우저는 같은 출처의 Route Handler를 경유한다. UI에서 직접 fetch를 호출하지 않는다. 서버는 허용된 작업·메서드·경로 변수·쿼리·본문과 변경 요청의 출처를 확인한다.
- 백엔드 주소와 모의 운영자 Bearer 값은 서버 전용 환경 변수로 관리한다. 브라우저 저장소, 번들, 직렬화된 속성과 로그에 자격을 남기지 않는다.
- 서버 어댑터는 [생성 타입](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/frontend/src/shared/api/generated/stayready/openapi.ts)으로 요청을 구성하고 Zod로 성공·오류 본문을 검증한다. 상태 코드, 필수 값, 열거형, 날짜, 페이지 구조, 부모와 자식 ID를 확인한다. `Location`과 `changeHref`는 예상 경로와 대조한다.
- 계약에 맞지 않는 응답은 캐시에 저장하지 않는다. 읽기 실패에는 재조회를 제공하고 쓰기 결과가 불명확하면 아래 U07·U09 복구 절차를 따른다.

## 운영 API와 화면 동작

| 작업 | 호출 위치와 성공 응답 | 화면 동작과 복구 |
|---|---|---|
| U01 | 지점 선택 및 직접 진입 권한 확인 GET 200 PropertyPage | 다음 페이지까지 허용 지점을 확인한다. 빈 목록에는 다시 조회를 제공한다. |
| U02 | 입실 목록 상단 GET 200 Summary | 현지 당일 전체 집계를 필터와 분리한다. 실패를 0건으로 표시하지 않는다. |
| U03 | 입실 목록 GET 200 ArrivalPage | priority와 readiness의 유효한 교집합만 전달한다. 빈 목록에서 필터 해제와 지점 선택을 제공한다. |
| U04 | 예약 상세와 변경 화면 진입 GET 200 Detail | 최신 activeRoomChangeId를 확인한다. 404는 대상 없음으로 표시하고 필터를 유지한 목록으로 안내한다. |
| U05 | 상세 이력 GET 200 HistoryPage | 최신순으로 표시한다. 이력 오류는 별도 재조회하고 취소 이력을 현재 유효한 예약으로 해석하지 않는다. |
| U06 | 변경 화면 진입과 진행 조회 GET 200 Change | reservationId 불일치나 404면 후보를 숨기고 상세로 돌아간다. 활성 변경의 review 단계에서만 pending 제안을 선택한다. |
| U07 | 상세의 명시적 재검사 POST 201 또는 재생 200 Check | 본문 없이 요청한다. 한 동작에 Idempotency-Key 하나를 보관하고 응답 유실 시 같은 지점·예약·키로만 복구한다. Location의 검사 ID와 본문 id를 대조한다. |
| U08 | 재검사 진행 영역 GET 200 Check | pending만 반복한다. failed는 reasonCode를, superseded는 supersededByCheckId를 표시하고 과거 판정을 적용하지 않는다. completed의 readiness가 excluded이면 취소 복귀 정책을 따른다. |
| U09 | 변경 화면 승인 확인 PUT 201 또는 재생 200 Approval | 선택한 제안의 expectedReservationVersion을 보낸다. 409는 기존 선택을 폐기하고 U04·U06을 갱신한다. 503은 미접수로 표시하고 최신 상태 확인 후 다시 승인을 받는다. |
| U10 | 승인 이력 및 U09 응답 유실 복구 GET 200 Approval | 변경·제안·객실·버전을 대조한다. 기록이 있으면 U06으로 진행을 확인한다. 404는 승인 미확인으로 표시한다. U04·U06 재확인 후 명시적 재시도만 같은 URI와 본문으로 허용한다. |

400은 입력을 바로잡고 401은 세션 데이터를 비우고 인증 복구를 안내한다. 403은 지점 데이터와 조작을 숨기고 /에서 다시 선택한다. 그 외 404는 해당 자원 조회를 멈추고 부모 화면을 갱신한다. 404만으로 취소를 단정하지 않는다. 취소 확인 시 변경과 재검사를 중단하고 기존 필터의 목록으로 복귀한다.

### 조회 수명과 중복 방지

- 서버 응답은 no-store로 처리한다. 클라이언트 메모리 키는 세션·작업 번호·지점 ID(U01 제외)에 해당하는 예약·변경·제안·검사 ID와 페이지 인자를 붙인다. 필터는 U03 키에만 넣는다. 지점 변경 시 선택과 필터를 초기화한다. 뒤로 가기는 주소의 필터를 복원하고 직접 진입과 새로고침은 권한과 첫 페이지부터 다시 확인한다.
- 동일 키의 진행 중인 GET은 공유한다. 경로 변경과 무효화 시 이전 요청을 취소하고 세대가 지난 응답은 버린다. U07·U09 접수 및 결과 확정, 경합·취소 시 해당 지점 U02와 모든 필터·페이지의 U03, 대상 예약 U04·U05와 관련 U06·U08·U10을 무효화하고 보이는 항목만 다시 읽는다.
- U08 pending과 U06 awaiting-confirmations, preparing-access, dispatching-notice, rechecking만 응답 종료 2초 뒤 다음 GET을 예약한다. review·blocked는 사유와 수동 갱신을 제공한다. 종료 상태, 오류, 60초 경과, 화면 이탈 또는 지점 전환 시 타이머를 해제한다. 시간 초과는 결과 미확인으로 표시하고 조회만 재개한다.
- 제출 즉시 해당 동작을 잠그고 연속 클릭을 무시한다. 결과 불명 시 새 제출을 막고 기존 요청 복구만 제공한다. 화면 복원·폴링·새로고침은 승인이나 재검사를 전송하지 않는다.

## 상태를 어디에 둘 것인가

| 위치 | 보관할 값 | 복원 규칙 |
|---|---|---|
| 주소 | 지점·예약·변경 ID, priority와 readiness | 뒤로 가기에서 복원한다. 목록 커서는 새로고침 시 첫 페이지로 돌아간다. |
| 화면 내부 | 미제출 후보, 모달, 포커스, 제출 잠금 | 주소 복원으로 제출하지 않는다. 지점 전환 시 기존 선택을 버린다. |
| 세션별 메모리 | 검증된 조회 결과와 진행 중인 요청 | 지점과 작업 단위로 분리한다. 이전 요청이 늦게 끝나도 현재 지점에 적용하지 않는다. |
| 백엔드 | 승인 기록, 검사 결과, 외부 작업 진행 상태 | 최신 조회로 복원한다. 브라우저에서 업무 상태를 추정하지 않는다. |

## 검증과 변경 절차

1. 계약 변경 시 `frontend/`에서 `npm run api:generate` 후 `npm run api:check`로 생성물과 계약의 일치를 확인한다.
2. `npm run architecture`와 `npm run typecheck`로 계층과 타입을 확인한다. `npm test`에서 MSW로 지연 응답, 409, 응답 유실, 잘못된 부모 ID와 폴링 종료를 검증한다.
3. 실제 앱에 [화면 시나리오](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/frontend/ui/scenarios.ts)를 등록하고 `npm run build` 후 `npm run e2e`, `npm run accessibility`, `npm run ui`로 직접 진입·뒤로 가기·재조회와 중복 전송 여부를 확인한다.
4. [구현 전 브라우저 테스트](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/tests/operator_ui/test_operator.py)는 가상 동작으로 문구와 요청 횟수의 위반을 검출한다. 제품 검증에서는 실제 화면의 네트워크 기록과 모의 서비스의 처리 횟수까지 대조한다.

[검사 명령과 실행 환경](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/docs/frontend-checks.md) · [브라우저 테스트 절차](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/tests/README.md) · [UI 독립 검토](https://github.com/kyhsa93/stay-ready/blob/0875b8ce9c4f9a7a395d44352a5d310b70a227cf/docs/ui-review.md)
