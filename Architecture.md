이 페이지는 모듈이 어떻게 나뉘어 있고, 요청 하나가 어떤 경로로 처리되는지 설명합니다.
클래스를 어떤 순서로 읽을지는 [코드 읽기 가이드](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/docs/CODE_READING_GUIDE.md)를, 각 개념의 규칙은 [도메인 모델](Domain-Model)을, 설계 이유는 [설계 결정 기록](Design-Decisions)을 보십시오.

## 전체 구성

```mermaid
flowchart LR
    client["클라이언트"] --> gw["API 게이트웨이<br/>(인증 후 X-Auth-* 헤더 주입)"]
    gw --> app["Ledger Service<br/>(Spring Boot 단일 애플리케이션)"]
    app --> pg[("PostgreSQL")]
    app --> redis[("Redis")]
    app <--> kafka[["Kafka"]]
    app --> fx["fxratesapi.com<br/>(법정화폐 환율)"]
    app --> cg["CoinGecko<br/>(암호화폐 시세)"]
    app -.-> pgapi["PG 정산 API<br/>(미구성)"]
```

애플리케이션은 하나로 배포됩니다. Kafka는 외부 서비스와의 연동이 아니라 **같은 애플리케이션 안에서** 잔고 변경과 분개 기록을 비동기로 잇는 데 쓰입니다.

## 모듈 구성

Spring Modulith로 다섯 개 모듈을 나눕니다. 경계 위반은 [`LedgerArchitectureTest`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/test/java/com/github/raonjena99/multi_currency_ledger_service/architecture/LedgerArchitectureTest.java)의 `modules.verify()`가 테스트 단계에서 잡습니다.

| 모듈 | 책임 | 다른 모듈에 공개하는 것 | 의존하는 모듈 |
| :--- | :--- | :--- | :--- |
| `account` | 매수·매도, 월차 원장, 멱등성 키 | `AccountApi`(모듈 루트), `domain.event` 패키지(`TradeExecutedEvent`, `BalanceAdjustedEvent`) | common |
| `transaction` | 복식부기 분개, Kafka 컨슈머, 원장 데드레터 | 없음 | account, reconciliation(이벤트 구독), common |
| `portfolio` | 포트폴리오 평가, Redis 캐시 | 없음 | account, common |
| `reconciliation` | 정산 적재, 월간 대사 배치, 수동 대사 | `domain.event` 패키지(`ReconciliationFeeAdjustedEvent`) | common |
| `common` | `Money`, 시세 어댑터, 아웃박스, 보안, 설정, 추적 | 전체(`OPEN` 모듈) | 없음 |

