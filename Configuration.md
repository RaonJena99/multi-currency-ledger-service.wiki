애플리케이션이 읽는 설정 키와 환경 변수를 한곳에 모았습니다. 기준 파일은 [`application.yaml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/resources/application.yaml)과 [`deploy/docker-compose.yml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/deploy/docker-compose.yml)입니다.

## 설정하는 방법

- `application.yaml`의 `${ENV_NAME:기본값}` 자리표시자는 환경 변수로 바꿀 수 있습니다. 아래 표의 **환경 변수** 열이 이 경우입니다.
- 자리표시자가 없는 키도 Spring Boot 규칙에 따라 환경 변수로 덮어쓸 수 있습니다. 점(`.`)은 `_`로 바꾸고 대시(`-`)는 빼고 대문자로 씁니다.
  예) `ledger.trade.max-price-deviation-ratio` → `LEDGER_TRADE_MAXPRICEDEVIATIONRATIO=0.01`
- 운영용 스택(`deploy/docker-compose.yml`)은 `app` 서비스의 `environment`에 적힌 변수만 컨테이너에 넘깁니다. 다른 설정을 바꾸려면 그 목록에 변수를 추가하십시오.
- 표에서 "코드 기본값"은 `application.yaml`에는 없고 코드(`@Value`)에만 있는 기본값입니다.

## 프로파일

