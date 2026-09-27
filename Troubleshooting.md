자주 만나는 증상을 원인, 확인 방법, 조치 순서로 정리했습니다. 에러 코드 전체 표는 [API 레퍼런스](API-Reference)에 있습니다.

로그 확인과 DB 접속은 `deploy/`에서 다음 명령을 씁니다.

```bash
docker compose logs -f --tail 200 app
docker compose exec postgres psql -U ledger_admin -d ledger_db
```

## 거래 API

### 503 `EXCHANGE_RATE_UNAVAILABLE`

- **원인:** 시세 공급자 호출이 실패했고, Redis에 남은 시세가 5분을 넘었습니다. 낡은 시세로 체결하지 않도록 거래를 막은 것입니다.
- **확인:** 로그에 `[Fallback 작동]`과 `Trade blocked due to unreliable exchange rate`가 함께 찍힙니다. 공급자 쪽 장애나 요청 한도 초과(429)인지 봅니다. fxratesapi 무료 플랜은 분당 61건입니다.
- **조치:** 공급자가 복구되면 저절로 풀립니다. 서킷 브레이커는 열린 뒤 5초가 지나면 시험 호출을 보냅니다. 한도 초과가 반복되면 API 키를 설정하십시오(`EXCHANGE_RATE_API_KEY`, `CRYPTO_PRICE_API_KEY`). 클라이언트는 잠시 후 **같은 `idempotencyKey`로** 재시도하면 됩니다.

### 503 `MARKET_DATA_UNAVAILABLE`

- **원인:** 공급자 호출이 실패했는데 캐시에 시세가 아예 없습니다. 운영 스택의 Redis는 볼륨이 없어서, Redis가 재시작된 직후에 공급자까지 장애이면 이렇게 됩니다.
- **확인:** 로그 `Market data unavailable`, `시세 캐시 읽기 실패`(Redis 장애일 때).
- **조치:** 공급자와 Redis 상태를 확인합니다. 둘 중 하나만 살아나도 해소됩니다.

### 422 `UNSUPPORTED_ASSET`

- **원인:** 자산 코드가 ISO 4217 통화도 아니고 `ledger.external.crypto.symbol-ids`에도 없습니다. 결제 통화가 ISO 4217 코드가 아닐 때, 공급자가 해당 통화를 지원하지 않을 때(400·404)도 같습니다.
- **확인:** 응답 `message`에 이유가 들어 있습니다.
- **조치:** 재시도해도 결과가 같은 영구 오류입니다. 암호화폐라면 심볼과 CoinGecko ID를 설정에 추가합니다([설정](Configuration)).

### 400 `INVALID_INPUT`: 단가가 시장 시세에서 벗어남

- **원인:** 요청 단가가 시장 시세와 허용 비율(기본 2%) 넘게 차이 납니다.
- **확인:** 메시지가 `BUY 단가 ... 가 시장 시세 ... 에서 ...% 벗어났습니다. 허용 범위는 2% 입니다.` 형식입니다.
- **조치:** 현재 시세 근처의 단가로 다시 요청합니다. 허용 비율은 `ledger.trade.max-price-deviation-ratio`로 바꿀 수 있고, 0 이하로 두면 검증을 끕니다.

같은 400이라도 자산 코드와 자산 유형이 맞지 않는 경우(예: `BTC`를 `STOCK`으로 지정)나 자산과 결제 통화가 같은 경우가 있습니다. 메시지를 확인하십시오.

### 409 `CONCURRENCY_CONFLICT`

- **원인:** 같은 원장 행을 동시에 갱신해 낙관적 락이 충돌했고, 서버 재시도(100ms, 200ms 간격으로 총 3번 시도)도 모두 충돌했습니다.
- **조치:** 같은 `idempotencyKey`로 재시도하면 안전합니다. 자주 나오면 한 계좌에 요청이 몰리는지 확인하십시오.

### 409 `DUPLICATE_REQUEST`

- **원인:** 같은 계좌, 같은 거래 방향(BUY/SELL), 같은 `idempotencyKey`의 요청이 **아직 처리 중**입니다. 이미 끝난 요청이면 409가 아니라 200과 원래 `tradeId`를 돌려줍니다.
- **조치:** 잠시 후 같은 키로 다시 요청합니다. 먼저 요청이 성공했다면 원래 `tradeId`를 받습니다.

> [!WARNING]
> 멱등성 키는 매일 03:00(UTC)에 **7일이 지난 것부터 지워집니다.** 7일이 지난 뒤 같은 키로 요청하면 새 거래로 체결됩니다.

### 403 `FORBIDDEN`

