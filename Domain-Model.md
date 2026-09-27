이 페이지는 금액, 잔고, 분개, 정산이 어떤 규칙으로 계산되고 저장되는지 정리합니다.
처리 흐름은 [아키텍처](Architecture)를, 규칙을 그렇게 정한 이유는 [설계 결정 기록](Design-Decisions)을 보십시오.

## Money

[`Money`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/domain/Money.java)는 모든 금액과 수량을 나타내는 불변 값 객체입니다.

| 필드 | 내용 |
| :--- | :--- |
| `amount` | `BigDecimal`. DB 컬럼은 `numeric(36,18)` |
| `assetType` | `FIAT`, `STOCK`, `CRYPTO`, `POINT` |
| `currencyCode` | 자산 코드. 생성 시 대문자로 바꿉니다 |

### 소수 자릿수

`Money`는 만들어질 때마다 [`CurrencyScaleResolver`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/domain/CurrencyScaleResolver.java)로 자릿수를 맞춥니다.

| 자산 유형 | 자릿수 |
| :--- | :--- |
| `FIAT` | ISO 4217 기본 자릿수(KRW·JPY 0, USD·EUR 2 등). JDK가 모르는 코드이거나 자릿수가 정의되지 않은 통화는 4 |
| `STOCK` | 8 |
| `CRYPTO` | 18 |
| `POINT` | 0 |

### 반올림 방향

기본은 `HALF_EVEN`입니다. 고객과 돈이 오가는 금액은 방향을 지정합니다.

| 금액 | 방향 | 이유(코드 주석) |
| :--- | :--- | :--- |
| 매수 대금(고객이 냄) | `UP` | 청구액을 깎지 않음 |
| 매도 대금(고객이 받음) | `DOWN` | 지급액을 부풀리지 않음 |

잔고를 바꾸는 `AccountTradeService`와 분개를 쓰는 `LedgerService`가 **같은 방향**으로 반올림합니다. 방향이 다르면 잔고와 분개에 서로 다른 금액이 남습니다.

반올림 전 대금이 결제 통화 최소 단위보다 작으면 거래를 거부합니다(`BELOW_MINIMUM_NOTIONAL`, 422). 예를 들어 KRW에서 0.4원짜리 거래는 올림하면 1원, 내림하면 0원이 되기 때문입니다.

### 연산 규칙

- `add`, `subtract`, `compareTo`는 자산 유형과 통화 코드가 모두 같아야 합니다. 다르면 `IllegalArgumentException`을 던집니다.
- `divide`는 중간 결과를 소수 18자리(`HALF_EVEN`)로 계산한 뒤 다시 통화 자릿수로 맞춥니다.
- `allocate(n)`은 금액을 n등분하고, 남는 금액을 최소 단위씩 앞쪽 대상부터 나눠 줍니다. 합계는 원래 금액과 같습니다.

## 자산 유형과 자산 코드

클라이언트가 보낸 자산 유형은 믿지 않고, 원장 행을 만들기 **전에** 자산 코드와 맞는지 검사합니다([`AccountTradeFacade`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/application/AccountTradeFacade.java)).

| 조건 | 결과 |
| :--- | :--- |
| 결제 통화가 ISO 4217 코드가 아님 | 422 `UNSUPPORTED_ASSET` |
| 유형이 `FIAT`인데 자산 코드가 ISO 4217 코드가 아님 | 422 `UNSUPPORTED_ASSET` |
| 자산 코드가 ISO 4217 코드인데 유형이 `FIAT`가 아님 | 400 `INVALID_INPUT` |
| 자산 코드가 등록된 암호화폐인데 유형이 `CRYPTO`가 아님 | 400 `INVALID_INPUT` |
| 대상 자산과 결제 통화가 같은 법정화폐 | 400 `INVALID_INPUT` |

"등록된 암호화폐"는 `ledger.external.crypto.symbol-ids`에 있는 심볼입니다. 시세 공급자도 이 목록으로 고릅니다([설정](Configuration)).

## 계좌

`accounts` 테이블의 한 행입니다.

