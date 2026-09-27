지표, 헬스 체크, 로그로 서비스 상태를 보는 방법입니다. 알람 규칙은 코드에 정의되어 있지 않으며, 끝에 제안을 정리했습니다.

## 노출 경로

Actuator는 `health`, `info`, `prometheus` 세 엔드포인트만 웹에 노출합니다.

| 경로 | 권한 | 내용 |
| :--- | :--- | :--- |
| `/actuator/prometheus` | 공개 | Prometheus 형식 지표 |
| `/actuator/health` | 공개 | 전체 상태. 구성 요소별 상세는 `ROLE_ADMIN`에게만 |
| `/actuator/info` | 공개 | 애플리케이션 정보 |
| 그 밖의 `/actuator/**` | `ROLE_ADMIN` | 웹에 노출되지 않음 |

> [!WARNING]
> 운영 스택은 앱 포트를 호스트에 노출하므로 `/actuator/prometheus`도 그 포트로 누구나 볼 수 있습니다.
> 여기에는 통화별 플랫폼 잔고 합계(`platform_total_fiat_balance`)가 들어 있습니다. 게이트웨이나 방화벽에서 외부 접근을 막는 것을 권장합니다.

모든 지표에는 공통 태그 `application="multi-currency-ledger-service"`가 붙습니다.
Micrometer가 이름의 `.`을 `_`로 바꾸고, 카운터에는 `_total`, 타이머에는 `_seconds_count`·`_seconds_sum`·`_seconds_max`를 붙입니다.

## 애플리케이션 지표

코드에서 직접 등록하는 지표입니다.

| Prometheus 이름 | 종류 | 태그 | 의미 | 등록 위치 |
| :--- | :--- | :--- | :--- | :--- |
| `ledger_dead_letter_count_total` | Counter | | 원장 기록에 끝내 실패해 `ledger_dead_letters`로 격리된 메시지 수. **0이 아니면 잔고와 원장이 불일치 상태**입니다 | [`LedgerDltConsumer`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/transaction/infrastructure/acl/LedgerDltConsumer.java) |
| `ledger_rounding_residual_plugged` | DistributionSummary | `quantile` (0.5, 0.95, 1.0) | 반올림 잔차를 시스템 계정(`SYSTEM_FX_GAIN`/`LOSS`)으로 흘려보낸 크기(기준 통화). 정상이면 통화 최소 단위 수준에 머뭅니다. 추세가 커지면 계산 오류를 의심합니다. `_count`, `_sum`, `_max`도 함께 나옵니다 | [`LedgerService`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/transaction/application/LedgerService.java) |
| `ledger_period_backdated_write_redirected_total` | Counter | | 거래 월이 이미 있는 최신 원장 월보다 과거여서 최신 월로 귀속시킨 횟수. 0이 아니면 노드 간 시계 편차를 점검합니다 | [`LedgerPeriodResolver`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/application/LedgerPeriodResolver.java) |
| `platform_total_fiat_balance` | Gauge | `currency` | 통화별 법정화폐 잔고 합계. 5분마다 DB에서 갱신한 캐시 값이라 최대 5분 늦습니다. 기동 시 원장에 법정화폐가 없으면 `KRW`, `USD`로 등록합니다 | [`AccountMetricsConfiguration`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/account/application/AccountMetricsConfiguration.java) |
| `external_api_exchange_rate_response_seconds` | Timer | | fxratesapi 환율 단건 조회 시간 | [`FxRatesApiAdapter`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/infrastructure/adapter/FxRatesApiAdapter.java) |
| `external_api_crypto_price_response_seconds` | Timer | | CoinGecko 시세 단건 조회 시간 | [`CoinGeckoAdapter`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/common/infrastructure/adapter/CoinGeckoAdapter.java) |
| `external_api_pg_settlement_response_seconds` | Timer | | PG 정산 조회 시간 | [`PgSettlementAdapter`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/java/com/github/raonjena99/multi_currency_ledger_service/reconciliation/infrastructure/adapter/PgSettlementAdapter.java) |
| `external_api_fallback_count_total` | Counter | `api="pgSettlement"` | PG API 호출이 완전히 실패해 폴백이 동작한 횟수 | `PgSettlementAdapter` |

읽을 때 주의할 점:

- 외부 API 타이머는 `@Timed`로 단건 조회 메서드(`getRate`) 전체를 잽니다. 캐시에서 바로 응답한 호출도 포함되므로 평균이 실제 API 응답 시간보다 낮게 나옵니다. 포트폴리오 조회의 암호화폐 일괄 조회는 측정하지 않습니다.
- 타이머와 폴백 카운터는 처음 호출될 때 생깁니다. 그 전에는 `/actuator/prometheus`에 보이지 않습니다.
- PG 정산 조회는 호출하는 곳이 없어 `external_api_pg_settlement_*`와 `external_api_fallback_count_total`은 현재 값이 생기지 않습니다. 시세 API의 폴백은 이 카운터를 올리지 않습니다. 시세 폴백은 로그(`[Fallback 작동]`)로 확인합니다.
- `ledger_dead_letter_count_total`은 앱이 재시작되면 0부터 다시 셉니다. 미해결 원장 데드레터 수는 DB에서 확인하십시오([데드레터 처리](Dead-Letters#원장-데드레터)).

이 밖에 Spring Boot가 자동으로 등록하는 JVM, HTTP 요청(`http_server_requests_seconds`), 커넥션 풀 등의 지표도 함께 노출됩니다. 정확한 목록은 `/actuator/prometheus` 응답에서 확인하십시오.

## 헬스 체크

```bash
curl -s http://localhost:8080/actuator/health
# {"status":"UP"}
```

- 익명 호출은 전체 상태만 받습니다. 구성 요소별 상세는 관리자 헤더를 붙여야 보입니다(`show-details: when-authorized`).

  ```bash
  curl -s -H "X-Auth-Subject: operator" -H "X-Auth-Roles: ADMIN" -H "X-Gateway-Secret: $GATEWAY_SHARED_SECRET" \
    http://localhost:8080/actuator/health
  ```

- **Redis는 헬스에서 뺐습니다**(`management.health.redis.enabled: false`). Redis 호출에는 모두 폴백이 있으므로, Redis 장애만으로 앱이 DOWN으로 보여 재시작되거나 트래픽에서 빠지지 않게 하려는 것입니다.
- **Kafka 연결은 헬스에 들어 있지 않습니다.** 헬스가 UP이어도 Kafka가 죽어 있을 수 있습니다. 아웃박스 적체로 확인하십시오([문제 해결](Troubleshooting#아웃박스가-쌓이고-분개가-늦게-기록됨)).
- 이미지의 `HEALTHCHECK`가 이 엔드포인트를 30초마다 확인합니다(시작 유예 60초, 3회 실패 시 unhealthy). Docker의 재시작 정책은 컨테이너가 **종료될 때만** 동작하므로, unhealthy 상태만으로는 재시작되지 않습니다.

## 로그

### 형식

[`logback-spring.xml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/resources/logback-spring.xml)이 모든 로그를 표준 출력에 JSON 한 줄로 씁니다(Logstash 인코더). MDC의 `correlation_id`가 필드로 들어갑니다.
기본 로그 레벨은 `INFO`입니다. `local` 프로파일에서만 SQL과 바인딩 값을 추가로 찍습니다.

```bash
docker compose logs -f --tail 200 app
```

### Correlation ID로 요청 추적

요청 하나가 HTTP 진입부터 원장 기록까지 같은 ID로 이어집니다.

```mermaid
flowchart LR
  H["X-Correlation-Id 헤더<br>(없으면 UUID 발급)"] --> M[요청 스레드 MDC]
  M --> O[(outbox_events.correlation_id)]
  O --> K["Kafka 헤더 correlation_id"]
  K --> C[원장 컨슈머 MDC]
  C -. 실패 시 .-> D[(ledger_dead_letters.correlation_id)]
```

- 요청 헤더 `X-Correlation-Id`가 영문·숫자·`._:-`로만 된 100자 이하 값이면 그대로 씁니다. 아니면 새 UUID를 발급합니다.
- **응답 헤더로 돌려주지 않습니다.** 나중에 추적하려면 게이트웨이나 클라이언트가 `X-Correlation-Id`를 만들어 보내야 합니다.

특정 요청의 로그만 뽑으려면 `jq`를 씁니다. JSON이 아닌 줄(기동 초기 JVM 출력 등)은 건너뜁니다.

```bash
docker compose logs --no-log-prefix app | jq -R 'fromjson? | select(.correlation_id == "order-20260927-0001")'
```

### 주의해서 볼 로그

| 레벨 | 메시지 (일부) | 의미 |
| :--- | :--- | :--- |
| ERROR | `[CRITICAL] 원장 기록 완전 실패 (DLT)` | 원장 데드레터 발생. [데드레터 처리](Dead-Letters#원장-데드레터) |
| ERROR | `Failed to process OutboxEvent ID` | 아웃박스 발행 실패. 백오프 후 재시도됩니다 |
| ERROR | `Failed to process consumed Kafka message` | 원장 컨슈머 처리 실패. 반복되면 DB 장애나 데이터 문제 |
| WARN | `[Fallback 작동]` | 시세 공급자 호출 실패로 캐시 시세를 씀 |
| ERROR | `Trade blocked due to unreliable exchange rate` | 5분 넘은 시세라 거래 차단(503) |
| ERROR | `Market data unavailable` | 공급자 장애에 캐시도 없음(503) |
| WARN | `게이트웨이 시크릿이 일치하지 않는 요청을 거부합니다` | `X-Gateway-Secret` 값이 틀림 |
| WARN | `인증 헤더가 중복되어 요청을 인증하지 않습니다` | 게이트웨이가 `X-Auth-*` 헤더를 교체하지 않고 덧붙임 |
| WARN | `ledger.security.gateway-secret 이 설정되지 않았습니다` | 기동 시 1회. 게이트웨이 시크릿 미설정 |
| WARN | `이미 존재하는 최신 원장 월(...)보다 과거입니다` | 과거 월 거래를 최신 월로 귀속. 시계 편차 의심 |
| WARN | `PG 정산망 base URL(ledger.external.pg.base-url)이 설정되지 않았습니다` | 기동 시 1회. PG 연동 미구성(현재 정상) |
| WARN | `[DLQ 격리 완료]` | 대사 매칭 실패 건을 데드레터로 격리 |
| ERROR | `월간 대사 배치 실행에 실패했습니다` | 대사 배치 기동 실패 |

## 로컬 모니터링 스택

저장소 루트의 [`docker-compose.yml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/docker-compose.yml)에 Prometheus와 Grafana가 들어 있습니다. 운영 스택(`deploy/`)에는 없습니다.

| 서비스 | 이미지 | 포트 | 설정 |
| :--- | :--- | :--- | :--- |
| Prometheus | `prom/prometheus:v2.55.1` | 9090 | [`prometheus/prometheus.yml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/prometheus/prometheus.yml): 15초마다 `host.docker.internal:8080/actuator/prometheus` 수집 |
| Grafana | `grafana/grafana:10.0.3` | 3000 | 데이터 소스와 대시보드가 프로비저닝되어 있지 않음 |

- Prometheus는 호스트에서 8080 포트로 실행 중인 앱을 수집합니다. 앱을 다른 포트로 띄웠다면 `prometheus.yml`의 대상도 바꾸십시오.
- `/actuator/prometheus`는 공개 경로라 스크랩 설정에 인증 헤더가 없습니다. 이 경로를 보호하도록 바꾸면 스크랩 설정에 관리자 헤더와 게이트웨이 시크릿을 추가해야 합니다.
- Grafana에서는 데이터 소스를 직접 추가합니다. 같은 compose 네트워크이므로 주소는 `http://prometheus:9090`입니다. compose에 관리자 계정 설정이 없으므로 이미지 기본 계정으로 로그인한 뒤 비밀번호를 바꾸십시오.

운영 환경을 모니터링하려면 Prometheus를 따로 띄워 운영 앱 포트의 `/actuator/prometheus`를 수집하게 하십시오.

## 알람 제안

> [!NOTE]
> 저장소에는 알람 규칙이 없습니다. 아래는 위 지표로 걸 수 있는 **제안**입니다. 임계값은 운영하면서 조정하십시오.

| 우선순위 | 조건 | 의미 · 대응 |
| :--- | :--- | :--- |
| 긴급 | `increase(ledger_dead_letter_count_total[5m]) > 0` | 잔고와 원장 불일치 발생. [원장 데드레터](Dead-Letters#원장-데드레터) 처리 |
| 긴급 | `up{job="multi-currency-ledger-service"} == 0` | 수집 실패. 앱 다운 또는 네트워크 문제 |
| 높음 | `rate(http_server_requests_seconds_count{status="503"}[5m]) > 0` | 시세를 확보하지 못해 거래 차단 중 |
| 보통 | `increase(ledger_period_backdated_write_redirected_total[1h]) > 0` | 노드 간 시계 편차. NTP 점검 |
| 보통 | `max_over_time(ledger_rounding_residual_plugged_max[1d])`의 추세 상승 | 반올림이 아닌 계산 오류 가능성 |
| 보통 | `rate(external_api_exchange_rate_response_seconds_sum[5m]) / rate(external_api_exchange_rate_response_seconds_count[5m])` 상승 | 환율 공급자 응답 지연. 암호화폐는 `crypto_price`로 같은 식 |

지표가 없는 상태는 DB를 주기적으로 조회해 확인해야 합니다.

```sql
-- 미해결 원장 데드레터 (0 이어야 정상)
SELECT count(*) FROM ledger_dead_letters WHERE is_resolved = false;

-- 아웃박스 적체와 데드레터
SELECT count(*) FILTER (WHERE NOT processed AND NOT dead_letter) AS pending,
       count(*) FILTER (WHERE dead_letter)                        AS dead
FROM outbox_events;
```
