> 이 서비스가 제공하는 HTTP API의 요청·응답 형식과 오류 코드를 정리합니다. 클라이언트나 게이트웨이를 연동할 때 봅니다.
> 모든 본문은 JSON(`Content-Type: application/json`)입니다.

**이 페이지에서** · [엔드포인트 목록](#엔드포인트-목록) · [인증](#인증) · [공통 규칙](#공통-규칙) · [매수·매도](#매수매도) · [포트폴리오 조회](#포트폴리오-조회) · [데드레터 조회](#아웃박스-데드레터-조회) · [데드레터 재발행](#아웃박스-데드레터-재발행) · [대사 데드레터 해소](#대사-데드레터-해소) · [Actuator](#actuator) · [오류 코드](#오류-코드) · [curl 예시](#curl-예시)

## 엔드포인트 목록

Actuator를 뺀 모든 경로는 `/api/v1`로 시작합니다. 아래 표는 그 뒷부분만 적었습니다.

### 고객 API

권한: 인증 + 계좌 소유자

| 기능 | 요청 |
| :--- | :--- |
| [매수](#매수매도) | `POST /accounts/{accountId}/trades/buy` |
| [매도](#매수매도) | `POST /accounts/{accountId}/trades/sell` |
| [포트폴리오 조회](#포트폴리오-조회) | `GET /portfolios/{accountId}` |

### 관리자 API

권한: 관리자

| 기능 | 요청 |
| :--- | :--- |
| [데드레터 조회](#아웃박스-데드레터-조회) | `GET /admin/outbox/dead-letters` |
| [데드레터 재발행](#아웃박스-데드레터-재발행) | `POST /admin/outbox/dead-letters/{eventId}/requeue` |
| [데드레터 일괄 재발행](#아웃박스-데드레터-재발행) | `POST /admin/outbox/dead-letters/requeue-all` |
| [대사 데드레터 해소](#대사-데드레터-해소) | `POST /admin/reconciliations/dead-letters/{deadLetterId}/resolve` |

### 공개 API

권한: 없음

| 기능 | 요청 |
| :--- | :--- |
| [헬스 체크](#actuator) | `GET /actuator/health`, `/actuator/health/**` |
| [애플리케이션 정보](#actuator) | `GET /actuator/info` |
| [Prometheus 지표](#actuator) | `GET /actuator/prometheus` |

- 위 목록에 없는 경로는 모두 거부합니다(`denyAll`). 인증 없이 호출하면 401, 인증된 상태면 403입니다.
- 계좌를 만들거나 입금하는 API는 없습니다. 계좌와 초기 잔고는 DB에 직접 넣어야 합니다([개발 가이드](개발-가이드#거래를-시험하려면)).

## 인증

이 서비스는 토큰을 직접 검증하지 않습니다. 앞단의 API 게이트웨이가 토큰을 검증한 뒤 넣어 준 헤더를 신뢰합니다.

| 헤더 | 필수 | 내용 |
| :--- | :--- | :--- |
| `X-Auth-Subject` | 예 | 주체 식별자 |
| `X-Auth-Account-Id` | 아니요 | 주체가 소유한 계좌 UUID |
| `X-Auth-Roles` | 아니요 | 쉼표로 구분한 역할 목록 |
| `X-Gateway-Secret` | 조건부 | 게이트웨이 공유 시크릿 |

### 판정 규칙

- **주체:** `X-Auth-Subject`가 없거나 비어 있으면 익명 요청으로 처리합니다.
- **계좌:** `X-Auth-Account-Id`의 형식이 틀리면 계좌 없는 주체로 처리합니다.
- **관리자:** `X-Auth-Roles`를 쉼표로 나눈 토큰 중 하나가 정확히 `ADMIN` 또는 `ROLE_ADMIN`이면 관리자입니다. 대소문자는 구분하지 않습니다. `NOT_ADMIN`, `ADMIN_READONLY` 같은 값은 관리자가 아닙니다.
- **권한:** 인증된 주체는 모두 `ROLE_CUSTOMER`를 받습니다. 관리자는 `ROLE_ADMIN`을 추가로 받습니다.
- **게이트웨이 시크릿:** `ledger.security.gateway-secret`을 설정한 경우에만 필수입니다. `X-Gateway-Secret`이 없거나 값이 다르면 익명 요청이 됩니다. 비교는 상수 시간으로 합니다.
- **헤더 중복:** `X-Auth-Subject`, `X-Auth-Account-Id`, `X-Auth-Roles`, `X-Gateway-Secret` 중 하나라도 두 번 이상 오면 인증하지 않습니다(401). 게이트웨이가 헤더를 교체하지 않고 덧붙일 때 클라이언트 값이 채택되는 것을 막습니다.

> [!WARNING]
> `GATEWAY_SHARED_SECRET`을 설정하지 않으면 누구나 위 헤더를 직접 보내 다른 사람이나 관리자로 행세할 수 있습니다. 설정 방법은 [설정](설정)을 보십시오.

JWT를 직접 검증하려면 [`PrincipalResolver`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/security/PrincipalResolver.java)를 구현한 빈을 등록하십시오. 기본 구현체를 대신합니다.

### 계좌 소유권 검사

계좌 경로(`/accounts/{accountId}`, `/portfolios/{accountId}`)는 컨트롤러 진입 시 [`AccountOwnershipGuard`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/security/AccountOwnershipGuard.java)가 소유권을 확인합니다.

| 상황 | 결과 |
| :--- | :--- |
| 관리자 | 모든 계좌에 접근 가능 |
| `X-Auth-Account-Id`가 경로의 `accountId`와 같음 | 통과 |
| `X-Auth-Account-Id`가 없거나 다름 | 403 `FORBIDDEN` |

## 공통 규칙

### Correlation ID

`X-Correlation-Id` 헤더(선택)로 요청 추적 ID를 보낼 수 있습니다. 이 값은 로그(`correlation_id`)와 아웃박스 이벤트를 거쳐 Kafka 헤더까지 전달됩니다.

- 허용 문자는 `A-Z a-z 0-9 . _ : -`이고 최대 100자입니다.
- 헤더가 없거나 규칙을 벗어나면 서버가 UUID를 새로 발급합니다.
- 응답 헤더로는 돌려주지 않습니다.

### 오류 응답 형식

모든 오류는 같은 형식([`ErrorResponse`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/exception/ErrorResponse.java))으로 응답합니다.

```json
{
  "code": "INSUFFICIENT_BALANCE",
  "message": "..."
}
```

- **`code`:** 기계가 판별하는 값입니다. 전체 목록은 [오류 코드](#오류-코드)에 있습니다.
- **`message`:** 사람이 읽는 설명입니다. 5xx와 `DOMAIN_RULE_VIOLATION`은 내부 사정을 숨기려고 고정 문구를 돌려줍니다.

## 매수·매도

권한: 인증 + 계좌 소유자

```text
POST /api/v1/accounts/{accountId}/trades/buy
POST /api/v1/accounts/{accountId}/trades/sell
```

매수는 결제 통화 잔고를 차감하고, 대상 자산 잔고와 평균 단가를 늘립니다. 매도는 대상 자산 잔고를 차감하고, 대금을 결제 통화 잔고에 더합니다. 잔고는 응답 전에 바뀌고, 복식부기 분개는 Kafka를 거쳐 비동기로 기록됩니다([아키텍처](아키텍처)).

### 요청 본문

모든 필드가 필수입니다.

| 필드 | 타입 | 규칙 |
| :--- | :--- | :--- |
| `idempotencyKey` | string | 최대 128자 |
| `targetAssetCode` | string | 최대 10자, 대문자로 변환 |
| `targetAssetType` | string | `FIAT`, `STOCK`, `CRYPTO`, `POINT` 중 하나 |
| `paymentCurrency` | string | 최대 10자, 대문자로 변환, ISO 4217 통화 |
| `quantity` | number | 양수 |
| `unitPrice` | number | 양수, 결제 통화 기준 1단위 가격 |

- `idempotencyKey`, `targetAssetCode`, `paymentCurrency`는 공백일 수 없습니다.
- `targetAssetCode`는 앞뒤 공백을 지운 뒤 대문자로 바꿉니다.
- `quantity`와 `unitPrice`는 정수부 최대 18자리, 소수부 최대 100자리입니다.

```json
{
  "idempotencyKey": "order-20260927-0001",
  "targetAssetCode": "BTC",
  "targetAssetType": "CRYPTO",
  "paymentCurrency": "KRW",
  "quantity": 0.01,
  "unitPrice": 145000000
}
```

### 서버 검증

본문 형식을 검증한 다음 아래 순서로 확인합니다.

1. **멱등성 재전송:** 같은 키로 완료된 거래가 있으면 시세 조회 없이 그 `tradeId`를 바로 돌려줍니다.
2. **자산 코드와 유형:**
   - 결제 통화가 ISO 4217이 아니면 `UNSUPPORTED_ASSET`입니다.
   - `FIAT`인데 ISO 4217 코드가 아니어도 `UNSUPPORTED_ASSET`입니다.
   - ISO 4217 코드인데 `FIAT`가 아니면 `INVALID_INPUT`입니다.
   - 설정된 암호화폐 심볼인데 `CRYPTO`가 아니면 `INVALID_INPUT`입니다.
   - 대상과 결제 통화가 같은 법정화폐여도 `INVALID_INPUT`입니다.
3. **계좌:** 계좌가 없으면 `ACCOUNT_NOT_FOUND`, 상태가 `ACTIVE`가 아니면 `INVALID_ACCOUNT_STATE`입니다.
4. **시세:** 대상 자산→결제 통화 시세를 조회합니다. 실패하면 `MARKET_DATA_UNAVAILABLE` 또는 `EXCHANGE_RATE_UNAVAILABLE`입니다. 시세 공급자가 없는 코드는 `UNSUPPORTED_ASSET`입니다.
5. **단가 편차:** `unitPrice`가 시장 시세에서 허용 비율보다 벗어나면 `INVALID_INPUT`입니다. 기본 2%이고 `ledger.trade.max-price-deviation-ratio`로 바꿉니다.
6. **최소 거래 대금:** `quantity × unitPrice`가 결제 통화 최소 단위(예: KRW 1원, USD 0.01달러)보다 작으면 `BELOW_MINIMUM_NOTIONAL`입니다.
7. **잔고:** 매수는 결제 통화, 매도는 대상 자산의 잔고가 모자라면 `INSUFFICIENT_BALANCE`입니다.

수량은 자산 소수 자릿수에 맞춰 반올림합니다. 대금은 고객이 내는 쪽(매수)은 올림, 받는 쪽(매도)은 내림합니다. 자세한 규칙은 [도메인 모델](도메인-모델)에 있습니다.

### 멱등성

- **범위:** 키는 계좌 + 연산 종류(BUY/SELL) 단위로 구분합니다. 다른 계좌나 매수·매도 사이에서는 같은 키를 써도 충돌하지 않습니다.
- **완료된 키:** 다시 요청하면 200과 기존 `tradeId`를 돌려줍니다. 요청 본문이 달라도 비교하지 않고 기존 거래를 돌려줍니다.
- **처리 중인 키:** 409 `DUPLICATE_REQUEST`입니다.
- **보관 기간:** 키는 7일 뒤 삭제됩니다(매일 03:00 UTC 정리). 그 뒤 같은 키는 새 요청으로 처리됩니다.

### 응답

`200 OK`

```json
{
  "tradeId": "0b6f3a52-2f7e-4d7b-9d0e-4c1c9f7a2b11"
}
```

`tradeId`는 원장 분개의 거래 ID로도 쓰입니다. [대사 데드레터 해소](#대사-데드레터-해소)의 `internalTransactionId`에 이 값을 넣습니다.

### 주요 실패

| 상태 | code | 상황 |
| :--- | :--- | :--- |
| 400 | `INVALID_INPUT` | 본문 검증 실패, 자산 유형 모순, 단가 편차 초과 |
| 401 | `UNAUTHORIZED` | 인증 헤더 없음 |
| 403 | `FORBIDDEN` | 남의 계좌 |
| 404 | `ACCOUNT_NOT_FOUND` | 계좌 없음 |
| 409 | `INSUFFICIENT_BALANCE` | 잔고 부족 |
| 409 | `DUPLICATE_REQUEST` | 같은 키가 처리 중 |
| 409 | `CONCURRENCY_CONFLICT` | 동시 수정 충돌이 3번 시도해도 계속됨 |
| 422 | `BELOW_MINIMUM_NOTIONAL` | 거래 대금이 최소 단위 미만 |
| 422 | `INVALID_ACCOUNT_STATE` | 계좌가 `SUSPENDED` 또는 `CLOSED` |
| 422 | `UNSUPPORTED_ASSET` | 시세 공급자가 없거나 ISO 4217이 아닌 코드 |
| 503 | `MARKET_DATA_UNAVAILABLE` | 시세 공급자 장애, 캐시도 없음 |
| 503 | `EXCHANGE_RATE_UNAVAILABLE` | 시세 공급자 장애, 캐시 시세가 5분 넘음 |

503은 재시도할 만한 오류입니다. 재시도할 때는 **같은 `idempotencyKey`**를 쓰십시오.

## 포트폴리오 조회

권한: 인증 + 계좌 소유자

```text
GET /api/v1/portfolios/{accountId}
```

계좌의 자산별 최신 잔고를 현재 시세로 평가합니다. 잔고 스냅샷은 Redis 캐시를 먼저 읽고, 거래나 잔고 보정이 커밋되면 캐시를 지웁니다. Redis가 장애면 DB에서 바로 읽습니다.

### 응답

`200 OK`

| 필드 | 설명 |
| :--- | :--- |
| `totalAssetValue` | 평가에 성공한 자산의 평가액 합계 |
| `totalUnrealizedPnl` | 평가에 성공한 자산의 미실현 손익 합계 |
| `isStaleData` | 한 자산이라도 지연 시세를 썼거나 시세를 못 구했으면 `true` |
| `assets[].currentMarketPrice` | 자산 1단위의 기준 통화 시세 |
| `assets[].totalValue` | `currentMarketPrice × quantity` |
| `assets[].unrealizedPnl` | (현재 시세 − 기준 통화로 환산한 평균 단가) × 수량 |
| `assets[].isRateStale` | 이 자산에 지연 시세를 썼거나 시세를 못 구했으면 `true` |

- 합계는 계좌 기준 통화(base currency)로 표시합니다.
- 잔고가 0이어도 원장 행이 있는 자산은 목록에 나옵니다.
- **시세 장애로 실패하지 않습니다.** 공급자가 장애면 캐시 시세를 5분이 넘었어도 지연 데이터로 보여 줍니다.
- 캐시도 없으면 그 자산의 `currentMarketPrice`, `totalValue`, `unrealizedPnl`을 `null`로 두고 합계에서 뺍니다.

<details>
<summary>응답 예시 (자산 2개)</summary>

예시는 읽기 쉽게 자릿수를 줄였습니다. 실제 응답의 숫자는 원장 소수 자릿수가 붙어 더 길 수 있습니다.

```json
{
  "accountId": "3f1c2b7e-8a4d-4f3a-9b61-2d7c5e0a9f10",
  "totalAssetValue": 10012000,
  "totalUnrealizedPnl": 12000,
  "isStaleData": false,
  "assets": [
    {
      "assetCode": "BTC",
      "quantity": 0.01,
      "avgUnitPrice": 145000000,
      "currentMarketPrice": 146200000,
      "totalValue": 1462000,
      "unrealizedPnl": 12000,
      "isRateStale": false
    },
    {
      "assetCode": "KRW",
      "quantity": 8550000,
      "avgUnitPrice": 1,
      "currentMarketPrice": 1,
      "totalValue": 8550000,
      "unrealizedPnl": 0,
      "isRateStale": false
    }
  ]
}
```

</details>

### 주요 실패

| 상태 | code | 상황 |
| :--- | :--- | :--- |
| 401 | `UNAUTHORIZED` | 인증 헤더 없음 |
| 403 | `FORBIDDEN` | 남의 계좌 |
| 404 | `ACCOUNT_NOT_FOUND` | 계좌 없음 |

## 아웃박스 데드레터 조회

권한: 관리자

```text
GET /api/v1/admin/outbox/dead-letters?limit=100
```

Kafka 발행에 최대 횟수(10회)까지 실패해 격리된 아웃박스 이벤트를 오래된 순으로 조회합니다. 처리 절차는 [데드레터 처리](데드레터-처리)를 보십시오.

### 요청

| 쿼리 | 기본값 | 범위 |
| :--- | :--- | :--- |
| `limit` | 100 | 1~1000 |

범위를 벗어난 `limit`는 가까운 경계값으로 맞춥니다.

### 응답

`200 OK`

```json
{
  "totalCount": 1,
  "deadLetters": [
    {
      "id": 42,
      "aggregateType": "Ledger",
      "aggregateId": "3f1c2b7e-8a4d-4f3a-9b61-2d7c5e0a9f10",
      "eventType": "LedgerRecordingCommand",
      "retryCount": 10,
      "errorMessage": "...",
      "createdAt": "2026-09-27T01:23:45.123Z"
    }
  ]
}
```

- **`totalCount`:** `limit`와 상관없이 전체 데드레터 수입니다.
- **`aggregateId`:** 계좌 ID입니다.
- **`errorMessage`:** 마지막 실패 사유를 최대 500자로 자른 값입니다.

### 주요 실패

| 상태 | code | 상황 |
| :--- | :--- | :--- |
| 401 | `UNAUTHORIZED` | 인증 헤더 없음 |
| 403 | `FORBIDDEN` | 관리자가 아님 |

## 아웃박스 데드레터 재발행

권한: 관리자

```text
POST /api/v1/admin/outbox/dead-letters/{eventId}/requeue
POST /api/v1/admin/outbox/dead-letters/requeue-all?limit=1000
```

데드레터를 발행 대기 상태로 되돌립니다. 재시도 횟수를 0으로 초기화하고, 다음 릴레이 주기(5초)에 다시 발행합니다.

### 요청

| 엔드포인트 | 쿼리 |
| :--- | :--- |
| `/{eventId}/requeue` | 없음 |
| `/requeue-all` | `limit` 기본 1000, 범위 1~10000 |

`requeue-all`은 오래된 순으로 최대 `limit`건을 되돌립니다.

### 응답

| 엔드포인트 | 응답 |
| :--- | :--- |
| `/{eventId}/requeue` | `200 OK`, 본문 없음 |
| `/requeue-all` | `200 OK`, `{"requeuedCount": 3}` |

### 주요 실패

| 상태 | code | 상황 |
| :--- | :--- | :--- |
| 403 | `FORBIDDEN` | 관리자가 아님 |
| 404 | `OUTBOX_EVENT_NOT_FOUND` | 존재하지 않는 `eventId` |
| 422 | `DOMAIN_RULE_VIOLATION` | 데드레터 상태가 아닌 이벤트 |

## 대사 데드레터 해소

권한: 관리자

```text
POST /api/v1/admin/reconciliations/dead-letters/{deadLetterId}/resolve
```

자동 매칭에 실패한 외부 정산 건을 관리자가 지정한 내부 거래와 매칭합니다. 필요하면 수수료 차액 보정 분개도 함께 만듭니다.

> [!NOTE]
> PG 정산 적재가 아직 연결되어 있지 않아 실제로는 대사 데드레터가 생기지 않습니다. README의 [시세 공급자](https://github.com/RaonJena99/multi-currency-ledger-service#시세-공급자) 절을 참고하십시오.

### 요청 본문

| 필드 | 타입 | 내용 |
| :--- | :--- | :--- |
| `internalTransactionId` | UUID | 필수. 매칭할 내부 거래 ID |
| `feeAmount` | number | 선택. 보정할 수수료 차액 |
| `feeAssetType` | string | 선택. `FIAT`, `STOCK`, `CRYPTO`, `POINT` |
| `feeCurrency` | string | 선택. 보정 통화 코드 |

- **내부 거래:** 매수·매도 응답의 `tradeId`이며, 분개가 기록된 거래여야 합니다.
- **수수료 필드:** 세 필드는 모두 보내거나 모두 빼야 합니다. 일부만 보내면 400입니다.
- **`feeAmount`:** 정수부 최대 18자리, 소수부 최대 100자리입니다. 0이면 보정하지 않습니다.
- **부호:** 양수면 고객 계좌에 입금(초과 수취분 환불), 음수면 고객 계좌에서 차감(추가 징수)합니다. 반대편은 시스템 수수료 계정입니다.
- **통화:** 보정 통화와 자산 유형은 정산 건과 같아야 합니다. 다르면 400입니다.

```json
{
  "internalTransactionId": "0b6f3a52-2f7e-4d7b-9d0e-4c1c9f7a2b11",
  "feeAmount": -1500,
  "feeAssetType": "FIAT",
  "feeCurrency": "KRW"
}
```

### 응답

`200 OK`, 본문 없음.

### 주요 실패

| 상태 | code | 상황 |
| :--- | :--- | :--- |
| 400 | `INVALID_INPUT` | 데드레터 없음, 내부 거래의 분개 없음 |
| 400 | `INVALID_INPUT` | 수수료 입력 불완전, 보정 통화 불일치 |
| 403 | `FORBIDDEN` | 관리자가 아님 |
| 422 | `DOMAIN_RULE_VIOLATION` | 이미 해소된 데드레터 |
| 422 | `DOMAIN_RULE_VIOLATION` | 내부 거래가 이미 다른 정산과 매칭됨 |
| 422 | `DOMAIN_RULE_VIOLATION` | 원천 정산 데이터 없음 |
| 422 | `INVALID_SETTLEMENT_STATE` | 정산 건이 `UNMATCHED` 상태가 아님 |

## Actuator

노출된 Actuator 엔드포인트는 `health`, `info`, `prometheus` 세 가지뿐입니다.

| 경로 | 권한 | 내용 |
| :--- | :--- | :--- |
| `/actuator/health`, `/actuator/health/**` | 공개 | 상태 확인 |
| `/actuator/info` | 공개 | 애플리케이션 정보 |
| `/actuator/prometheus` | 공개 | Prometheus 지표 |
| 그 외 `/actuator/**` | 관리자 | 노출되지 않음 |

- 헬스의 상세 정보(DB, 서킷 브레이커 등)는 관리자에게만 보입니다.
- Redis는 헬스 검사에서 빠져 있습니다. Redis가 장애여도 `/actuator/health`는 DOWN이 되지 않습니다.
- 지표 설명은 [모니터링](모니터링)에 있습니다.

## 오류 코드

[`GlobalExceptionHandler`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/exception/GlobalExceptionHandler.java)와 [`SecurityConfig`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/security/SecurityConfig.java) 기준 전체 목록입니다. 오류별 대응 방법은 [문제 해결](문제-해결)에 있습니다.

| 상태 | code | 발생 조건 |
| :--- | :--- | :--- |
| 400 | `INVALID_INPUT` | 본문 검증 실패, 깨진 JSON, 경로 변수·enum 타입 오류, 도메인 입력 검증 실패 |
| 401 | `UNAUTHORIZED` | 인증 주체 없음, 게이트웨이 시크릿 불일치, 인증 헤더 중복 |
| 403 | `FORBIDDEN` | 관리자 API를 일반 사용자가 호출, 남의 계좌 접근 |
| 404 | `NOT_FOUND` | 허용된 경로 패턴 안에서 처리할 핸들러가 없음 |
| 404 | `ACCOUNT_NOT_FOUND` | 계좌가 없음 |
| 404 | `OUTBOX_EVENT_NOT_FOUND` | 재발행할 아웃박스 이벤트가 없음 |
| 405 | `METHOD_NOT_ALLOWED` | 지원하지 않는 HTTP 메서드 |
| 409 | `CONCURRENCY_CONFLICT` | 동시 수정 충돌이 3번 시도해도 계속됨 |
| 409 | `INSUFFICIENT_BALANCE` | 잔고 부족 |
| 409 | `DUPLICATE_REQUEST` | 같은 멱등성 키의 요청이 처리 중 |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | `Content-Type`이 JSON이 아님 |
| 422 | `BELOW_MINIMUM_NOTIONAL` | 거래 대금이 결제 통화 최소 단위 미만 |
| 422 | `INVALID_ACCOUNT_STATE` | 계좌가 `ACTIVE`가 아님 |
| 422 | `INVALID_SETTLEMENT_STATE` | 정산 상태 전이 규칙 위반 |
| 422 | `UNSUPPORTED_ASSET` | 시세 공급자가 없는 자산 코드, ISO 4217이 아닌 통화 코드 |
| 422 | `DOMAIN_RULE_VIOLATION` | 현재 상태에서 처리할 수 없는 요청. 메시지는 고정 문구 |
| 그 외 4xx | `CLIENT_ERROR` | 위에 없는 클라이언트 오류(예: 406) |
| 500 | `SYSTEM_CRITICAL_ERROR` | 분개 대차 불일치 |
| 500 | `INTERNAL_SERVER_ERROR` | 처리하지 않은 서버 오류 |
| 503 | `EXCHANGE_RATE_UNAVAILABLE` | 시세 공급자 장애 중 캐시 시세가 5분을 넘김 |
| 503 | `MARKET_DATA_UNAVAILABLE` | 시세 공급자 장애, 캐시도 없음 |

<details>
<summary>code별 원인 예외</summary>

| code | 원인 예외 |
| :--- | :--- |
| `INVALID_INPUT` | `IllegalArgumentException`, Spring MVC 400 예외 |
| `UNAUTHORIZED` | `AuthenticationException`, 인증 진입점 |
| `FORBIDDEN` | `AccessDeniedException`, 접근 거부 핸들러 |
| `NOT_FOUND` | Spring MVC 404 예외 |
| `ACCOUNT_NOT_FOUND` | `AccountNotFoundException` |
| `OUTBOX_EVENT_NOT_FOUND` | `OutboxEventNotFoundException` |
| `METHOD_NOT_ALLOWED` | Spring MVC 405 예외 |
| `CONCURRENCY_CONFLICT` | `OptimisticLockingFailureException` |
| `INSUFFICIENT_BALANCE` | `InsufficientBalanceException` |
| `DUPLICATE_REQUEST` | `DuplicateTradeRequestException` |
| `UNSUPPORTED_MEDIA_TYPE` | Spring MVC 415 예외 |
| `BELOW_MINIMUM_NOTIONAL` | `BelowMinimumNotionalException` |
| `INVALID_ACCOUNT_STATE` | `InvalidAccountStateException` |
| `INVALID_SETTLEMENT_STATE` | `InvalidSettlementStateException` |
| `UNSUPPORTED_ASSET` | `UnsupportedAssetCodeException` |
| `DOMAIN_RULE_VIOLATION` | `IllegalStateException` |
| `CLIENT_ERROR` | Spring MVC 4xx 예외 |
| `SYSTEM_CRITICAL_ERROR` | `DoubleEntryImbalanceException` |
| `INTERNAL_SERVER_ERROR` | 그 밖의 모든 예외 |
| `EXCHANGE_RATE_UNAVAILABLE` | `ArbitrageRiskException` |
| `MARKET_DATA_UNAVAILABLE` | `MarketDataUnavailableException` |

</details>

## curl 예시

`X-Gateway-Secret`은 시크릿을 설정한 경우에만 필요합니다.

### 매수

```bash
ACCOUNT_ID=3f1c2b7e-8a4d-4f3a-9b61-2d7c5e0a9f10

curl -X POST "http://localhost:8080/api/v1/accounts/$ACCOUNT_ID/trades/buy" \
  -H 'Content-Type: application/json' \
  -H 'X-Auth-Subject: user-1' \
  -H "X-Auth-Account-Id: $ACCOUNT_ID" \
  -H "X-Gateway-Secret: $GATEWAY_SHARED_SECRET" \
  -H 'X-Correlation-Id: demo-001' \
  -d '{
        "idempotencyKey": "order-20260927-0001",
        "targetAssetCode": "BTC",
        "targetAssetType": "CRYPTO",
        "paymentCurrency": "KRW",
        "quantity": 0.01,
        "unitPrice": 145000000
      }'
```

### 관리자로 데드레터 조회

```bash
curl "http://localhost:8080/api/v1/admin/outbox/dead-letters?limit=20" \
  -H 'X-Auth-Subject: admin-1' \
  -H 'X-Auth-Roles: ADMIN' \
  -H "X-Gateway-Secret: $GATEWAY_SHARED_SECRET"
```

---

**관련 문서** · [설정](설정) · [데드레터 처리](데드레터-처리) · [문제 해결](문제-해결) · [모니터링](모니터링) · [도메인 모델](도메인-모델)