| 필드 | 내용 |
| :--- | :--- |
| `id` | UUID |
| `owner_name` | 소유자 이름 |
| `status` | `ACTIVE`, `SUSPENDED`, `CLOSED`. `ACTIVE`만 거래할 수 있습니다(아니면 422 `INVALID_ACCOUNT_STATE`) |
| `base_currency` | 기준 통화(3자리). 평균 단가, 분개 금액, 포트폴리오 평가액이 이 통화로 표시됩니다 |

- 계좌 상태는 트랜잭션 밖에서 한 번(빠른 실패), 트랜잭션 안에서 한 번 더 확인합니다.
- 계좌를 만들거나 법정화폐를 입금하는 API는 없습니다.
- 시스템 계정 두 개가 마이그레이션으로 들어갑니다. 분개 엔트리의 `account_id`에 외래키가 있어서, 이 행이 없으면 시스템 계정을 쓰는 분개가 저장되지 않습니다.

| ID | 이름 | 쓰임 |
| :--- | :--- | :--- |
| `00000000-0000-0000-0000-000000000000` | `SYSTEM_FX` | 반올림 잔차(`SYSTEM_FX_GAIN`, `SYSTEM_FX_LOSS`) |
| `00000000-0000-0000-0000-000000000001` | `SYSTEM_FEE` | 수수료 보정·차감의 상대 계정 |

## 월차 원장

[`MonthlyAccountLedger`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/domain/MonthlyAccountLedger.java)는 **계좌 × 자산 × 월** 단위로 잔고와 평균 단가를 담는 행입니다. `(account_id, asset_code, ledger_month)`가 유일합니다.

| 컬럼 | 내용 |
| :--- | :--- |
| `ledger_month` | `yyyy-MM` 문자열. 0으로 채운 형식이라 문자열 비교가 곧 시간 비교입니다 |
| `balance`, `asset_type`, `balance_currency` | 보유 수량. `balance_currency`는 자산 코드와 같습니다 |
| `average_unit_price`, `average_unit_price_currency` | 평균 단가와 그 통화(계좌 기준 통화) |
| `carried_forward` | 이전 달에서 이월된 행인지 여부 |
| `version` | 낙관적 락 버전 |

### 이월과 조회

- **이월은 거래가 있을 때만 일어납니다.** 새 달의 행은 그 달에 해당 자산을 처음 거래할 때 만들어집니다. 대상 월보다 이전 행 중 가장 최신 행을 찾아 잔고와 평균 단가를 복사하고, 없으면 잔고 0으로 만듭니다.
- 이월 원본 행은 `PESSIMISTIC_FORCE_INCREMENT` 락으로 읽어 버전을 올립니다. 그 행을 이미 읽어 둔 진행 중 거래는 커밋할 때 충돌해 재시도됩니다.
- 원장 행 생성은 별도 트랜잭션(`REQUIRES_NEW`)에서 바로 커밋합니다. 그래서 모든 검증을 통과한 뒤에만 만듭니다.
- **잔고 조회는 자산별로 가장 최신 월의 행**을 읽습니다(`MAX(ledger_month)`). 자산마다 최신 월이 다를 수 있습니다.

### 실효 원장 월

거래를 어느 달 행에 기록할지는 [`LedgerPeriodResolver`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/application/LedgerPeriodResolver.java)가 정합니다.

```text
실효 월 = max(거래 시각의 월(UTC 기준), 계좌에 존재하는 최신 원장 월)
```

- 월은 자산별이 아니라 **계좌 단위**로 한 번 정합니다. 한 거래의 자산 원장과 결제 통화 원장이 같은 달에 놓여야 하기 때문입니다.
- 거래 시각의 월이 최신 원장 월보다 과거이면 최신 월에 기록하고 `ledger.period.backdated_write_redirected` 지표를 올립니다. 거래의 실제 시각은 `transactions.transacted_at`에 그대로 남습니다.
- 트랜잭션 안에서 최신 월을 다시 확인합니다. 그사이 다음 달 행이 생겼으면 `OptimisticLockingFailureException`을 던져 재시도가 새 달로 기록하게 합니다.