- **원인:** 거래·포트폴리오 API에서 `X-Auth-Account-Id`가 없거나 경로의 `accountId`와 다르고, 관리자도 아닙니다. 관리자 API라면 `X-Auth-Roles`에 `ADMIN`이나 `ROLE_ADMIN`이 없습니다.
- **확인:** 소유권 검사에 걸리면 `계좌 소유권 검증 실패. subject=..., requested=...` 로그가 남습니다.
- **조치:** 게이트웨이가 넣는 헤더 값을 확인합니다. 역할은 쉼표로 구분한 토큰 단위로 비교하므로 `ADMIN_READONLY` 같은 값은 관리자로 인정되지 않습니다.

## 인증

### 모든 요청이 401 `UNAUTHORIZED`

- **원인:** 앱이 인증 헤더를 신뢰하지 않았습니다. 다음 중 하나입니다.
  1. `GATEWAY_SHARED_SECRET`이 설정되어 있는데 `X-Gateway-Secret` 헤더가 없거나 값이 다릅니다.
  2. `X-Auth-Subject` 헤더가 없습니다.
  3. `X-Auth-*`나 `X-Gateway-Secret` 헤더가 한 요청에 두 번 이상 들어왔습니다. 게이트웨이가 클라이언트 헤더를 교체하지 않고 덧붙이는 설정일 때 생깁니다.
- **확인:** 값이 틀리면 `게이트웨이 시크릿이 일치하지 않는 요청을 거부합니다`, 중복이면 `인증 헤더가 중복되어 요청을 인증하지 않습니다`가 찍힙니다. 시크릿 헤더가 **아예 없을 때는 로그가 남지 않습니다.** 서버에서 직접 호출해 봅니다.

  ```bash
  curl -s -o /dev/null -w '%{http_code}\n' \
    -H "X-Gateway-Secret: $GATEWAY_SHARED_SECRET" -H "X-Auth-Subject: check" -H "X-Auth-Roles: ADMIN" \
    http://localhost:8080/api/v1/portfolios/00000000-0000-0000-0000-00000000abcd
  # 404 가 나오면 인증은 정상입니다 (없는 계좌)
  ```

- **조치:** 게이트웨이가 모든 요청에 같은 시크릿을 싣는지, 클라이언트의 `X-Auth-*` 헤더를 제거하는지 확인합니다.

## 비동기 처리

### 아웃박스가 쌓이고 분개가 늦게 기록됨

- **원인:** 아웃박스 릴레이가 Kafka로 발행하지 못하고 있습니다. 대개 브로커 장애입니다. 앱 컨테이너를 운영 compose 파일 없이 따로 띄웠다면 `KAFKA_BROKERS`가 기본값(`localhost:9092`)으로 남아 컨테이너 자신을 가리키는 경우도 있습니다.
- **확인:**

  ```sql
  SELECT count(*) AS pending, min(created_at) AS oldest, max(retry_count) AS max_retry,
         (array_agg(error_message ORDER BY created_at DESC))[1] AS last_error
  FROM outbox_events
  WHERE NOT processed AND NOT dead_letter;
  ```

  로그에는 `Failed to process OutboxEvent ID`가 반복됩니다. 헬스 체크에는 Kafka가 없으므로 헬스는 UP으로 나옵니다.
