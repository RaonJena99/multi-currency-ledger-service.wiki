운영용 스택([`deploy/`](https://github.com/RaonJena99/multi-currency-ledger-service/tree/main/deploy))으로 서버에 설치하고, 버전을 올리거나 되돌리는 절차입니다.
이미지를 빌드하고 GHCR에 발행하는 과정은 [개발 가이드](Development-Guide)를 참고하십시오.

## 운영 스택 구성

[`deploy/docker-compose.yml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/deploy/docker-compose.yml) 하나로 네 개의 서비스를 띄웁니다. Compose 프로젝트 이름은 `ledger`입니다.

| 서비스 | 이미지 | 호스트 포트 | 볼륨 | 헬스체크 |
| :--- | :--- | :--- | :--- | :--- |
| `app` | `ghcr.io/raonjena99/multi-currency-ledger-service:${APP_VERSION:-latest}` | `${APP_PORT:-8080}` → 8080 | 없음 | 이미지의 `HEALTHCHECK` (30초 간격, 시작 유예 60초, 3회) |
| `postgres` | `postgres:15-alpine` | 노출 안 함 | `postgres_data` | `pg_isready` (5초 간격) |
| `redis` | `redis:7-alpine` | 노출 안 함 | 없음 | `redis-cli ping` (5초 간격) |
| `kafka` | `apache/kafka-native:3.8.0` (KRaft 단일 노드) | 노출 안 함 | `kafka_data` → `/tmp` | 없음 |

- 모든 서비스의 재시작 정책은 `unless-stopped`입니다.
- `app`은 `postgres`와 `redis`가 healthy가 되고 `kafka`가 시작된 뒤에 뜹니다.
- `app`의 `stop_grace_period`는 40초입니다. 진행 중인 요청, 아웃박스 발행, Kafka 소비를 마칠 시간을 줍니다.
- 앱 컨테이너 안의 접속 정보(`DB_HOST=postgres`, `REDIS_HOST=redis`, `KAFKA_BROKERS=kafka:9092` 등)는 compose 파일이 직접 넣습니다. `.env`에서 바꿀 필요가 없습니다.
- Kafka 토픽(`LedgerRecordingCommand`, `LedgerRecordingCommand.DLT`)은 애플리케이션이 선언하지 않습니다. 브로커 자동 생성(`KAFKA_AUTO_CREATE_TOPICS_ENABLE=true`)에 맡깁니다. 복제 계수는 1입니다.
- Redis에는 볼륨이 없습니다. 재시작하면 시세 캐시와 포트폴리오 캐시가 비워집니다. 이 상태에서 시세 공급자까지 장애이면 거래가 503으로 거부됩니다([문제 해결](Troubleshooting) 참고).
- 컨테이너 시간대는 UTC입니다(`Dockerfile`의 `TZ=UTC`, postgres의 `TZ: UTC`). 월차 원장 귀속과 대사 시간창이 UTC 기준이기 때문입니다.
- JVM 옵션은 이미지의 `JAVA_OPTS` 기본값(`-XX:+UseZGC -XX:+ZGenerational -XX:MaxRAMPercentage=75.0 -XX:+ExitOnOutOfMemoryError`)을 씁니다. OOM이 나면 프로세스가 종료되고 재시작 정책이 다시 띄웁니다.

Prometheus와 Grafana는 운영 스택에 없습니다. 모니터링 구성은 [모니터링](Monitoring)을 보십시오.

## 처음 설치

Docker Engine과 Docker Compose v2 플러그인(`docker compose`)이 필요합니다.

### 1. 배포 파일 받기

`deploy/` 디렉터리만 있으면 됩니다.

```bash
git clone --depth 1 https://github.com/RaonJena99/multi-currency-ledger-service.git
cd multi-currency-ledger-service/deploy
```

### 2. `.env` 작성

```bash
cp .env.example .env
```

| 변수 | 필수 | 설명 |
| :--- | :--- | :--- |
| `APP_VERSION` | | 배포할 이미지 태그. 비우면 `latest`입니다. 운영에서는 `1.0.6`처럼 고정하십시오 |
| `APP_PORT` | | 호스트에 노출할 포트. 기본 `8080` |
| `DB_PASSWORD` | ✅ | PostgreSQL 초기화와 앱 접속에 함께 쓰입니다 |
| `GATEWAY_SHARED_SECRET` | ✅ | 게이트웨이가 `X-Gateway-Secret` 헤더에 실어 보낼 값 |
| `EXCHANGE_RATE_API_KEY`, `CRYPTO_PRICE_API_KEY` | | 시세 API 키. 없으면 무료 플랜 한도로 동작합니다 |

- 필수값이 비어 있으면 `docker compose`가 `.env 에 DB_PASSWORD 를 설정하세요` 같은 메시지를 내고 멈춥니다.
- 시크릿은 충분히 긴 임의 값으로 만드십시오. 예: `openssl rand -hex 32`
- 전체 설정과 환경 변수는 [설정](Configuration)에 있습니다.

> [!WARNING]
> PostgreSQL 이미지는 볼륨이 **처음 만들어질 때만** `DB_PASSWORD`로 비밀번호를 설정합니다.
> 설치 후 `.env`의 값만 바꾸면 앱이 DB에 접속하지 못합니다. 바꾸려면 DB 안에서 `ALTER USER ledger_admin PASSWORD '...'`로 함께 바꾸십시오.

### 3. 이미지 받기와 기동

GHCR 패키지가 비공개라면 먼저 `docker login ghcr.io`로 로그인합니다(`read:packages` 권한 토큰).

```bash
docker compose pull
docker compose up -d
```

첫 기동 때 Flyway가 모든 마이그레이션을 적용합니다. 시스템 계정 두 개(`00000000-0000-0000-0000-000000000000`, `…0001`)도 이때 들어갑니다. Spring Batch 메타데이터 테이블은 `spring.batch.jdbc.initialize-schema: always`로 만들어집니다.

### 4. 기동 확인

```bash
docker compose ps                                  # app 이 healthy 가 될 때까지 기다립니다 (시작 유예 60초)
curl -fsS http://localhost:8080/actuator/health    # {"status":"UP"}
docker compose logs -f --tail 200 app              # 마이그레이션·기동 로그 (JSON)
```

`GATEWAY_SHARED_SECRET`을 설정하지 않았다면 기동 로그에 `ledger.security.gateway-secret 이 설정되지 않았습니다` 경고가 찍힙니다. 운영 compose는 이 값을 필수로 강제하므로 정상이라면 보이지 않습니다.

### 설치 후 알아둘 점

- **계좌를 만들거나 입금하는 API가 없습니다.** 계좌(`accounts`)와 초기 잔고는 DB에 직접 넣어야 합니다. 테이블 구조는 [도메인 모델](Domain-Model)을 보십시오.
- **PG 정산 연동은 구성되어 있지 않습니다.** `PG_API_URL` 기본값이 없고 정산 적재를 호출하는 곳도 없습니다. 월간 대사 배치는 실행돼도 처리할 데이터가 없습니다.
- 게이트웨이는 모든 요청에 `X-Gateway-Secret`을 붙이고, 클라이언트가 보낸 `X-Auth-*` 헤더를 제거해야 합니다. 헤더 규칙은 [API 레퍼런스](API-Reference)에 있습니다.

## 배포 전 이미지 검증 (선택)

CI가 쓰는 [`deploy/smoke-test.sh`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/deploy/smoke-test.sh)를 서버에서 새 버전 이미지로 먼저 돌려 볼 수 있습니다.

```bash
deploy/smoke-test.sh ghcr.io/raonjena99/multi-currency-ledger-service:1.0.7
```

- 별도 프로젝트(`ledger-smoke-<PID>`)와 별도 포트(`SMOKE_PORT`, 기본 `18080`)로 띄우므로 운영 스택과 겹치지 않습니다.
- 끝나면 성공·실패와 관계없이 `down -v`로 컨테이너와 볼륨을 지웁니다.
- 앱 이미지가 로컬에 없으면 받아 옵니다.

스크립트가 확인하는 항목은 다음과 같습니다.

| 단계 | 확인 내용 | 실패 기준 |
| :--- | :--- | :--- |
| 1 | 스택 기동 | `app`·`postgres`·`redis`가 240초 안에 healthy가 되지 않음 |
| 2 | `/actuator/health` | 응답에 `"status":"UP"`이 없음 |
| 3 | 관리자 헤더와 시크릿으로 없는 계좌의 포트폴리오 조회 | 404가 아님. 인증 필터 → 보안 설정 → 컨트롤러 → JPA 조회 → 예외 매핑을 한 번에 지나는 경로입니다 |
| 4 | 시크릿 없이 같은 요청 | 401·403이 아님 |

실패하면 `compose ps`와 서비스 로그 마지막 200줄을 출력합니다.

## 버전 업그레이드

### 1. 변경 내용 확인

[CHANGELOG](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/CHANGELOG.md) 또는 GitHub Releases를 봅니다. 릴리스 태그는 `v1.0.6` 형식입니다.
이번 릴리스에 DB 마이그레이션이 들어 있는지 확인하십시오. 롤백 방법이 달라집니다.

```bash
git diff --stat v1.0.6 v1.0.7 -- src/main/resources/db/migration
```

### 2. DB 백업 (마이그레이션이 있으면 필수)

```bash
docker compose exec -T postgres pg_dump -U ledger_admin -d ledger_db -Fc > ledger_$(date +%Y%m%d%H%M).dump
```

### 3. 앱만 교체

`.env`의 `APP_VERSION`을 새 버전으로 바꾸고 `app`만 받아서 다시 띄웁니다.

```bash
docker compose pull app
docker compose up -d app
```

`docker compose pull`로 전체를 받으면 `postgres:15-alpine`, `redis:7-alpine` 같은 인프라 이미지의 새 패치 버전도 함께 받고, `up -d` 때 그 컨테이너까지 다시 만듭니다. 앱만 올릴 때는 서비스 이름을 지정하십시오.

- 앱은 한 대라서 컨테이너를 교체하는 동안 요청이 실패합니다. 무중단 배포가 아닙니다.
- 아직 발행하지 못한 아웃박스 이벤트는 DB에 남아 있다가 재기동 후 발행됩니다.
- 커밋하지 못한 Kafka 메시지는 재기동 후 다시 소비됩니다. 분개 기록은 거래 ID로 멱등이라 중복 기록되지 않습니다.

### 4. 확인

[기동 확인](#4-기동-확인)과 같습니다. 로그에서 Flyway 마이그레이션이 적용됐는지도 보십시오.

## 롤백

### 마이그레이션이 없는 릴리스

`.env`의 `APP_VERSION`을 이전 버전으로 되돌리고 다시 띄웁니다.

```bash
docker compose up -d app
```

### 마이그레이션이 있는 릴리스

이전 이미지로 바꿔도 **DB 스키마는 되돌아가지 않습니다.** 이 저장소에는 되돌리기(undo) 마이그레이션이 없습니다.
앱은 기동 때 JPA 스키마를 검증(`spring.jpa.hibernate.ddl-auto: validate`)하므로, 이전 버전의 엔티티가 바뀐 스키마와 맞지 않으면 기동에 실패합니다. 검증을 통과해도 쓰기가 실패할 수 있습니다.

가장 안전한 방법은 업그레이드 전에 받은 백업으로 복원하는 것입니다. **복원하면 업그레이드 이후 발생한 거래가 모두 사라집니다.** 복원 전에 그 사이 거래가 있었는지 확인하십시오.

```bash
docker compose stop app
docker compose exec -T postgres pg_restore -U ledger_admin -d ledger_db --clean --if-exists < ledger_202609270300.dump
# .env 의 APP_VERSION 을 이전 버전으로 되돌린 뒤
docker compose up -d app
```

> [!NOTE]
> 새 버전이 Kafka에 발행한 원장 커맨드를 이전 버전이 읽지 못하면, 역직렬화 실패는 재시도 없이 DLT로 갑니다.
> 롤백 후에는 원장 데드레터가 생기지 않았는지 확인하십시오([데드레터 처리](Dead-Letters)).

## 자주 쓰는 명령

`deploy/` 디렉터리에서 실행합니다.

| 목적 | 명령 |
| :--- | :--- |
| 상태 확인 | `docker compose ps` |
| 앱 로그 | `docker compose logs -f --tail 200 app` |
| 앱 재시작 | `docker compose restart app` |
| DB 접속 | `docker compose exec postgres psql -U ledger_admin -d ledger_db` |
| 전체 중지 (데이터 유지) | `docker compose down` |

> [!CAUTION]
> `docker compose down -v`는 `postgres_data`와 `kafka_data` 볼륨까지 지웁니다. 원장 데이터가 모두 사라집니다.