| 프로파일 | 시세 공급자 | 추가 설정 |
| :--- | :--- | :--- |
| (지정 안 함) | 실제 공급자 (fxratesapi.com, CoinGecko) | 없음 |
| `local` | 더미 시세 (`DummyExchangeRateAdapter`) | Hibernate SQL(`debug`)과 바인딩 값(`trace`) 로그 |
| `dev` | 더미 시세 | 없음 (`application.yaml`에 `dev` 섹션이 없음) |
| `test` | 더미 시세 | 테스트 전용 [`application-test.yaml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/test/resources/application-test.yaml) |

- 실제 공급자 빈(`FxRatesApiAdapter`, `CoinGeckoAdapter`, `MarketDataRouter`)은 `!local & !test & !dev`일 때만 등록됩니다.
- 더미 시세는 `BTC`와 다른 통화 사이를 1 BTC = 100,000,000으로, 그 밖의 모든 쌍을 1:1로 돌려줍니다.
- **운영에서는 `local`·`dev`·`test` 프로파일을 켜지 마십시오.** 더미 시세로 실제 거래가 체결됩니다.

## 환경 변수 전체 목록

### 애플리케이션

| 환경 변수 | 설정 키 | 기본값 | 필수 | 설명 |
| :--- | :--- | :--- | :--- | :--- |
| `DB_HOST` | `spring.datasource.url`의 호스트 | `localhost` | | PostgreSQL 호스트 |
| `DB_PORT` | `spring.datasource.url`의 포트 | `5433` | | 로컬 `docker-compose.yml`이 5433으로 노출합니다 |
| `DB_USER` | `spring.datasource.username` | `ledger_admin` | | |
| `DB_PASSWORD` | `spring.datasource.password` | `ledger_password` | 운영 필수 | 운영용 스택은 값이 없으면 기동을 거부합니다 |
| `REDIS_HOST` | `spring.data.redis.host` | `localhost` | | |
| `REDIS_PORT` | `spring.data.redis.port` | `6379` | | |
| `KAFKA_BROKERS` | `spring.kafka.bootstrap-servers` | `localhost:9092` | | 컨테이너 안에서는 서비스 이름(`kafka:9092`)을 써야 합니다 |
| `GATEWAY_SHARED_SECRET` | `ledger.security.gateway-secret` | 없음 | 운영 필수 | [보안](#보안) 참고 |
| `EXCHANGE_RATE_API_URL` | `ledger.external.exchange-rate.base-url` | `https://api.fxratesapi.com` | | |
| `EXCHANGE_RATE_API_KEY` | `ledger.external.exchange-rate.api-key` | 없음 | | 없으면 무료 플랜으로 동작합니다 |
| `CRYPTO_PRICE_API_URL` | `ledger.external.crypto.base-url` | `https://api.coingecko.com` | | |
| `CRYPTO_PRICE_API_KEY` | `ledger.external.crypto.api-key` | 없음 | | |
| `PG_API_URL` | `ledger.external.pg.base-url` | 없음 | | PG 정산 연동은 동작하지 않습니다. [대사 배치](#대사-배치) 참고 |

DB 이름(`ledger_db`)은 JDBC URL에 고정되어 있어 환경 변수로 바꿀 수 없습니다.

### 운영용 스택 (`deploy/.env`)

[`deploy/.env.example`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/deploy/.env.example)을 복사해 채웁니다. 배포 절차는 [배포](Deployment)를 보십시오.

| 변수 | 기본값 | 필수 | 설명 |
| :--- | :--- | :--- | :--- |
| `APP_VERSION` | `latest` | | 배포할 GHCR 이미지 태그. 운영에서는 버전을 고정하는 편이 안전합니다 |
| `APP_PORT` | `8080` | | 호스트에 노출할 포트 |
| `DB_PASSWORD` | 없음 | ✅ | PostgreSQL 초기화와 애플리케이션 접속에 함께 쓰입니다 |
| `GATEWAY_SHARED_SECRET` | 없음 | ✅ | 비어 있으면 `docker compose`가 실행을 거부합니다 |
| `EXCHANGE_RATE_API_KEY` | 없음 | | |
| `CRYPTO_PRICE_API_KEY` | 없음 | | |
| `APP_IMAGE` | `ghcr.io/raonjena99/multi-currency-ledger-service:${APP_VERSION}` | | 이미지 전체 이름. `.env.example`에는 없고 스모크 테스트가 로컬 이미지를 지정할 때 씁니다 |

운영용 스택은 `DB_HOST=postgres`, `DB_PORT=5432`, `DB_USER=ledger_admin`, `REDIS_HOST=redis`, `KAFKA_BROKERS=kafka:9092`를 직접 지정합니다.

### 컨테이너 이미지

[`Dockerfile`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/Dockerfile)이 정하는 값입니다.

| 변수 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `JAVA_OPTS` | `-XX:+UseZGC -XX:+ZGenerational -XX:MaxRAMPercentage=75.0 -XX:+ExitOnOutOfMemoryError` | JVM 옵션. 바꾸면 기본값 전체를 대체합니다 |
| `TZ` | `UTC` | 월차 귀속과 대사 시간창을 UTC로 계산하므로 바꾸지 마십시오 |

애플리케이션도 기동할 때 JVM 기본 시간대를 UTC로 설정합니다.

## 인프라 연결

| 설정 키 | 값 | 설명 |
| :--- | :--- | :--- |
| `spring.datasource.url` | `...?socketTimeout=120&tcpKeepAlive=true` | 소켓 타임아웃 120초. DB가 응답 없이 사라져도 쿼리가 영원히 멈추지 않게 합니다 |
| `spring.datasource.hikari.maximum-pool-size` | `20` | |
| `spring.data.redis.timeout` / `connect-timeout` | `2s` / `2s` | Lettuce 기본값(60초)이면 Redis가 멈출 때 요청 스레드가 고갈됩니다 |
| `spring.data.redis.repositories.enabled` | `false` | |
| `spring.kafka.producer.acks` | `all` | |
| `spring.kafka.producer.properties.enable.idempotence` | `true` | |
| `spring.kafka.producer.properties.max.block.ms` | `5000` | |
| `spring.kafka.consumer.auto-offset-reset` | `earliest` | 컨슈머 그룹이 붙기 전에 발행된 원장 커맨드를 버리지 않습니다 |
| `spring.kafka.consumer.isolation-level` | `read_committed` | |
| `spring.kafka.consumer.enable-auto-commit` | `false` | |
| `spring.kafka.consumer.properties.metadata.max.age.ms` | `10000` | 새로 생긴 토픽을 빨리 인지합니다 |
| `spring.kafka.listener.ack-mode` | `record` | |
| `spring.kafka.listener.missing-topics-fatal` | `false` | 토픽은 브로커 자동 생성에 맡깁니다 |
| `spring.jpa.hibernate.ddl-auto` | `validate` | 스키마는 Flyway만 바꿉니다 |
| `spring.jpa.properties.hibernate.jdbc.batch_size` | `100` | `order_inserts`·`order_updates`도 켜져 있습니다 |
| `spring.jpa.open-in-view` | `false` | |
| `spring.flyway.locations` | `classpath:db/migration` | `baseline-on-migrate: true` |
| `spring.task.scheduling.pool.size` | `4` | 기본값 1이면 야간 정리 작업 동안 아웃박스 릴레이가 멈춥니다 |

## 시세 공급자

| 설정 키 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `ledger.external.exchange-rate.connect-timeout` | `2s` | |
| `ledger.external.exchange-rate.read-timeout` | `3s` | 서킷 브레이커의 느린 호출 기준(2초)보다 길게 둡니다 |
| `ledger.external.exchange-rate.precision-floor` | `0.0001` | 이 값보다 작은 환율은 역방향으로 조회해 역수를 계산합니다 |
| `ledger.external.crypto.connect-timeout` | `2s` | |
| `ledger.external.crypto.read-timeout` | `3s` | |
| `ledger.external.crypto.symbol-ids` | 12종 (아래) | 심볼 → CoinGecko coin id. **지원 암호화폐 목록이자 라우팅 기준**입니다 |

URL과 API 키는 [환경 변수](#애플리케이션)로 지정합니다.

기본 등록 심볼: `BTC`, `ETH`, `SOL`, `XRP`, `ADA`, `DOGE`, `DOT`, `AVAX`, `LINK`, `MATIC`(→ `polygon-ecosystem-token`), `USDT`, `USDC`

- 목록에 없는 코드는 ISO 4217 통화가 아니면 `422 UNSUPPORTED_ASSET`으로 거부됩니다.
- 심볼은 대문자로 적습니다. 요청의 자산 코드를 대문자로 바꿔 찾습니다.
- 암호화폐를 추가하려면 `application.yaml`의 `symbol-ids`에 항목을 넣고 이미지를 다시 빌드합니다.

코드에 고정된 값 (바꾸려면 코드를 수정해야 합니다):

| 값 | 위치 |
| :--- | :--- |
| 시세 신선도 한도 5분. 넘은 시세로는 거래하지 않습니다 | `ExchangeRateCache.MAX_AGE` |
| Redis 시세 캐시 TTL 1시간 (장애 시 조회 화면에 지연 데이터로 표시) | `ExchangeRateCache.TTL` |

### 복원력 (Resilience4j)

인스턴스는 `exchangeRateApi`(법정화폐), `cryptoPriceApi`(암호화폐), `pgSettlementApi`(PG 정산) 세 개입니다. 서킷 브레이커가 바깥, 재시도가 안쪽에서 동작합니다.

| 서킷 브레이커 설정 | exchangeRateApi | cryptoPriceApi | pgSettlementApi |
| :--- | :--- | :--- | :--- |
| 윈도 | 시간 기준 10초 | 시간 기준 10초 | 시간 기준 10초 |
| 최소 호출 수 | 5 | 5 | 5 |
| 실패율 임계값 | 50% | 50% | 30% |
| 느린 호출 기준 / 비율 | 2000ms / 50% | 2000ms / 50% | 2000ms / 50% |
| 열림 유지 시간 | 5s | 5s | 30s |
| 반열림 허용 호출 | 2 | 2 | 5 |
| 장애로 세지 않는 예외 | 지원하지 않는 자산, 만료된 시세 | 지원하지 않는 자산, 만료된 시세 | 모든 4xx |

| 재시도 설정 | exchangeRateApi | cryptoPriceApi | pgSettlementApi |
| :--- | :--- | :--- | :--- |
| 최대 시도 | 3 | 3 | 3 |
| 첫 대기 | 100ms | 100ms | 500ms |
| 백오프 | 지수(×2), 무작위 ±20% | 지수(×2), 무작위 ±20% | 지수(×2), 무작위 ±10% |
| 재시도하지 않는 예외 | 400, 401, 429, 지원하지 않는 자산, 만료된 시세 | 400, 401, 429, 지원하지 않는 자산, 만료된 시세 | 모든 4xx |

"지원하지 않는 자산"은 `UnsupportedAssetCodeException`, "만료된 시세"는 `ArbitrageRiskException`(5분 넘은 시세)입니다. 둘 다 다시 호출해도 결과가 같아 장애로 세지 않습니다.

세 서킷 브레이커 모두 헬스 인디케이터로 등록됩니다(`registerHealthIndicator: true`).

## 거래 검증

| 설정 키 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `ledger.trade.max-price-deviation-ratio` | `0.02` (코드 기본값) | 요청 단가가 시장 시세에서 벗어날 수 있는 최대 비율. 0 이하로 두면 검증을 끕니다 |

코드에 고정된 값:

| 값 | 위치 |
| :--- | :--- |
| 멱등성 키 보관 7일. 매일 03:00(UTC)에 1,000건씩 삭제 | `IdempotencyCleanupWorker` |

## 아웃박스

아웃박스에는 설정 키가 없습니다. 모두 코드에 고정된 값입니다.

| 값 | 위치 |
| :--- | :--- |
| 릴레이 주기 5초(이전 실행이 끝난 뒤부터), 한 번에 최대 100건 | `OutboxRelayWorker` |
| 선점 후 5분 동안 처리되지 않은 이벤트는 다른 워커가 다시 가져감 | `OutboxManager` |
| 최대 재시도 10회. 백오프 30초에서 시작해 2배씩, 최대 600초 | `OutboxEvent` |
| Kafka 컨슈머의 DB 장애 재시도 최대 간격 30초 | `KafkaConfig` |

데드레터 처리 절차는 [데드레터 처리](Dead-Letters)를 보십시오.

## 캐시

| 설정 키 | 값 | 설명 |
| :--- | :--- | :--- |
| `spring.data.redis.timeout` | `2s` | [인프라 연결](#인프라-연결) 참고 |

코드에 고정된 값:

| 값 | 위치 |
| :--- | :--- |
| 포트폴리오 캐시 TTL 1시간 (키 `portfolio:account:<계좌 ID>`) | `RedisPortfolioCacheAdapter` |
| 캐시 재계산 락: 대기 최대 3초, 락 TTL 10초 | `PortfolioQueryService` |
| 시세 캐시 TTL 1시간 (키 접두어 `ledger:exchange-rate:`) | `ExchangeRateCache` |

Redis는 보조 의존성입니다. 모든 호출에 폴백이 있어 헬스 검사에서 뺐습니다(`management.health.redis.enabled: false`).

## 대사 배치

| 설정 키 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `ledger.reconciliation.cron` | `0 0 4 1 * *` (코드 기본값) | 실행 시각. 시간대는 UTC로 고정입니다. 기본값은 매월 1일 04:00에 전월을 대사합니다 |
| `ledger.reconciliation.amount-tolerance-ratio` | `0.035` | 금액 허용 오차(정산 금액 대비 비율). PG 수수료(1.5~3%대)를 흡수하도록 3.5%로 둡니다 |
| `ledger.reconciliation.amount-tolerance-min-units` | `100` | 금액 허용 오차의 최솟값(통화 최소 단위의 배수). 비율 오차와 둘 중 큰 값을 씁니다 |
| `ledger.external.pg.connect-timeout` | `2s` | |
| `ledger.external.pg.read-timeout` | `5s` | |
| `spring.batch.job.enabled` | `false` | 기동할 때 배치를 자동 실행하지 않습니다. 스케줄러만 실행합니다 |
| `spring.batch.jdbc.initialize-schema` | `always` | Spring Batch 메타 테이블을 자동으로 만듭니다 |

- `PG_API_URL`이 비어 있으면 기동할 때 경고만 남깁니다. 정산 적재를 호출하는 스케줄러나 API도 아직 없어, 대사 배치는 실행돼도 처리할 데이터가 없습니다.
- 여러 노드 중 한 대에서만 실행됩니다(ShedLock `monthly_reconciliation_job`, 최대 6시간 잠금).

코드에 고정된 값:

| 값 | 위치 |
| :--- | :--- |
| 청크 크기 1,000건 | `ReconciliationJobConfig` |
| 건너뛴 건수 한도 50,000건. 매칭 실패와 PG 통신 장애(`RestClientException`, `CallNotPermittedException`)를 합산하며, 넘으면 배치가 실패합니다 | `ReconciliationJobConfig` |
| 하루 최대 후보 50,000건 | `InternalTransactionQueryDao` |

## 보안

| 설정 키 | 환경 변수 | 기본값 | 설명 |
| :--- | :--- | :--- | :--- |
| `ledger.security.gateway-secret` | `GATEWAY_SHARED_SECRET` | 없음 | 설정하면 `X-Gateway-Secret` 헤더가 이 값과 같은 요청만 `X-Auth-*` 헤더를 신뢰합니다 |

> [!WARNING]
> 비워 두면 `X-Auth-*` 헤더를 무조건 신뢰합니다. 게이트웨이가 클라이언트의 `X-Auth-*` 헤더를 반드시 제거하는 환경에서만 비워 두십시오. 기동할 때 경고 로그가 남습니다.

인증 헤더 형식은 [API 레퍼런스](API-Reference)를 보십시오.

## 관측성

| 설정 키 | 값 | 설명 |
| :--- | :--- | :--- |
| `management.endpoints.web.exposure.include` | `health, info, prometheus` | |
| `management.endpoint.health.show-details` | `when-authorized` | 상세 정보는 `ROLE_ADMIN`에게만 보여 줍니다 |
| `management.health.redis.enabled` | `false` | Redis 장애만으로 헬스가 DOWN이 되지 않게 합니다 |
| `management.observations.annotations.enabled` | `true` | 끄면 `@Timed`가 동작하지 않아 `external.api.*` 지표가 사라집니다 |
| `management.metrics.tags.application` | `${spring.application.name}` | 모든 지표에 붙는 태그 |
| `logging.level.root` | `info` | |

로그는 [`logback-spring.xml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/main/resources/logback-spring.xml)이 콘솔에 JSON(Logstash 인코더)으로 출력하고, MDC의 `correlation_id`를 포함합니다. 출력 형식은 설정 키로 바꿀 수 없습니다.

지표 이름과 해석은 [모니터링](Monitoring)을 보십시오.

## 스크립트

| 변수 | 기본값 | 설명 |
| :--- | :--- | :--- |
| `SMOKE_PORT` | `18080` | `deploy/smoke-test.sh`가 앱을 띄울 호스트 포트 |
