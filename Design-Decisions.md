이 페이지는 주요 설계 결정을 ADR(Architecture Decision Record) 형식으로 모았습니다. 각 항목은 **배경 / 결정 / 결과**로 나뉩니다.
이유는 코드 주석, 커밋 메시지, 마이그레이션 주석에 남아 있는 것만 적었습니다. 기록이 없는 항목은 그렇다고 밝히고 결과만 적었습니다.

| 영역 | 결정 |
| :--- | :--- |
| 쓰기 경로 | [01 아웃박스](#adr-01-잔고는-동기로-분개는-아웃박스와-kafka로-비동기-기록) · [02 외부 호출 분리](#adr-02-db-트랜잭션과-외부-호출-분리) · [03 낙관적 락](#adr-03-낙관적-락과-트랜잭션-바깥의-재시도) · [04 월차 원장](#adr-04-월차-원장) · [05 실효 원장 월](#adr-05-과거-월-거래를-거부하지-않고-최신-월에-기록) · [06 환율 재사용](#adr-06-거래-시점-환율을-분개에-그대로-사용) · [07 반올림](#adr-07-방향성-반올림과-잔차-처리-한도) · [08 멱등성 키](#adr-08-멱등성-키의-범위와-완료-거래-재생) |
| 시세 | [09 5분 한도](#adr-09-5분이-지난-시세로는-거래하지-않음) · [10 역방향 조회](#adr-10-작은-환율은-큰-방향으로-조회해-역수-계산) · [11 공급자 라우팅](#adr-11-공급자-분리와-단일-라우터) |
| 인프라 | [12 스케줄러 락](#adr-12-단일-실행-작업만-shedlock-사용) · [13 Redis](#adr-13-redis는-보조-의존성) · [14 원장 컨슈머 재시도](#adr-14-db-장애-중에는-원장-커맨드를-dlt로-보내지-않음) · [15 인증](#adr-15-게이트웨이가-넣은-헤더를-신뢰하는-인증) · [16 모듈 경계](#adr-16-spring-modulith-모듈-경계) · [19 Flyway](#adr-19-flyway-baseline-재정리와-타임스탬프-버전) |
| 대사 | [17 1:1 매칭](#adr-17-대사-11-매칭을-비파티션-테이블로-강제) · [18 허용 오차](#adr-18-대사-금액-허용-오차와-텍스트-규칙의-역할) |

## 쓰기 경로

### ADR-01. 잔고는 동기로, 분개는 아웃박스와 Kafka로 비동기 기록

**배경** 잔고 변경과 분개 메시지 발행이 따로 커밋되면, 한쪽만 반영되는 상태가 생깁니다.

**결정**
- 거래 트랜잭션 안에서 `outbox_events` 행을 함께 저장합니다(`@EventListener`라서 같은 트랜잭션에서 실행됨). 직렬화에 실패하면 거래 전체를 롤백합니다.
- 릴레이 워커가 5초마다 행을 읽어 Kafka로 발행하고, 컨슈머가 분개를 기록합니다.

**결과**
- 브로커가 멈춰도 거래는 계속됩니다. 발행에 실패한 행은 다음 시도를 30초부터 2배씩(최대 10분) 미루고, 10번째 실패에서 데드레터로 격리합니다. 코드 주석은 이 조합으로 브로커가 수십 분 멈춰도 복구 후 자동 재발행된다고 설명합니다.
- 전달은 at-least-once입니다. 분개 쪽이 `transactions.id`(거래 ID)로 중복을 걸러야 합니다.
- 분개는 잔고보다 늦게 기록됩니다. 분개 기록이 끝내 실패하면 잔고와 분개가 어긋나므로, 운영자가 보상 처리를 해야 합니다([데드레터 처리](Dead-Letters)).

근거: [`AccountOutboxAcl`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/infrastructure/acl/AccountOutboxAcl.java), [`OutboxEvent`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/outbox/OutboxEvent.java)

### ADR-02. DB 트랜잭션과 외부 호출 분리

**배경**
- 트랜잭션 안에서 외부 시세 API를 호출하면 네트워크 대기 동안 DB 커넥션을 붙잡습니다. 커넥션 풀이 고갈될 수 있습니다.
- 재시도를 외부 호출까지 포함해 걸면, 거래 1건에 외부 호출이 최대 6번 일어나고 시도마다 다른 환율이 적용될 수 있습니다.

**결정** `AccountTradeFacade`가 트랜잭션 밖에서 검증, 시세 조회, 원장 행 보장을 한 번만 합니다. `AccountTradeService`는 DB 연산만 하고, 재시도는 여기에만 겁니다.

**결과**
- 원장 행 생성은 별도 트랜잭션으로 즉시 커밋되므로, 모든 검증을 통과한 뒤에만 합니다. 거절된 요청이 잘못된 원장 행을 남기면 이후 정상 거래까지 막히기 때문입니다.
- 트랜잭션 밖에서 본 계좌 상태와 원장 월이 커밋 전에 바뀔 수 있습니다. 그래서 트랜잭션 안에서 한 번 더 확인합니다.

근거: [`AccountTradeFacade`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/application/AccountTradeFacade.java), 커밋 `1ff6b10` "커넥션 풀 고갈 데드락 해결을 위한 AccountTradeFacade 도입 및 트랜잭션 분리"

### ADR-03. 낙관적 락과 트랜잭션 바깥의 재시도

**배경** 같은 계좌·자산의 원장 행을 여러 요청이 동시에 갱신할 수 있습니다.

**결정**
- 원장 행에 `@Version`을 둡니다.
- `AccountTradeService`에 `@Retryable`(낙관적 락 예외, 최대 3번 시도, 100ms부터 2배)을 겁니다.
- 재시도 어드바이스가 트랜잭션 어드바이스보다 **바깥**에 오도록 순서를 고정합니다(`@EnableRetry(order = LOWEST_PRECEDENCE - 1)`).

**결과**
- 커밋 시점에 터지는 낙관적 락 예외를 재시도가 잡고, 재시도마다 새 트랜잭션이 시작됩니다. 순서가 뒤집히면 이미 rollback-only가 된 트랜잭션 안에서 재시도하게 되어 의미가 없어집니다.
- 멱등성 키 삽입도 함께 롤백된 뒤 다시 수행됩니다.
- 세 번 모두 실패하면 409 `CONCURRENCY_CONFLICT`를 돌려줍니다.
- 월 경계 경합도 같은 예외를 던져 이 재시도로 처리합니다([ADR-05](#adr-05-과거-월-거래를-거부하지-않고-최신-월에-기록)).

근거: [`AccountTradeService`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/application/AccountTradeService.java), [`MultiCurrencyLedgerServiceApplication`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/MultiCurrencyLedgerServiceApplication.java)

### ADR-04. 월차 원장

> [!NOTE]
> 도입 이유는 커밋이나 문서에 남아 있지 않습니다. 커밋 `5696b8c`에는 "AccountBalance를 폐기하고 시간 분할 기반의 월차 원장(Monthly Ledger) 패턴 도입"이라고만 적혀 있습니다. 아래는 결정 내용과 코드에 기록된 트레이드오프입니다.

**결정** 계좌·자산별 잔고 행 하나 대신 **계좌 × 자산 × 월** 행을 둡니다. 새 달의 행은 그 달 첫 거래 때 이전 달 잔고를 이월해 만듭니다.

**결과**
- 잔고 조회는 자산별 `MAX(ledger_month)` 행을 읽습니다. `id`는 풀드 시퀀스(allocationSize 50)에서 나오므로 노드가 여럿이면 `id` 순서와 월 순서가 다릅니다. 그래서 `MAX(id)`로 최신 행을 고르면 안 됩니다.
- 이월과 진행 중 거래가 겹치면 거래가 지난달 행에 기록되어 보고 잔고에서 사라질 수 있습니다. 이를 막으려고 세 가지를 둡니다.
  - 이월 원본 행을 `PESSIMISTIC_FORCE_INCREMENT`로 읽어 버전을 올립니다.
  - 트랜잭션 안에서 최신 월을 다시 확인합니다.
  - 충돌하면 재시도가 새 달에 기록합니다.
- 거래가 없던 달에는 행이 없습니다. 보유 총액 지표 같은 합계 쿼리도 계좌·자산별 최신 월을 서브쿼리로 찾아야 합니다.

근거: [`MonthlyAccountLedgerRepository`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/infrastructure/MonthlyAccountLedgerRepository.java), [`MonthlyLedgerResolver`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/application/MonthlyLedgerResolver.java)

### ADR-05. 과거 월 거래를 거부하지 않고 최신 월에 기록

**배경** 쓰기가 거래 시각의 월을 그대로 쓰면, 그 월이 이미 있는 최신 월보다 과거일 때 아무도 읽지 않는 행에 거래가 기록됩니다.

**결정**
- `실효 월 = max(거래 시각의 월, 계좌의 최신 원장 월)`로 기록합니다.
- 월은 UTC로 계산합니다. 노드 시간대를 따르면 UTC+9 노드가 UTC 노드보다 9시간 먼저 다음 달 행을 엽니다.

**거부하지 않는 이유(코드 주석)**
- 이 상황은 대개 노드 간 시계 차이가 월 경계에 걸릴 때 생깁니다. 거부하면 시계가 정확한 노드의 정상 거래가 거부되어, 데이터 품질 문제가 가용성 장애로 바뀝니다.
- "마감된 기간에 소급 기장하지 않는다"는 회계 원칙의 결론은 거래 거부가 아니라 "열린 기간에 기장한다"입니다.
- 실제 거래 시각은 `transactions.transacted_at`에 남으므로 감사 추적은 유지됩니다.

**결과** 이 경로를 탈 때마다 `ledger.period.backdated_write_redirected` 지표가 오릅니다. 0이 아니면 노드 시계를 점검해야 합니다.

근거: [`LedgerPeriodResolver`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/application/LedgerPeriodResolver.java)

### ADR-06. 거래 시점 환율을 분개에 그대로 사용

**배경** 분개를 기록할 때 환율을 다시 조회하면 세 가지 문제가 생깁니다.
- 잔고에 적용된 환율과 분개의 환율이 달라집니다.
- Kafka 재시도마다 값이 바뀌어 같은 거래가 시도마다 다른 금액으로 기록됩니다.
- 트랜잭션 안에서 외부 HTTP를 호출하게 됩니다.

**결정** 거래 시점에 실제로 적용한 결제 통화 → 기준 통화 환율(`fiatToBaseRate`)과 거래 시각을 이벤트와 아웃박스 페이로드에 싣고, 분개는 그 값만 씁니다.

**결과** 분개 기록은 외부 시세 장애와 무관합니다. 분개의 `transacted_at`은 Kafka 소비 시각이 아니라 실제 거래 시각이라, 월차 원장의 귀속 월과 어긋나지 않습니다.

근거: [`LedgerService`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/transaction/application/LedgerService.java), [`TradeExecutedEvent`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/domain/event/TradeExecutedEvent.java)

### ADR-07. 방향성 반올림과 잔차 처리 한도

**배경**
- 금융 계산에서는 반올림 방향이 곧 손익입니다.
- 예전 분개 코드는 차변·대변 차이를 한도 없이 시스템 계정으로 흘려보냈습니다. 그래서 대차 검증이 구조적으로 실패할 수 없었고, 실제 계산 버그가 시스템 환차손익으로 숨었습니다.

**결정**
- 고객이 내는 금액은 올림, 받는 금액은 내림합니다. 잔고와 분개가 같은 방향을 씁니다.
- 반올림 잔차는 엔트리별 한도(수량 통화 최소 단위 × 환율 + 기준 통화 최소 단위의 합) 안에서만 `SYSTEM_FX_GAIN`/`SYSTEM_FX_LOSS` 엔트리로 메웁니다.
- 한도를 넘으면 `DoubleEntryImbalanceException`을 던집니다.

**결과**
- 결제 통화의 반올림 오차는 환율을 타고 커지므로 한도가 넓어질 수밖에 없습니다. 예를 들어 USD 최소 단위 0.01에 환율 1300이면 기준 통화에서 13 KRW입니다.
- 이 한도 안에 버그가 숨을 수 있어서, 메운 크기를 `ledger.rounding_residual.plugged` 분포 지표로 남겨 추세를 봅니다.
- 한도를 넘은 원장 커맨드는 재시도 후 DLT로 격리됩니다.

근거: [`LedgerService`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/transaction/application/LedgerService.java), [`CurrencyScaleResolver`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/domain/CurrencyScaleResolver.java)

### ADR-08. 멱등성 키의 범위와 완료 거래 재생

**배경**
- 클라이언트 키를 전역 이름공간으로 쓰면 다른 사용자의 키와 충돌해 정상 거래가 거부됩니다. 남의 키를 미리 선점해 거래를 막는 공격도 가능해집니다.
- 완료된 거래 ID를 돌려주지 않으면, 타임아웃 뒤 재전송한 클라이언트는 409만 받습니다.
- 재전송이 시세 검증을 다시 거치면, 그사이 시세가 움직였거나 공급자가 장애일 때 이미 성공한 거래가 실패로 응답됩니다. 클라이언트가 새 키로 다시 주문하면 이중 체결됩니다.

**결정**
- 키를 `{accountId}:{BUY|SELL}:{idempotencyKey}`로 저장합니다.
- 거래와 같은 트랜잭션에서 `trade_id`를 기록합니다.
- Facade가 시세 조회보다 **먼저** 완료 여부를 확인합니다.

**결과** `trade_id`가 빈 키(처리 중)만 409로 거부합니다. 키는 7일 뒤 삭제되므로, 그 뒤에 같은 키를 보내면 새 거래로 처리됩니다.

근거: [`AccountTradeService`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/application/AccountTradeService.java), [`IdempotencyRecord`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/domain/IdempotencyRecord.java)

## 시세

### ADR-09. 5분이 지난 시세로는 거래하지 않음

**배경** 낡은 시세로 체결하면 차익거래에 노출됩니다.

**결정**
- 캐시된 시세는 5분(`ExchangeRateCache.MAX_AGE`) 이내일 때만 신선한 것으로 봅니다.
- 공급자가 장애일 때는 5분 이내 캐시로만 거래하고 지연 데이터로 표시합니다. 5분이 지났으면 `ArbitrageRiskException`(503)으로 거래를 막습니다.
- 캐시 TTL은 1시간으로 더 길게 둡니다. 거래가 아닌 포트폴리오 조회는 낡은 시세라도 지연 데이터로 보여 줍니다.
- 나이는 `Duration`끼리 비교합니다. `toMinutes() <= 5`로 비교하면 절삭 때문에 5분 59초까지 통과합니다.

**공급자 선택(설정 주석)** 법정화폐는 분 단위로 갱신되는 fxratesapi.com을 씁니다. 후보였던 Frankfurter(ECB)와 open.er-api.com은 일 단위 갱신이라 5분 한도와 맞지 않아 제외했습니다.

**결과** 공급자가 5분 넘게 장애이면 해당 통화 쌍은 거래할 수 없습니다. 조회는 계속됩니다.

근거: [`ExchangeRateCache`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/infrastructure/adapter/ExchangeRateCache.java), [`application.yaml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/resources/application.yaml)

### ADR-10. 작은 환율은 큰 방향으로 조회해 역수 계산

**배경** fxratesapi는 환율을 절대 소수 자릿수로 잘라서 돌려줍니다. 1보다 훨씬 작은 환율은 유효숫자가 거의 사라집니다.
- 실측: `KRW→BTC` 참값 `9.3461e-9`를 `9e-9`로 반환(오차 3.7%).
- `places` 파라미터로도 복구되지 않습니다.

**결정**
- 법정화폐: 정방향 값이 `precision-floor`(기본 0.0001)보다 작으면 역방향을 조회해 `BigDecimal`로 역수(소수 18자리)를 계산합니다.
- 암호화폐: CoinGecko에는 항상 암호화폐 → 법정화폐 방향으로만 묻습니다.
- 조회한 시세는 정방향과 역방향을 캐시에 함께 기록합니다.

**결과** 공급자가 준 역방향 값보다 정밀하고, 분당 61건인 무료 쿼터도 아낍니다. 하한을 더 높이면 `USD→EUR`(0.857)처럼 정밀도가 충분한 흔한 쌍까지 호출이 두 배가 됩니다.

근거: [`FxRatesApiAdapter`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/infrastructure/adapter/FxRatesApiAdapter.java), [`CoinGeckoAdapter`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/infrastructure/adapter/CoinGeckoAdapter.java)

### ADR-11. 공급자 분리와 단일 라우터

**배경**
- fxratesapi도 암호화폐 값을 주지만 USD 교차환산이라, 실측에서 CoinGecko와 0.15% 차이가 났습니다(`BTC→KRW` 106,995,446 vs 106,837,062).
- 어댑터마다 시세 포트를 구현하면 같은 타입의 빈이 여럿 생깁니다. 실제로 이전 구현은 `@Primary`가 프로파일 조건을 이겨서, 개발 환경에서도 실서비스 어댑터가 선택되고 있었습니다.

**결정**
- `ExchangeRateProvider` 구현체는 `MarketDataRouter` 하나뿐입니다. 자산 코드를 보고 공급자를 고릅니다.
- 개발·테스트 프로파일(`local`, `test`, `dev`)에서는 `DummyExchangeRateAdapter`만 등록됩니다.
- 서킷 브레이커를 공급자별로 나눕니다. 한쪽 장애가 다른 자산군의 조회까지 막지 않게 하기 위해서입니다.
- 폴백은 가장 바깥의 `@CircuitBreaker`에만 둡니다. 안쪽 `@Retry`에도 두면 폴백이 예외를 삼켜 서킷이 실패를 보지 못합니다.
- 지원하지 않는 자산 코드와 시세 만료는 서킷의 실패로 세지 않습니다.
- 포트 시그니처에 `AssetType`을 넣지 않았습니다. 넣으면 그 타입이 `AccountApi` → 포트폴리오 캐시 DTO(Redis 직렬화)까지 번지기 때문입니다.

**결과** 주식 같은 다른 자산군은 422로 거부됩니다. 거래하려면 해당 자산군의 시세 어댑터를 추가해야 합니다.

근거: [`MarketDataRouter`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/infrastructure/adapter/MarketDataRouter.java), [`application.yaml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/resources/application.yaml)

## 인프라

### ADR-12. 단일 실행 작업만 ShedLock 사용

**결정**
- 멱등성 키 정리와 월간 대사처럼 **한 노드에서만** 돌아야 하는 작업에만 ShedLock을 겁니다. 락 만료는 DB 시각으로 계산합니다.
- 아웃박스 릴레이에는 일부러 락을 걸지 않습니다. 모든 노드가 돌면서 `FOR UPDATE SKIP LOCKED`로 서로 다른 행을 나눠 가집니다.
- 스케줄러 스레드를 4개로 늘립니다. 기본값 1이면 야간 정리 작업이 도는 동안 아웃박스 릴레이가 멈춥니다.
- 월간 대사 cron은 UTC로 고정합니다. 서버 시간대를 따르면 KST 서버는 9월 1일 04:00(KST) = 8월 31일 19:00(UTC)에 실행되어, 매달 한 달 전 데이터를 대사합니다.

**결과** 릴레이는 노드를 늘리면 처리량도 늘어납니다. 선점한 노드가 죽으면 5분 뒤 다른 노드가 그 행을 다시 가져갑니다.

근거: [`OutboxRelayWorker`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/outbox/OutboxRelayWorker.java), [`ReconciliationJobScheduler`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/reconciliation/infrastructure/scheduler/ReconciliationJobScheduler.java), [`ShedLockConfig`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/config/ShedLockConfig.java)

### ADR-13. Redis는 보조 의존성

**배경** Redis 장애가 거래·조회 장애로 번지면 안 됩니다. 1.0.5에서 "Redis 장애 시 거래가 14초씩 지연되던 문제"를 고쳤습니다.
- Lettuce 기본 동작은 재연결을 기다리며 명령을 쌓아 두다가, 커맨드 타임아웃이 지나야 실패시킵니다.
- 시세 조회는 서킷 브레이커 안에서 Redis를 여러 번 부릅니다. Redis가 재시작되는 동안 공급자 호출이 "느린 호출"로 집계되어 서킷이 열립니다.
- 그러면 폴백도 캐시를 읽지 못해 모든 거래가 503이 됩니다.

**결정**
- 연결이 끊긴 동안에는 명령을 즉시 거부합니다(`DisconnectedBehavior.REJECT_COMMANDS`).
- 커맨드·연결 타임아웃을 2초로 둡니다. Lettuce 기본값 60초로는 네트워크 분할 때 톰캣 스레드가 고갈됩니다.
- 캐시 읽기·쓰기·락 실패는 모두 캐시 미스나 DB 직접 조회로 강등합니다.
- `/actuator/health`에서 Redis를 뺍니다. 넣으면 Redis 장애만으로 헬스가 DOWN이 되어 오케스트레이터가 정상 앱을 재시작합니다.

**결과** Redis가 없는 동안에도 서비스는 동작합니다. 다만 매 조회가 DB와 외부 시세 API를 직접 부릅니다.

근거: [`RedisConfig`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/config/RedisConfig.java), [`application.yaml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/resources/application.yaml), 커밋 `159f558`

### ADR-14. DB 장애 중에는 원장 커맨드를 DLT로 보내지 않음

**배경**
- 기본 재시도(1초 간격 3회)는 커넥션 대기 30초와 합쳐도 약 2분이면 끝납니다.
- DB가 그보다 오래 멈추면, 잔고가 이미 바뀐 거래의 원장 커맨드가 DLT로 빠집니다.
- DLT 컨슈머는 `ledger_dead_letters`에 적재만 하고 자동 재처리 경로가 없으므로, 분개가 영구히 빠집니다.

**결정**
- DB에 닿지 못한 실패는 DB가 돌아올 때까지 재시도합니다. 연결 실패, 일시적 데이터 접근 예외(낙관적 락 충돌 포함), SQLSTATE `08xxx`가 여기에 해당하고, 간격은 1초부터 2배씩 최대 30초입니다.
- 역직렬화 오류와 `IllegalArgumentException`은 재시도해도 결과가 같으므로 바로 DLT로 보냅니다.
- DLT 컨슈머가 실패하면 `.DLT.DLT`가 아니라 같은 DLT 토픽으로 다시 보냅니다. 아무도 구독하지 않는 토픽으로 기록이 사라지지 않게 하기 위해서입니다.

**결과**
- DB 장애 동안 해당 파티션의 소비가 멈춥니다. 뒤따르는 메시지도 어차피 DB가 필요합니다.
- 분개 기록은 거래 ID로 멱등이라 몇 번 재처리해도 안전합니다.
- 최대 간격 30초는 커넥션 대기와 합쳐도 `max.poll.interval`(5분)보다 짧게 잡았습니다.

근거: [`KafkaConfig`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/config/KafkaConfig.java)

### ADR-15. 게이트웨이가 넣은 헤더를 신뢰하는 인증

**배경** 이 서비스는 토큰을 발급하거나 검증하는 주체가 아니고, API 게이트웨이 뒤에 배치되는 것을 전제로 합니다.

**결정**
- 게이트웨이가 검증 후 넣어 준 `X-Auth-*` 헤더로 주체를 만듭니다.
- 공유 시크릿(`ledger.security.gateway-secret`)을 설정하면, `X-Gateway-Secret`이 일치하는 요청만 신뢰합니다. 비교는 상수 시간으로 합니다.
- `PrincipalResolver` 빈을 새로 등록하면 기본 구현이 물러납니다. JWT 직접 검증 같은 방식으로 바꿀 수 있습니다.

**결과**
- 시크릿이 없으면 누구나 헤더를 위조할 수 있습니다. 게이트웨이가 클라이언트가 보낸 `X-Auth-*` 헤더를 반드시 지워야 하며, 기동 시 경고 로그를 남깁니다.
- 게이트웨이가 헤더를 교체하지 않고 덧붙이는 경우를 막기 위해, 같은 인증 헤더가 두 번 오면 인증하지 않습니다.
- 관리자 역할은 토큰 단위로 정확히 비교합니다. `NOT_ADMIN` 같은 역할이 관리자로 승격되지 않습니다.
- 계좌 소유권은 URL 규칙으로 표현할 수 없어서, 컨트롤러가 `AccountOwnershipGuard`로 따로 확인합니다.

근거: [`HeaderPrincipalResolver`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/security/HeaderPrincipalResolver.java), [`SecurityConfig`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/security/SecurityConfig.java)

### ADR-16. Spring Modulith 모듈 경계

> [!NOTE]
> Spring Modulith를 고른 이유는 기록에 없습니다. 아래는 경계를 지키는 방식과 그 결과입니다.

**결정**
- `account`, `transaction`, `portfolio`, `reconciliation`, `common` 다섯 모듈로 나눕니다. `common`만 `OPEN` 모듈입니다.
- 다른 모듈이 쓸 수 있는 것은 `AccountApi`와 `events` 이름 인터페이스로 공개한 이벤트 패키지뿐입니다.
- 아웃박스 페이로드는 각 모듈의 ACL 클래스 안에 선언한 전용 레코드로 만듭니다. 코드 주석은 이것을 "모듈 간 강결합(Modulith Violation) 방지"라고 설명합니다. 받는 쪽 `LedgerRecordingCommand`는 `@JsonAlias`로 두 페이로드의 필드 이름을 모두 받습니다.

**결과**
- `LedgerArchitectureTest`가 경계를 검증하고 구성도를 생성합니다. 구성도는 `main` 머지 때 워크플로가 SVG로 다시 그려 PR로 올립니다([개발 가이드](Development-Guide)).
- 시세 포트에서 `AssetType`을 뺀 것([ADR-11](#adr-11-공급자-분리와-단일-라우터))도 타입이 모듈 경계를 넘어 번지지 않게 하려는 선택입니다.

근거: [`LedgerArchitectureTest`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/test/java/com/github/raonjena99/multi_currency_ledger_service/architecture/LedgerArchitectureTest.java), [`AccountOutboxAcl`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/infrastructure/acl/AccountOutboxAcl.java)

## 대사

### ADR-17. 대사 1:1 매칭을 비파티션 테이블로 강제

**배경** `external_settlement`는 `settlement_date`로 파티션된 테이블이라, 파티션 키가 없는 전역 유일 제약을 만들 수 없습니다. 엔티티의 `unique = true` 선언은 DB에 반영되지 않았고, 같은 내부 거래가 두 정산에 매칭되는 것을 막을 수 없었습니다.

**결정**
- 매칭 관계를 비파티션 테이블 `settlement_match`로 분리합니다. 기본키 `internal_transaction_id`, 유일 제약 `(external_settlement_id, settlement_date)`를 둡니다.
- 이 행은 청크와 분리된 독립 트랜잭션에서 바로 flush합니다. 제약 위반이 청크 전체를 롤백시키지 않게 하기 위해서입니다.
- 재실행으로 자기가 남긴 행을 만나면 성공으로(`ALREADY_RECORDED`), 다른 정산이 선점했으면 실패로(`TAKEN_BY_ANOTHER`) 구분합니다.

**결과**
- 청크가 롤백되면 `settlement_match`에 고아 행이 남을 수 있습니다. 같은 정산에 다른 거래로 기록된 고아 행은 다음 기록 때 지웁니다.
- 내부 거래를 후보에서 뺄지는 `settlement_match`가 아니라 `external_settlement.matched_internal_transaction_id`로 판단합니다. 이 컬럼은 정산 상태와 같은 트랜잭션에서 바뀌기 때문입니다.

근거: [`V202608240002__create_ledger_dead_letter_and_settlement_match.sql`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/resources/db/migration/V202608240002__create_ledger_dead_letter_and_settlement_match.sql), [`SettlementMatchRecorder`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/reconciliation/application/batch/SettlementMatchRecorder.java)

### ADR-18. 대사 금액 허용 오차와 텍스트 규칙의 역할

**배경**
- 정산은 PG 수수료를 뺀 실수령액으로 적재되므로, 내부 거래액과의 차이는 수수료 전액입니다. 설정 주석에 따르면 국내 PG 수수료율은 1.5~3%대이고, 허용 오차를 0.5%로 두면 수수료가 붙은 정상 정산이 모두 `AMOUNT_MISMATCH`가 됩니다.
- 예전 구현은 허용 오차를 통화와 무관한 상수 `100`으로 비교했습니다. 100 KRW와 100 BTC를 같은 오차로 취급한 셈입니다.
- 외부 정산 설명과 내부 분개 설명은 형식이 달라서, 정상 매칭도 텍스트 유사도가 낮습니다. 텍스트를 필수 조건으로 두면 자동 적재된 정산이 모두 `TEXT_NOT_FOUND`로 빠집니다.

**결정**
- 금액 허용 한도는 `max(정산 금액 × 3.5%, 통화 최소 단위 × 100)`입니다.
- 텍스트 규칙은 항상 통과시키고 점수만 매깁니다.

**결과** 허용 범위가 넓은 만큼, 같은 기간에 조건을 만족하는 거래가 둘 이상이면 오매칭 위험으로 거부하고 수동 대사로 넘깁니다. 이 모호성 검사가 먼저 걸리므로, 현재는 텍스트 점수로 후보를 고르는 경우가 없습니다.

근거: [`AmountToleranceRule`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/reconciliation/application/rule/AmountToleranceRule.java), [`FuzzyTextMatchingRule`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/reconciliation/application/rule/FuzzyTextMatchingRule.java), [`HeuristicMatchingProcessor`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/reconciliation/application/batch/HeuristicMatchingProcessor.java)

## 데이터베이스

### ADR-19. Flyway baseline 재정리와 타임스탬프 버전

> [!NOTE]
> 재정리 이유는 기록에 없습니다. 커밋 `f314200`에는 "Flyway 마이그레이션 스크립트 마일스톤 통합"이라고만 적혀 있습니다.

**결정**
- 초기 마이그레이션(`V1`~`V9`)은 `db/archive/`로 옮겨 더 이상 적용하지 않습니다.
- 적용 경로 `db/migration/`은 PostgreSQL 15.18 `pg_dump`로 만든 `V202606190133__baseline_v1.sql`에서 시작합니다.
- 이후 파일은 `V{yyyyMMddHHmm}__설명.sql` 형식의 타임스탬프 버전을 씁니다.
- 설정은 `flyway.locations: classpath:db/migration`, `baseline-on-migrate: true`, `ddl-auto: validate`입니다.

**결과**
- `ddl-auto: validate`는 인덱스를 검증하지 않습니다. 엔티티의 `@Index`가 실제 DB에는 없던 사례가 있었습니다(`idx_idempotency_created_at`, V202608240002에서 추가).
- 엔티티 선언만 믿지 말고 스키마 변경은 마이그레이션으로 확인해야 합니다.
- baseline에는 현재 코드가 쓰지 않는 `market_data` 테이블이 남아 있습니다.

근거: [`db/migration`](https://github.com/RaonJena99/multi-currency-ledger-service/tree/main/src/main/resources/db/migration), [`application.yaml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/resources/application.yaml)
