자동 처리에 실패한 건은 세 곳에 격리됩니다. 종류마다 원인과 저장 위치, 해소 방법이 다릅니다.
이 페이지는 각 데드레터를 확인하고 해소하는 절차를 정리합니다.

## 한눈에 보기

| 종류 | 실패한 단계 | 저장 위치 | 격리 시점의 상태 | 해소 방법 |
| :--- | :--- | :--- | :--- | :--- |
| [아웃박스 데드레터](#아웃박스-데드레터) | 원장 커맨드를 Kafka로 발행 | `outbox_events` (`dead_letter = true`) | 잔고는 바뀌었고 분개는 아직 없음 | 관리자 API로 재발행 |
| [원장 데드레터](#원장-데드레터) | Kafka에서 받은 커맨드로 분개 기록 | `LedgerRecordingCommand.DLT` 토픽 → `ledger_dead_letters` | 매매: 잔고는 바뀌었고 분개는 없음<br>수수료 보정: 둘 다 반영 안 됨 | API 없음. 수동 재처리 후 SQL로 해결 표시 |
| [대사 데드레터](#대사-데드레터) | 외부 정산과 내부 거래 자동 매칭 | `reconciliation_dead_letter` | 정산 상태가 `UNMATCHED` | 관리자 API로 수동 매칭 |

```mermaid
flowchart LR
  T[매수·매도 트랜잭션] -->|같은 트랜잭션| O[(outbox_events)]
  O -->|릴레이 5초 주기| K[[LedgerRecordingCommand]]
  O -. 10번째 발행 실패 .-> OD[아웃박스 데드레터]
  K --> C[원장 컨슈머]
  C -->|분개 저장| DB[(transactions)]
  C -. 재시도 소진 .-> DLT[[LedgerRecordingCommand.DLT]]
  DLT --> LD[(ledger_dead_letters)]
  B[월간 대사 배치] -. 매칭 실패 .-> RD[(reconciliation_dead_letter)]
```

### 관리자 API 호출 준비

아래 예시는 모두 관리자 권한이 필요합니다. 헤더를 변수로 묶어 두면 편합니다.

```bash
BASE=http://localhost:8080
AUTH=(-H "X-Auth-Subject: operator" -H "X-Auth-Roles: ADMIN" -H "X-Gateway-Secret: $GATEWAY_SHARED_SECRET")
```

DB 조회는 `deploy/`에서 `docker compose exec postgres psql -U ledger_admin -d ledger_db`로 접속해 실행합니다.

---

## 아웃박스 데드레터

### 발생 조건

[`OutboxRelayWorker`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/outbox/OutboxRelayWorker.java)가 5초마다(직전 실행이 끝난 뒤 5초) 미처리 이벤트를 최대 100건 선점해 Kafka로 발행합니다.
선점은 `FOR UPDATE SKIP LOCKED`라서 여러 노드가 같은 이벤트를 발행하지 않습니다.

발행이 실패하면 [`OutboxEvent.recordFailure`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/outbox/OutboxEvent.java)가 다음처럼 처리합니다.

- `retry_count`를 1 올리고 `error_message`(최대 500자)를 기록합니다.
- 다음 시도 시각 `next_attempt_at`을 지수 백오프로 미룹니다: `min(30초 × 2^(실패 횟수 − 1), 600초)`
- **10번째 실패**에서 `dead_letter = true`, `processed = true`가 됩니다. 이후로는 폴링 대상에서 영구히 빠집니다.

| 실패 횟수 | 1 | 2 | 3 | 4 | 5 | 6~9 | 10 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 다음 시도까지 | 30초 | 60초 | 120초 | 240초 | 480초 | 600초 | 데드레터 |

첫 실패부터 10번째 실패까지 대기 시간의 합은 약 55분(3,330초)입니다. 브로커 장애가 이보다 짧으면 이벤트는 복구 후 자동으로 발행됩니다.

그 밖의 규칙:

- 선점한 뒤 5분이 지나도록 결과가 기록되지 않은 이벤트(`locked_at`)는 워커가 죽은 것으로 보고 다시 가져옵니다.
- 프로듀서는 메타데이터를 얻지 못하면 5초(`max.block.ms`) 뒤 실패합니다. 이 경우도 발행 실패로 집계됩니다.

### 확인

```bash
curl -s "${AUTH[@]}" "$BASE/api/v1/admin/outbox/dead-letters?limit=100"
```

오래된 순으로 최대 `limit`건(1~1000, 기본 100)을 돌려줍니다. `totalCount`는 전체 데드레터 수입니다.

```json
{
  "totalCount": 1,
  "deadLetters": [
    {
      "id": 1051,
      "aggregateType": "Ledger",
      "aggregateId": "3f0c9a52-…",
      "eventType": "LedgerRecordingCommand",
      "retryCount": 10,
      "errorMessage": "…",
      "createdAt": "2026-09-01T02:13:44.120Z"
    }
  ]
}
```

- `aggregateId`는 계좌 ID이고, Kafka 메시지 키로도 쓰입니다.
- `eventType`은 발행할 토픽 이름입니다. 현재 아웃박스에 쌓이는 이벤트는 모두 `LedgerRecordingCommand`입니다.

아직 데드레터가 되기 전의 적체는 SQL로 봅니다.

```sql
SELECT count(*) FILTER (WHERE NOT processed AND NOT dead_letter) AS pending,
       count(*) FILTER (WHERE dead_letter)                        AS dead,
       min(created_at) FILTER (WHERE NOT processed AND NOT dead_letter) AS oldest_pending
FROM outbox_events;
```

### 재발행 전 점검

- **원인이 해소됐는지** 확인하십시오. 대개 Kafka 장애입니다. `docker compose ps kafka`, 그리고 앱 로그에서 `Failed to process OutboxEvent ID`가 더 찍히지 않는지 봅니다.
- 원인이 남아 있으면 재발행한 이벤트가 다시 10번 실패해 데드레터로 돌아옵니다.
- 재발행은 중복 분개를 만들지 않습니다. 원장 기록이 거래 ID로 멱등이기 때문입니다.

### 재발행

```bash
# 한 건
curl -s -X POST "${AUTH[@]}" "$BASE/api/v1/admin/outbox/dead-letters/1051/requeue"

# 오래된 순으로 최대 limit 건 (1~10000, 기본 1000)
curl -s -X POST "${AUTH[@]}" "$BASE/api/v1/admin/outbox/dead-letters/requeue-all?limit=1000"
# {"requeuedCount":1}
```

- 재발행은 `dead_letter`, `processed`, `retry_count`, `next_attempt_at`, `locked_at`을 처음 상태로 되돌립니다. 다음 릴레이 주기(5초 안)에 다시 발행됩니다.
- 한 건 재발행의 응답은 본문 없는 200입니다.
- 데드레터가 아닌 이벤트를 지정하면 422 `DOMAIN_RULE_VIOLATION`입니다.
- 없는 ID를 지정하면 404 `OUTBOX_EVENT_NOT_FOUND`입니다.

재발행 후 목록을 다시 조회해 `totalCount`가 줄었는지 확인합니다.

---

## 원장 데드레터

### 발생 조건

원장 컨슈머(`LedgerRecordingCommand` 토픽, 그룹 `ledger-recording-group`)의 실패는 [`KafkaConfig`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/config/KafkaConfig.java)의 에러 핸들러가 예외 종류별로 처리합니다.

| 예외 | 처리 |
| :--- | :--- |
| DB 일시 장애: 커넥션 실패, `TransientDataAccessException`(낙관적 락 충돌 포함), SQLSTATE `08xxx` | DLT로 보내지 않습니다. 1초에서 시작해 2배씩, 최대 30초 간격으로 DB가 돌아올 때까지 재시도합니다. 그동안 같은 파티션의 뒤 메시지도 기다립니다 |
| JSON 역직렬화 실패(`JacksonException`), `IllegalArgumentException`(지원하지 않는 거래 유형 등) | 재시도 없이 바로 DLT |
| 그 밖의 예외 (예: 대차 불일치 `DoubleEntryImbalanceException`) | 1초 간격으로 3번 재시도한 뒤 DLT |

DLT 컨슈머(`LedgerRecordingCommand.DLT`, 그룹 `ledger-dlt-alert-group`)는 메시지를 받으면 다음을 합니다.

- `ledger_dead_letters`에 원본 페이로드, 실패 원인, correlation ID를 저장합니다.
- 지표 `ledger_dead_letter_count_total`을 1 올립니다.
- `[CRITICAL] 원장 기록 완전 실패 (DLT)` 로그를 ERROR로 남깁니다.

DLT 컨슈머 자신이 실패하면(대개 DB 장애) 메시지를 `.DLT.DLT`가 아니라 같은 DLT 토픽 뒤로 다시 넣습니다. 원인이 복구될 때까지 유실 없이 순환합니다.

> [!IMPORTANT]
> 매매 거래의 원장 데드레터는 **잔고는 이미 바뀌었는데 대응하는 분개가 없다**는 뜻입니다. 반드시 처리해야 합니다.
> 수수료 보정(`FEE_ADJUSTMENT`)은 잔고 반영과 분개가 같은 트랜잭션이라 둘 다 반영되지 않은 상태입니다.

### 확인

조회 API는 없습니다. SQL로 봅니다.

```sql
SELECT id, created_at, correlation_id, left(error_message, 200) AS error, payload
FROM ledger_dead_letters
WHERE is_resolved = false
ORDER BY created_at DESC;
```

- `payload`는 원본 원장 커맨드 JSON입니다. 거래 ID는 매매면 `tradeId`, 수수료 보정이면 `settlementId` 필드에 있습니다.
- `correlation_id`로 앱 로그를 검색하면 원래 요청부터 실패까지 따라갈 수 있습니다([모니터링](Monitoring#로그)).
- 분개가 이미 기록됐는지는 거래 ID로 확인합니다. 원장 거래의 ID는 거래 ID와 같습니다.

```sql
SELECT id, transaction_type, transacted_at FROM transactions WHERE id = '<거래 ID>';
```

### 재처리 전 점검

- **원인을 먼저 고치십시오.** `error_message`를 봅니다.
  - `Imbalance ... exceeds the rounding allowance`: 반올림으로 설명되지 않는 대차 차이입니다. 계산 오류 신호이므로 코드를 먼저 고쳐야 합니다.
  - 역직렬화 실패, `Unsupported trade type`: 페이로드 자체의 문제입니다. 그대로 다시 보내면 또 실패합니다.
  - DB 장애로 보이는 메시지: 일반적으로는 DLT까지 오지 않습니다. 오류 메시지를 자세히 확인하십시오.
- 같은 거래 ID로 분개가 이미 있다면 재처리할 필요가 없습니다. [해결 표시](#해결-표시)만 합니다.

### 재처리 (수동)

앱이 제공하는 재처리 경로는 없습니다. 같은 페이로드를 아웃박스에 다시 넣으면 릴레이가 `LedgerRecordingCommand`로 발행하고, 원장 컨슈머가 다시 처리합니다.
분개 기록은 거래 ID로 멱등이라 이미 기록된 거래라면 무시됩니다.

```sql
INSERT INTO outbox_events
    (id, aggregate_type, aggregate_id, event_type, payload, correlation_id,
     processed, retry_count, dead_letter, created_at, updated_at)
SELECT nextval('outbox_event_seq'), 'Ledger', payload::jsonb ->> 'accountId', 'LedgerRecordingCommand',
       payload, correlation_id, false, 0, false, now(), now()
FROM ledger_dead_letters
WHERE id = <데드레터 ID>;
```

- `aggregate_type`, `aggregate_id`, `event_type`은 앱이 아웃박스 행을 만들 때와 같은 값입니다([`AccountOutboxAcl`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/infrastructure/acl/AccountOutboxAcl.java)).
- 5초 안에 발행됩니다. 위의 `transactions` 조회로 분개가 생겼는지 확인하십시오.
- 다시 실패하면 새 `ledger_dead_letters` 행이 생깁니다.

### 해결 표시

해결 표시 API도 없습니다. 분개를 확인한 뒤 SQL로 표시합니다.

```sql
UPDATE ledger_dead_letters
SET is_resolved = true, resolved_at = now(), updated_at = now()
WHERE id = <데드레터 ID>;
```

지표 `ledger_dead_letter_count_total`은 누적 카운터라서 해결해도 줄지 않고, 앱이 재시작되면 0부터 다시 셉니다. 미해결 건수는 DB에서 확인하십시오.

---

## 대사 데드레터

> [!NOTE]
> PG 정산 적재를 호출하는 곳이 아직 없어서, 현재 운영에서는 대사 데드레터가 생기지 않습니다. 아래는 정산 데이터가 적재됐을 때의 동작입니다.

### 발생 조건

월간 대사 배치는 매월 1일 04:00(UTC)에 전월 정산을 대상으로 돕니다. 실행 시각은 `ledger.reconciliation.cron`으로 바꿀 수 있습니다([설정](Configuration)).
배치는 정산 1건마다 정산일 전후 3일(UTC)의 내부 거래를 후보로 모아 규칙을 순서대로 적용합니다.

1. 시간: 정산일과 거래일(UTC 날짜 기준)의 차이가 3일 이내
2. 금액: 통화·자산 유형이 같고, 차이가 `max(정산 금액 × 3.5%, 통화 최소 단위 × 100)` 이내
3. 텍스트 유사도: 점수만 매기고 실패시키지 않음

매칭에 실패하면 정산 상태를 `UNMATCHED`로 바꾸고 `reconciliation_dead_letter`에 행을 남깁니다.

| `failure_reason` | 원인 |
| :--- | :--- |
| `TIME_WINDOW_EXCEEDED` | 3일 이내 후보가 없음. 후보가 하나도 없을 때도 이 값입니다 |
| `AMOUNT_MISMATCH` | 금액 차이가 허용 오차를 넘음 |
| `CURRENCY_MISMATCH` | 통화 또는 자산 유형이 다름 |
| `DUPLICATE_MATCH` | 최적 후보가 이미 다른 정산과 매칭되어 있음 |
| `AMBIGUOUS_MATCH` | 규칙을 모두 통과한 후보가 둘 이상이라 어느 거래와 매칭할지 정할 수 없음. 오매칭을 막으려고 수동 대사로 넘깁니다 |
| `SYSTEM_ERROR` | 위로 분류되지 않은 사유 |
| `TEXT_NOT_FOUND` | 열거형에는 있지만 현재 규칙이 만들지 않습니다 |

통과한 후보가 없는데 후보가 여럿이었다면 **마지막으로 평가한 후보**의 실패 사유가 남습니다. 사유가 가장 가까웠던 후보를 뜻하지는 않습니다.

### 확인

목록 API는 없습니다. SQL로 봅니다.

```sql
SELECT d.id, d.failure_reason, d.error_message, d.created_at,
       s.id AS settlement_id, s.settlement_date, s.amount, s.currency_code, s.description
FROM reconciliation_dead_letter d
JOIN external_settlement s ON s.id = d.external_settlement_id
WHERE d.is_resolved = false
ORDER BY d.created_at DESC;
```

### 해소 전 점검

- 매칭할 내부 거래를 직접 찾아 금액, 시각, 계좌를 확인합니다.
- 그 거래가 다른 정산에 이미 매칭되지 않았는지 확인합니다.

```sql
SELECT * FROM settlement_match WHERE internal_transaction_id = '<내부 거래 ID>';
```

- 수수료 보정액의 **부호**를 정합니다. 양수는 고객의 법정화폐 잔고를 늘리고(초과 수취분 환불), 음수는 줄입니다(추가 징수). 자동 대사에서는 `정산 금액 − 내부 거래 금액`이 보정액이 됩니다.

### 수동 매칭

```bash
curl -s -X POST "${AUTH[@]}" -H "Content-Type: application/json" \
  "$BASE/api/v1/admin/reconciliations/dead-letters/42/resolve" \
  -d '{
        "internalTransactionId": "7b1e4c1a-…",
        "feeAmount": -1500,
        "feeAssetType": "FIAT",
        "feeCurrency": "KRW"
      }'
```

한 트랜잭션에서 다음을 처리하고, 성공하면 본문 없는 200을 돌려줍니다.

1. 데드레터를 해결 상태로 바꿉니다.
2. `settlement_match`에 매칭을 기록합니다. DB 제약으로 1:1이 강제됩니다.
3. 정산 상태를 `MANUALLY_RESOLVED`로 바꿉니다.
4. 보정액이 0이 아니면 수수료 보정 이벤트를 아웃박스에 넣습니다. 원장 컨슈머가 분개를 기록하고 고객 잔고에도 반영합니다.

수수료 필드 규칙:

- `feeAmount`, `feeAssetType`, `feeCurrency`는 셋 다 넣거나 셋 다 빼야 합니다. 일부만 넣으면 400입니다.
- 셋 다 넣고 `feeAmount`가 0이면 보정 없음으로 처리합니다.
- 통화와 자산 유형은 정산 건과 같아야 합니다. 다르면 400입니다.

| 응답 | 원인 |
| :--- | :--- |
| 400 `INVALID_INPUT` | 데드레터 ID가 없음, 내부 거래가 없음, 수수료 입력이 불완전하거나 통화가 다름 |
| 422 `DOMAIN_RULE_VIOLATION` | 이미 해결된 데드레터, 내부 거래가 이미 다른 정산과 매칭됨 |
| 422 `INVALID_SETTLEMENT_STATE` | 정산 상태가 `UNMATCHED`가 아님 |

실패하면 트랜잭션 전체가 롤백되므로 데드레터는 미해결로 남습니다.