![System Components](https://raw.githubusercontent.com/RaonJena99/multi-currency-ledger-service/main/docs/architecture/modulith/components.svg)

> [!NOTE]
> 위 구성도와 모듈별 구성도(`docs/architecture/modulith/module-*.svg`)는 `main`에 코드가 머지될 때마다 워크플로가 다시 그려 PR로 올립니다. 절차는 [개발 가이드](Development-Guide)를 보십시오.

모듈 사이의 호출은 세 가지 방식만 씁니다.

- **공개 API 호출:** `transaction`과 `portfolio`가 `AccountApi`로 잔고를 읽거나 보정합니다.
- **애플리케이션 이벤트:** `portfolio`는 계좌 이벤트를, `transaction`은 대사 이벤트를 구독합니다.
- **아웃박스 → Kafka:** 거래와 수수료 보정을 분개로 넘길 때는 모듈 내부 DTO를 JSON으로 직렬화해 보냅니다. 받는 쪽은 자기 커맨드(`LedgerRecordingCommand`)로 역직렬화하므로 서로의 클래스를 참조하지 않습니다.

## 흐름 1. 매수·매도 (쓰기 경로)

잔고는 요청 안에서 바로 바뀌고, 분개는 아웃박스 행으로만 남긴 채 응답합니다.

```mermaid
sequenceDiagram
    autonumber
    participant C as 클라이언트
    participant Ctl as AccountTradeController
    participant F as AccountTradeFacade
    participant M as MarketDataRouter
    participant S as AccountTradeService
    participant O as AccountOutboxAcl
    participant DB as PostgreSQL

    C->>Ctl: POST /api/v1/accounts/accountId/trades/buy
    Ctl->>Ctl: 계좌 소유권 검사 (AccountOwnershipGuard)
    Ctl->>F: buyAsset
    F->>DB: 완료된 멱등성 키 조회
    alt 이미 완료된 요청
        F-->>Ctl: 기존 거래 ID 반환
    end
    F->>F: 자산 코드와 자산 유형 검증
    F->>DB: 실효 원장 월 결정, 계좌 상태 확인
    F->>M: 대상 자산 → 결제 통화 시세, 결제 통화 → 기준 통화 환율
    F->>F: 단가가 시세에서 2% 넘게 벗어나면 거부
    F->>DB: 자산·결제 통화 원장 행 보장 (REQUIRES_NEW, 즉시 커밋)
    F->>S: executeBuyAsset (최대 3번 시도, 시도마다 새 트랜잭션)
    S->>DB: 멱등성 키 INSERT (trade_id 비어 있음 = 처리 중)
    S->>DB: 계좌 상태와 최신 원장 월 재확인
    S->>DB: 결제 통화 잔고 차감, 자산 잔고·평균 단가 갱신 (@Version)
    S->>O: TradeExecutedEvent (@EventListener, 같은 트랜잭션)
    O->>DB: outbox_events INSERT
    S->>DB: 멱등성 레코드에 거래 ID 기록 후 커밋
    Ctl-->>C: 거래 ID
```

- 외부 시세 호출은 모두 트랜잭션 **밖**(Facade)에서 한 번만 합니다. 재시도는 트랜잭션 안쪽(Service)만 반복합니다.
- 아웃박스 저장이 실패하면 예외가 거래 트랜잭션을 롤백시킵니다. 잔고만 바뀌고 분개 메시지가 없는 상태는 생기지 않습니다.
- 매도는 같은 흐름에서 자산 잔고를 차감하고 결제 통화 잔고를 늘립니다. 차감 시점의 평균 단가가 이벤트에 실려 원장의 실현 손익 계산에 쓰입니다.
- 단가 편차 한도(`ledger.trade.max-price-deviation-ratio`, 기본 0.02)와 오류 응답은 [설정](Configuration), [API 레퍼런스](API-Reference)를 보십시오.

## 흐름 2. 아웃박스 릴레이와 원장 분개

```mermaid
sequenceDiagram
    autonumber
    participant W as OutboxRelayWorker
    participant DB as PostgreSQL
    participant K as Kafka
    participant L as OrderToLedgerAcl
    participant LS as LedgerService
    participant D as LedgerDltConsumer

    loop 5초마다 (노드마다 실행)
        W->>DB: 미처리 이벤트 최대 100건 선점 (FOR UPDATE SKIP LOCKED)
        W->>K: 토픽 LedgerRecordingCommand, 키 = 계좌 ID
        alt 전송 성공
            W->>DB: processed = true (일괄 UPDATE)
        else 전송 실패
            W->>DB: retry_count 증가, next_attempt_at 연기 (30초부터 2배, 최대 10분)
            Note over W,DB: 10회째 실패하면 dead_letter = true
        end
    end
    K->>L: 메시지 수신 (그룹 ledger-recording-group)
    L->>LS: recordDoubleEntry (REQUIRES_NEW)
    LS->>DB: 같은 거래 ID의 분개가 이미 있으면 무시
    LS->>LS: 분개 생성, 반올림 잔차 처리, 대차 검증
    LS->>DB: transactions, transaction_entries 저장
    opt 처리 실패
        Note over L,K: DB 일시 장애는 복구될 때까지 재시도, 그 외는 1초 간격 3회 재시도
        K->>D: LedgerRecordingCommand.DLT
        D->>DB: ledger_dead_letters INSERT, ledger.dead_letter.count 증가
    end
```

- 릴레이에는 분산 락이 없습니다. `SKIP LOCKED`로 여러 노드가 서로 다른 행을 나눠 가집니다. 선점하고 5분 동안 처리되지 않은 행은 다른 워커가 다시 가져갑니다.
- 전달 보장은 at-least-once입니다. 중복 메시지는 `transactions.id`(= 거래 ID) 존재 여부로 걸러집니다.
- JSON 역직렬화 오류와 `IllegalArgumentException`은 재시도 없이 바로 DLT로 갑니다. DLT 컨슈머가 실패하면 `.DLT.DLT`가 아니라 같은 DLT 토픽으로 다시 보냅니다.
- DLT에 도달한 메시지는 **잔고는 바뀌었는데 분개가 없는** 상태를 뜻합니다. 처리 절차는 [데드레터 처리](Dead-Letters)를 보십시오.

## 흐름 3. 포트폴리오 조회 (읽기 경로)

```mermaid
sequenceDiagram
    autonumber
    participant C as 클라이언트
    participant Q as PortfolioQueryService
    participant R as Redis
    participant A as AccountApi
    participant M as MarketDataRouter

    C->>Q: GET /api/v1/portfolios/accountId
    Q->>A: 기준 통화 조회
    Q->>R: portfolio:account:accountId
    alt 캐시 없음 또는 Redis 장애
        Q->>R: lock:portfolio:accountId 획득 시도 (최대 3초)
        alt 락 획득
            Q->>R: 캐시 재확인
            Q->>A: 자산별 최신 월 잔고 조회
            Q->>R: 스냅샷 저장 (TTL 1시간)
        else 락 실패
            Q->>A: DB에서 직접 조회
        end
    end
    Q->>M: 필요한 자산 시세 일괄 조회
    M->>R: 시세 캐시 (5분 이내면 그대로 사용)
    M->>M: 남은 암호화폐가 2개 이상이면 CoinGecko 1회 다중 조회
    M->>M: 나머지는 단건 조회, 실패하면 캐시 값을 지연 데이터로 사용
    Q-->>C: 평가액, 미실현 손익, 지연 데이터 여부
```

- 조회 서비스는 DB 트랜잭션을 열지 않습니다. 락을 기다리는 동안 커넥션을 붙잡지 않기 위해서입니다.
- 시세를 구하지 못한 자산은 빼지 않고 평가액 없이 보여 주며, 응답 전체를 지연 데이터로 표시합니다.
- 캐시는 거래가 커밋되면 갱신됩니다.
  1. 커밋 직후 같은 스레드에서 캐시를 먼저 지웁니다(`@Order(HIGHEST_PRECEDENCE)`).
  2. 이어서 비동기(`@Async`)로 DB에서 다시 읽어 채웁니다.
  3. 갱신에 실패하면 캐시를 지운 상태로 둡니다. 다음 조회가 DB에서 다시 만듭니다.

## 흐름 4. 월간 대사 배치

```mermaid
flowchart TD
    sch["ReconciliationJobScheduler<br/>매월 1일 04:00 UTC, ShedLock"] --> job["monthlyReconciliationJob<br/>청크 1,000건"]
    job --> reader["Reader: 지난달 external_settlement<br/>(settlement_date, id 순)"]
    reader --> proc{"Processor<br/>PENDING인가?"}
    proc -- 아니오 --> skip0["건너뜀"]
    proc -- 예 --> rules["정산일 ±3일 내부 거래 후보에<br/>시간 → 금액 → 텍스트 규칙 적용"]
    rules -- "통과 후보 1건" --> writer["Writer: settlement_match 기록<br/>(독립 트랜잭션)"]
    rules -- "0건 또는 2건 이상" --> dlq["SkipListener: UNMATCHED 전이,<br/>reconciliation_dead_letter 저장"]
    writer -- "다른 정산이 선점" --> dlq
    writer -- 성공 --> matched["MATCHED 전이"]
    matched -- "차액 ≠ 0" --> ev["ReconciliationFeeAdjustedEvent"]
    ev --> acl["ReconciliationToLedgerAcl<br/>아웃박스 저장 (FEE_ADJUSTMENT)"]
    acl --> kafka[["Kafka → LedgerService"]]
    kafka --> adj["분개 기록 + 고객 법정화폐 잔고 보정<br/>(같은 트랜잭션)"]
    adj --> cache["BalanceAdjustedEvent → 포트폴리오 캐시 갱신"]
```

- 규칙과 허용 오차 값은 [도메인 모델](Domain-Model#대사-도메인)에 정리했습니다.
- 수수료 보정도 거래와 같은 아웃박스 → Kafka 경로를 탑니다. 분개와 잔고 보정은 컨슈머 쪽에서 한 트랜잭션으로 묶입니다.
- 수동 대사(데드레터를 특정 내부 거래와 연결)는 [데드레터 처리](Dead-Letters)를 보십시오.

> [!IMPORTANT]
> 배치에 입력을 넣는 경로가 아직 없습니다. 정산 적재 서비스(`SettlementIngestionService`)를 호출하는 스케줄러나 API가 없어서, 배치가 돌아도 처리할 `external_settlement` 행이 없습니다.

## 인프라 구성

| 구성 요소 | 용도 |
| :--- | :--- |
| PostgreSQL | 모든 상태 저장. 원장·분개 외에 `outbox_events`, `idempotency_records`, `shedlock`, Spring Batch 메타 테이블도 같은 DB에 둡니다. 스키마는 Flyway가 적용합니다. |
| Redis | 시세 캐시(`ledger:exchange-rate:{base}:{quote}`, TTL 1시간), 포트폴리오 스냅샷(`portfolio:account:{accountId}`, TTL 1시간), 캐시 갱신 락(`lock:portfolio:{accountId}`). 모든 호출에 폴백이 있는 보조 의존성이라 헬스 체크에서 뺐습니다. |
| Kafka | 토픽 `LedgerRecordingCommand`(원장 커맨드)와 `LedgerRecordingCommand.DLT`. 프로듀서는 `acks=all`, 멱등 프로듀서를 쓰고, 컨슈머는 `earliest`, `read_committed`, 레코드 단위 오프셋 커밋(`ack-mode: record`)을 씁니다. |
| 외부 API | fxratesapi.com(법정화폐), CoinGecko(암호화폐). Resilience4j 서킷 브레이커와 재시도가 공급자별로 따로 걸려 있습니다. PG 정산 API는 주소가 설정되지 않은 상태입니다. |

### 스케줄 작업

스케줄러 스레드 풀은 4개입니다(`spring.task.scheduling.pool.size`).

| 작업 | 주기 | 다중 노드 처리 |
| :--- | :--- | :--- |
| `OutboxRelayWorker` 아웃박스 릴레이 | 5초 간격 | 락 없음. 모든 노드가 돌고 `SKIP LOCKED`로 나눔 |
| `AccountMetricsConfiguration` 통화별 보유 총액 지표 갱신 | 5분 간격 | 락 없음. 노드마다 자기 지표를 갱신 |
| `IdempotencyCleanupWorker` 7일 지난 멱등성 키 삭제 | 매일 03:00 UTC | ShedLock `idempotency_cleanup_task` |
| `ReconciliationJobScheduler` 월간 대사 | 매월 1일 04:00 UTC | ShedLock `monthly_reconciliation_job` |

ShedLock은 락 만료를 DB 시각으로 계산합니다(`usingDbTime()`). 애플리케이션 기본 시간대도 기동 시 UTC로 고정합니다.

## 횡단 관심사

- **인증:** `PrincipalAuthenticationFilter`가 `PrincipalResolver`(기본 구현은 게이트웨이 헤더를 읽는 `HeaderPrincipalResolver`)로 주체를 만들고, 컨트롤러가 `AccountOwnershipGuard`로 계좌 소유권을 확인합니다. 헤더 규약은 [API 레퍼런스](API-Reference)를 보십시오.
- **추적:** 요청의 `X-Correlation-Id`(없으면 새 UUID)를 MDC에 넣고, 아웃박스 행 → Kafka 헤더 → 컨슈머 MDC로 이어 붙입니다. 모든 단계가 같은 키 상수(`CorrelationIdFilter.MDC_KEY`)를 씁니다.
- **지표:** 외부 API 응답 시간, 폴백·데드레터 건수, 반올림 잔차, 통화별 보유 총액을 Prometheus로 노출합니다. 지표 목록과 해석은 [모니터링](Monitoring)을 보십시오.

## 현재 구현 범위

코드에 있지만 연결되지 않았거나, 아예 없는 기능입니다.

| 항목 | 상태 |
| :--- | :--- |
| PG 정산 적재 | `SettlementIngestionService`와 `PgSettlementAdapter`는 있지만 호출하는 곳이 없습니다. |
| 수수료 차감 분개(`FEE_DEDUCTION`) | `LedgerService`에 분기는 있지만 이 유형의 커맨드를 만드는 코드가 없습니다. |
| 계좌 개설·입금 | API가 없습니다. 거래 외에 잔고를 바꾸는 경로는 수수료 보정뿐입니다. |
| 주식 등 그 외 자산 시세 | 시세 공급자가 없어 `422 UNSUPPORTED_ASSET`으로 거부합니다. |