### 잔고 변경 규칙

| 메서드 | 호출되는 곳 | 규칙 |
| :--- | :--- | :--- |
| `addBalance(수량, 단가)` | 매수의 자산 원장, 매도의 결제 통화 원장 | 수량은 양수여야 합니다. 이동 평균으로 평균 단가를 갱신합니다(소수 18자리). 기존 잔고가 0 이하이면 평균 단가를 이번 단가로 바꿉니다 |
| `subtractBalance(수량)` | 매수의 결제 통화 원장, 매도의 자산 원장 | 잔고가 모자라면 409 `INSUFFICIENT_BALANCE`. 전량 차감되면 평균 단가를 0으로 되돌립니다. 차감 직전 평균 단가를 돌려주며, 매도에서는 이 값이 원가가 됩니다 |
| `applyAdjustment(금액)` | 수수료 보정 | 잔고 부족을 검사하지 않아 음수가 될 수 있습니다(고객 채권). 평균 단가는 바꾸지 않습니다 |

평균 단가는 항상 **기준 통화** 단위입니다.

- 매수: 결제 통화 단가 × (결제 통화 → 기준 통화 환율)로 환산해 넣습니다.
- 매도: 결제 통화 원장에는 (결제 통화 → 기준 통화 환율)을 단가로 넣어 이동 평균합니다. 결제 통화가 기준 통화와 같으면 1입니다.

동시성은 `@Version` 낙관적 락으로 제어합니다. 충돌하면 `AccountTradeService`가 최대 3번(100ms부터 2배 간격) 시도하고, 끝내 실패하면 409 `CONCURRENCY_CONFLICT`를 돌려줍니다.

## 멱등성 키

매수·매도 요청 본문의 `idempotencyKey`(최대 128자)는 계좌와 연산 종류로 범위를 한정해 저장합니다.

```text
idempotency_records.idempotency_key = {accountId}:{BUY|SELL}:{idempotencyKey}
```

| 저장된 레코드 상태 | 같은 키로 다시 요청하면 |
| :--- | :--- |
| 없음 | 새 거래로 처리 |
| `trade_id`가 비어 있음(처리 중) | 409 `DUPLICATE_REQUEST` |
| `trade_id`가 있음(완료) | 시세 조회 없이 기존 거래 ID를 그대로 돌려줌 |

레코드는 거래와 같은 트랜잭션에서 만들어지고 완료 표시됩니다. 만든 지 7일이 지난 레코드는 매일 03:00(UTC)에 1,000건 단위로 나눠 삭제합니다.

## 분개

