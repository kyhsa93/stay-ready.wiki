# 시스템 구성과 객실 변경 흐름

[사용법](User-Guide) · [서버](Server-Architecture) · [API](REST-API) · [장애 대응](Operations)

## 로컬 구성

```mermaid
flowchart LR
  U[운영자 브라우저] --> F[Next.js]
  F -->|운영 API| B[Spring Boot]
  B -->|기동 시 설정 조회| L[LocalStack Secrets Manager]
  B --> D[(MySQL)]
  G[사건 생성기 · 격리 테스트 전용] -.-> S[모의 서비스 4개 · 모든 모드]
  B -->|원본 조회와 명령| S
  S -->|웹훅| B
  S --> D
```

기본 모드와 demo·random·chaos 모두 `simulator` 컨테이너 하나에서 PMS(8101), 정비(8102), 출입(8103), 안내(8104)를 실행한다. PMS는 배정, 정비는 고장과 검수, 출입은 권한, 안내는 발송 기록을 관리한다. MySQL은 함께 사용하며 StayReady는 외부 사실을 각 서비스의 API와 웹훅으로 확인한다. [네트워크 구성](https://github.com/kyhsa93/stay-ready/blob/fbe8ca0ce8f82c6dafa191e92eb2cf52b1184ea9/simulator/compose.md)

기본 환경에서는 서버와 모의 서비스가 같은 UTC 기준 시각을 사용한다. 서버는 시작할 때 시크릿을 한 번 읽고, 매분 원본을 다시 확인한다. 마지막 성공 관측이 120초 이상 지나면 해당 조건을 미확인으로 판정한다. 무작위 사건 생성과 제어 API는 꺼져 있다. [기본 예제](User-Guide)에서는 운영자가 1207호에서 1209호로 변경을 승인할 수 있다.

## 고정 데모 · 1203호에서 1205호로

```mermaid
sequenceDiagram
  participant O as 운영자
  participant B as StayReady
  participant S as 모의 서비스
  S->>B: 1203호 고장 웹훅
  B->>S: 기존 권한 회수 요청 및 후보 조회
  B-->>O: 긴급 표시와 1205호 제안
  O->>B: 제안 승인 요청
  B->>S: 예약 버전과 후보 재확인
  alt 후보 선점 확인
    B-->>O: 409 제안 무효
  else 승인 가능
    B-->>O: 승인 저장
    B->>S: PMS 배정 변경 요청
    B->>S: 새 배정과 기존 권한 회수 확인
    B->>S: 새 권한 발급 확인 후 안내 요청
    opt 응답 유실
      B->>S: 같은 작업 키로 결과 조회
    end
    B-->>O: 재검증 결과 표시
  end
```

승인 저장 후에도 PMS가 경합을 감지할 수 있다. 최종 배정과 이전 권한 회수가 확인되기 전에는 새 권한을 발급하지 않는다. [승인 후 경합 검사](https://github.com/kyhsa93/stay-ready/blob/fbe8ca0ce8f82c6dafa191e92eb2cf52b1184ea9/tests/e2e/test_change_recovery.py)