- **조치:** Kafka를 복구하면 자동으로 다시 발행합니다. 실패한 이벤트는 백오프로 최대 10분까지 기다렸다가 재시도하므로 바로 비워지지 않을 수 있습니다. 장애가 약 55분을 넘겨 데드레터가 된 이벤트는 [재발행](Dead-Letters#아웃박스-데드레터)해야 합니다.

### 원장 컨슈머가 멈춘 것처럼 보임

- **증상:** 거래는 성공하는데 `transactions`에 분개가 쌓이지 않고, 원장 데드레터도 생기지 않습니다.
- **원인:** 원장 컨슈머가 DB 일시 장애(커넥션 실패, 낙관적 락 충돌 등)를 만나 DB가 돌아올 때까지 재시도하고 있습니다. 재시도 간격은 최대 30초이고, 그동안 같은 파티션의 뒤 메시지도 기다립니다.
- **확인:** 로그에 `Failed to process consumed Kafka message`가 반복됩니다.
- **조치:** DB를 복구하면 저절로 이어서 처리합니다. 분개 기록은 거래 ID로 멱등이라 재처리해도 중복되지 않습니다.

### 원장 데드레터가 생김

- **증상:** `ledger_dead_letter_count_total`이 늘거나 로그에 `[CRITICAL] 원장 기록 완전 실패 (DLT)`가 찍힙니다.
- **조치:** [데드레터 처리](Dead-Letters#원장-데드레터)를 따르십시오. 잔고와 원장이 어긋난 상태이므로 우선 처리 대상입니다.

### 포트폴리오 응답의 `isStaleData`가 `true`

- **원인:** 시세 공급자 장애로 캐시된 시세를 썼거나, 일부 자산의 시세를 아예 구하지 못했습니다. 조회 화면은 거래와 달리 5분이 지난 캐시도 지연 데이터로 보여 줍니다. 시세를 못 구한 자산은 평가액 없이 수량과 평균 단가만 나옵니다.
- **조치:** 공급자가 복구되면 해소됩니다. 클라이언트는 이 값을 보고 평가액이 최신이 아님을 표시해야 합니다.

### 거래가 과거 월이 아닌 최신 월 원장에 기록됨

- **증상:** `ledger_period_backdated_write_redirected_total`이 늘거나 `이미 존재하는 최신 원장 월(...)보다 과거입니다` 로그가 찍힙니다.
- **원인:** 거래 시각의 월이 그 계좌에 이미 있는 최신 원장 월보다 과거입니다. 노드 간 시계가 어긋나 한 노드가 다음 달 원장을 먼저 만든 경우입니다. 거래는 거부하지 않고 최신 월로 귀속하며, 실제 거래 시각은 `transactions.transacted_at`에 남습니다.
- **조치:** 서버들의 시간 동기화(NTP)를 점검합니다.

## 기동과 인프라

### 앱이 unhealthy이거나 재시작을 반복함

- **확인:** `docker compose ps`, `docker compose logs app`. 헬스 체크에서 Redis는 빠져 있으므로 DOWN의 원인은 대개 DB입니다.
- **자주 있는 원인:**
  - **DB 비밀번호 불일치:** 설치 후 `.env`의 `DB_PASSWORD`만 바꿨습니다. PostgreSQL은 볼륨을 처음 만들 때만 비밀번호를 설정합니다. [배포](Deployment#2-env-작성)의 주의 사항을 보십시오.
  - **스키마 불일치:** 마이그레이션이 적용된 DB에서 이전 이미지로 롤백했습니다. JPA 스키마 검증(`ddl-auto: validate`)에서 기동이 실패합니다. [롤백](Deployment#롤백)를 보십시오.
- unhealthy 상태만으로는 Docker가 재시작하지 않습니다. 재시작이 반복된다면 프로세스가 종료되고 있는 것이므로(기동 실패, OOM) 로그 끝부분을 보십시오.

### Kafka 컨테이너가 재시작을 반복함

- **원인:** `apache/kafka-native` 이미지는 root가 아닌 사용자로 `/tmp/kafka-logs`에 로그를 씁니다. 이미지에 없는 경로(`/var/lib/kafka/data` 등)에 볼륨을 붙이면 root 소유로 만들어져 브로커가 쓰지 못합니다.
- **조치:** 운영 compose처럼 볼륨을 `/tmp`에 붙이십시오. compose 파일의 Kafka 볼륨 경로를 바꾸지 마십시오.

### 대사 배치가 아무것도 처리하지 않음

- **원인:** 정상입니다. PG 정산 데이터를 적재하는 코드를 호출하는 곳이 없고 `PG_API_URL` 기본값도 없어서, 대사할 정산 데이터가 없습니다. 기동 로그의 `PG 정산망 base URL(...)이 설정되지 않았습니다` 경고도 같은 이유입니다.
- 참고로 배치는 기본 설정으로 매월 1일 04:00(UTC)에 전월분을 대상으로 돌고(`ledger.reconciliation.cron`), 수동으로 실행하는 API는 없습니다.

## 테스트와 빌드

### 통합 테스트가 전부 실패함

- **원인:** Docker가 실행 중이 아닙니다. 통합 테스트는 [`IntegrationTestSupport`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/test/java/com/github/raonjena99/multi_currency_ledger_service/IntegrationTestSupport.java)가 정적 초기화에서 Testcontainers로 PostgreSQL, Redis, Kafka 컨테이너를 띄웁니다. 여기서 실패하면 이 클래스를 상속한 테스트가 모두 실패합니다.
- **확인:** `docker info`가 동작하는지 봅니다. 첫 실행 때는 `postgres:15-alpine`, `redis:7-alpine`, `apache/kafka-native:3.8.0` 이미지를 받느라 오래 걸릴 수 있습니다.
- **조치:** Docker를 켜고 `./gradlew test`를 다시 실행합니다. 테스트 실행 방법은 [개발 가이드](Development-Guide)에 있습니다.

### 스모크 테스트가 실패함

- **확인:** 스크립트가 실패 시 `compose ps`와 로그 마지막 200줄을 출력합니다. 앱 로그의 기동 예외를 먼저 봅니다.
- **자주 있는 원인:**
  - 이미지 빌드에서 `lombok.config`가 빠져 `NoUniqueBeanDefinitionException`으로 기동하지 못함. 단위·통합 테스트로는 잡히지 않는 차이입니다([`Dockerfile`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/Dockerfile) 주석 참고).
  - 로컬에서 18080 포트가 이미 쓰이는 중. `SMOKE_PORT=28080 deploy/smoke-test.sh <image>`처럼 다른 포트를 지정합니다.