분개는 Kafka를 거쳐 비동기로 기록됩니다([아키텍처](Architecture#흐름-2-아웃박스-릴레이와-원장-분개)).

### Transaction과 TransactionEntry

| 테이블 | 주요 컬럼 |
| :--- | :--- |
| `transactions` | `id`(거래 ID. 수수료 보정은 정산 ID), `transaction_type`(`BUY`, `SELL`, `FEE_DEDUCTION`, `FEE_ADJUSTMENT`), `description`, `transacted_at`(소비 시각이 아닌 실제 거래 시각) |
| `transaction_entries` | `entry_type`(`DEBIT`/`CREDIT`), `account_id`, `asset_code`, `quantity`, `unit_price`, `exchange_rate`, `amount`, `realized_pnl` |

- `amount = quantity × unit_price × exchange_rate`이고, 기준 통화 자릿수로 맞춰 저장합니다. DB는 반올림 오차가 1 미만인지만 검사합니다(`chk_amount_rounding_bounded`).
- 단가와 환율은 계산 전에 DB 컬럼과 같은 소수 18자리로 맞춥니다.
- 대체 시세(캐시)로 체결된 거래는 `description` 끝에 `[APPLIED_FALLBACK_RATE=TRUE]`가 붙습니다.
- 같은 `id`의 거래가 이미 있으면 기록하지 않습니다. Kafka 재전송이 중복 분개를 만들지 않는 이유입니다.

### 거래 유형별 분개

기호: q = 수량, u = 결제 통화 기준 단가, r = 결제 통화 → 기준 통화 환율, c = 기준 통화 평균 원가.

**매수(BUY)**

| 구분 | 계정 | 자산 | 수량 | 단가 칸 | 금액(기준 통화) | 실현 손익 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 차변 | 고객 | 대상 자산 | q | u | q × u × r | 0 |
| 대변 | 고객 | 결제 통화 | q × u (올림) | 1 | 대금 × r | 0 |

**매도(SELL)**

| 구분 | 계정 | 자산 | 수량 | 단가 칸 | 금액(기준 통화) | 실현 손익 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 차변 | 고객 | 결제 통화 | q × u (내림) | 1 | 대금 × r | 0 |
| 대변 | 고객 | 대상 자산 | q | c ÷ r | ≈ q × c | (u × r − c) × q |

대변 단가 칸에 c ÷ r를 넣는 이유는 금액이 `q × 단가 × r`로 계산되기 때문입니다. 그래야 금액이 원가(q × c)가 되고, 매도 대금과의 차이가 실현 손익으로 분리됩니다.

**수수료 보정(FEE_ADJUSTMENT)**

보정 통화 자체를 기준 통화로 삼아 환율 1로 기록합니다. d = 보정액(정산액 − 내부 거래액)입니다.

| d | 차변 | 대변 |
| :--- | :--- | :--- |
| 양수 | 고객 계좌, 보정 통화 d | `SYSTEM_FEE` 계정, 보정 통화 d |
| 음수 | `SYSTEM_FEE` 계정, 보정 통화 \|d\| | 고객 계좌, 보정 통화 \|d\| |

분개와 같은 트랜잭션에서 `AccountApi.applyFiatBalanceAdjustment`로 고객의 법정화폐 잔고도 d만큼 바꿉니다.

**수수료 차감(FEE_DEDUCTION)**

고객 자산을 대변, `SYSTEM_FEE` 계정을 차변에 기록하는 분기가 있습니다. 다만 이 유형의 커맨드를 만드는 코드는 아직 없습니다.

### 대차 검증과 반올림 잔차

1. 통화별로 `Σ 차변 금액 = Σ 대변 금액 + Σ 실현 손익`이어야 합니다.
2. 반올림 때문에 생긴 차이는 시스템 계정(`00000000-...-000000000000`) 엔트리로 메웁니다.
   - 차변이 크면 대변에 `SYSTEM_FX_GAIN`을 추가합니다.
   - 대변이 크면 차변에 `SYSTEM_FX_LOSS`를 추가합니다.
   - 메운 크기는 `ledger.rounding_residual.plugged` 지표로 남깁니다.
3. 메울 수 있는 한도는 엔트리마다 아래 두 값을 더한 합입니다. 차이가 한도를 넘으면 계산 오류로 보고 `DoubleEntryImbalanceException`을 던집니다.
   - 수량 통화 최소 단위 × |환율|
   - 기준 통화 최소 단위
4. 저장 직전에 `verifyDoubleEntry()`를 명시적으로 호출합니다. JPA `@PrePersist`/`@PreUpdate`에서도 한 번 더 검사합니다.

## 포트폴리오 평가

[`PortfolioValuation`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/portfolio/domain/PortfolioValuation.java)이 자산마다 다음을 계산합니다.

```text
현재가         = 자산 → 기준 통화 시세
평가액         = 현재가 × 보유 수량
미실현 손익    = (현재가 − 평균 단가 × (평균 단가 통화 → 기준 통화 환율)) × 보유 수량
```

시세를 구하지 못한 자산은 현재가·평가액·손익을 비운 채 응답에 넣고, 응답의 `isStaleData`를 `true`로 둡니다.

## 대사 도메인

### 외부 정산

`external_settlement`는 PG 정산 한 건입니다.

- 기본키는 `(id, settlement_date)`이고, `settlement_date` 기준 RANGE 파티션 테이블입니다. 현재는 기본 파티션(`external_settlement_default`) 하나만 있습니다.
- 적재 시 금액은 **수수료를 뺀 실수령액**(`amount − fee`)입니다.
- 기관 코드는 `PG`이고, 설명은 `PG settlement {거래 ID} ({상태})` 형식으로 만듭니다.
- 적재 코드(`SettlementIngestionService`)는 있지만 호출하는 곳이 없습니다.

```mermaid
stateDiagram-v2
    [*] --> PENDING : 적재
    PENDING --> MATCHED : 자동 매칭 성공
    PENDING --> UNMATCHED : 매칭 실패 또는 후보 선점됨
    UNMATCHED --> MANUALLY_RESOLVED : 관리자 수동 대사
```

### 내부 거래 후보

정산 한 건마다 정산일(UTC 날짜) 앞뒤 3일, 총 7일의 내부 거래를 후보로 삼습니다([`InternalTransactionQueryDao`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/reconciliation/infrastructure/query/InternalTransactionQueryDao.java)).

- 후보 하나는 거래(`transactions`) 하나이고, 금액은 그 거래의 대변 엔트리 금액 합입니다.
- 수수료 유형 거래(`FEE_DEDUCTION`, `FEE_ADJUSTMENT`)와 `SYSTEM_`으로 시작하는 자산 엔트리는 뺍니다.
- 이미 다른 정산에 매칭된 거래(`external_settlement.matched_internal_transaction_id`)는 뺍니다.
- 대변 엔트리의 통화가 하나인 거래만 후보가 됩니다.
- 하루에 최대 50,000건까지 읽고, 날짜별로 최근 14일치를 메모리에 둡니다.

### 매칭 규칙

규칙은 순서대로 적용하고, 하나라도 통과하지 못하면 그 후보를 버립니다.

| 순서 | 규칙 | 통과 조건 | 실패 사유 |
| :--- | :--- | :--- | :--- |
| 1 | `TimeToleranceRule` | 정산일과 거래일의 UTC 날짜 차이가 3일 이하 | `TIME_WINDOW_EXCEEDED` |
| 2 | `AmountToleranceRule` | 통화·자산 유형이 같고, 금액 차이가 허용 한도 이하 | `CURRENCY_MISMATCH`, `AMOUNT_MISMATCH` |
| 3 | `FuzzyTextMatchingRule` | 항상 통과. 설명 문자열의 레벤슈타인 유사도를 0~100점으로 계산 | 없음 |

금액 허용 한도는 두 값 중 큰 쪽입니다.

```text
허용 한도 = max(정산 금액 × amount-tolerance-ratio, 통화 최소 단위 × amount-tolerance-min-units)
기본값    = max(정산 금액 × 3.5%, 최소 단위 × 100)      예: KRW 10,000원 → max(350원, 100원) = 350원
```

규칙을 모두 통과한 후보 수에 따라 결과가 갈립니다.

| 통과 후보 | 결과 |
| :--- | :--- |
| 1건 | 매칭. 차액(정산액 − 내부 거래액)이 0이 아니면 `ReconciliationFeeAdjustedEvent` 발행 |
| 2건 이상 | 오매칭 위험으로 거부(`AMBIGUOUS_MATCH`) |
| 0건 | 마지막 후보의 실패 사유로 거부 |

거부된 정산은 `UNMATCHED`가 되고 `reconciliation_dead_letter`에 남습니다.

> [!NOTE]
> - 통과 후보가 2건 이상이면 거부하므로, 규칙 점수로 후보를 고르는 경우는 현재 없습니다.
> - `AMBIGUOUS_MATCH`는 `FailureReason`에 없는 값이라 데드레터에 `failure_reason = SYSTEM_ERROR`, `error_message = AMBIGUOUS_MATCH`로 기록됩니다.

### 1:1 매칭 보장

`external_settlement`는 파티션 테이블이라 파티션 키가 없는 전역 유일 제약을 걸 수 없습니다. 그래서 매칭 관계를 비파티션 테이블 `settlement_match`에 따로 기록합니다.

- 기본키 `internal_transaction_id`: 내부 거래 하나는 정산 하나에만 매칭됩니다.
- 유일 제약 `(external_settlement_id, settlement_date)`: 정산 하나는 내부 거래 하나에만 매칭됩니다.
- 이 행은 청크 트랜잭션과 분리된 독립 트랜잭션에서 씁니다. 다른 정산이 이미 선점했으면 그 정산을 `UNMATCHED`로 돌리고 `DUPLICATE_MATCH` 데드레터를 남깁니다.

### 실패 사유 목록

`FailureReason`: `AMOUNT_MISMATCH`, `TEXT_NOT_FOUND`, `TIME_WINDOW_EXCEEDED`, `CURRENCY_MISMATCH`, `DUPLICATE_MATCH`, `SYSTEM_ERROR`.
데드레터를 수동으로 해소하는 방법은 [데드레터 처리](Dead-Letters)를 보십시오.

## 주요 테이블 관계

스키마는 [`db/migration`](https://github.com/RaonJena99/multi-currency-ledger-service/tree/main/src/main/resources/db/migration)의 Flyway 마이그레이션 기준입니다.

```mermaid
erDiagram
    accounts ||--o{ monthly_account_ledgers : "account_id"
    accounts ||--o{ transaction_entries : "account_id (FK)"
    transactions ||--|{ transaction_entries : "transaction_id (FK)"
    transactions |o--o| settlement_match : "internal_transaction_id"
    external_settlement |o--o| settlement_match : "external_settlement_id"
    external_settlement |o--o| transactions : "matched_internal_transaction_id"
    external_settlement ||--o{ reconciliation_dead_letter : "external_settlement_id"

    accounts {
        uuid id PK
        varchar owner_name
        varchar status
        varchar base_currency
    }
    monthly_account_ledgers {
        bigint id PK
        uuid account_id
        varchar asset_code
        varchar ledger_month "yyyy-MM"
        numeric balance
        varchar balance_currency
        numeric average_unit_price
        varchar average_unit_price_currency
        boolean carried_forward
        bigint version
    }
    transactions {
        uuid id PK "거래 ID 또는 정산 ID"
        varchar transaction_type
        varchar description
        timestamptz transacted_at
    }
    transaction_entries {
        bigint id PK
        uuid transaction_id FK
        uuid account_id FK
        varchar entry_type
        varchar asset_code
        numeric quantity
        numeric unit_price
        numeric exchange_rate
        numeric amount
        numeric realized_pnl
    }
    external_settlement {
        uuid id PK
        timestamptz settlement_date PK "파티션 키"
        varchar external_reference_id
        varchar institution_code
        numeric amount
        varchar currency_code
        varchar status
        uuid matched_internal_transaction_id
    }
    settlement_match {
        uuid internal_transaction_id PK
        uuid external_settlement_id UK
        timestamptz settlement_date UK
        timestamptz matched_at
    }
    reconciliation_dead_letter {
        bigint id PK
        uuid external_settlement_id
        varchar failure_reason
        varchar error_message
        boolean is_resolved
        jsonb handler_enrichment_payload
    }
```

외래키가 실제로 걸린 곳은 `transaction_entries`의 `transaction_id`, `account_id` 두 개뿐입니다. 나머지 관계는 애플리케이션이 지킵니다.

그 밖의 테이블:

| 테이블 | 용도 |
| :--- | :--- |
| `idempotency_records` | 매수·매도 멱등성 키 |
| `outbox_events` | 아웃박스. 처리 여부, 재시도 횟수, 다음 시도 시각, 데드레터 여부, 선점 시각 |
| `ledger_dead_letters` | 원장 기록에 끝내 실패한 Kafka 메시지 |
| `shedlock` | 스케줄 작업 분산 락 |
| `BATCH_*` | Spring Batch 메타 테이블. 기동 시 자동 생성(`spring.batch.jdbc.initialize-schema: always`) |
| `market_data` | baseline 스키마에 남아 있지만 현재 코드에서 쓰지 않음 |
