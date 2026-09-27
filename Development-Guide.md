로컬 개발 환경, 테스트, 변경을 main에 넣는 절차(브랜치·커밋·PR), CI와 릴리스 파이프라인을 설명합니다. 처음 실행하는 명령은 [README의 빠른 시작](https://github.com/RaonJena99/multi-currency-ledger-service#빠른-시작)에 있습니다.

## 준비물

| 도구 | 버전 | 용도 |
| :--- | :--- | :--- |
| JDK | 21 | Gradle 툴체인이 Java 21을 요구합니다 |
| Gradle | 래퍼 사용 (9.7.1) | 따로 설치하지 않습니다. `./gradlew`를 씁니다 |
| Docker | Compose 포함 | 로컬 인프라와 테스트(Testcontainers)에 필요합니다 |

IDE에서는 Lombok 애노테이션 처리를 켜야 합니다. 저장소 루트의 [`lombok.config`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/lombok.config)는 `@RequiredArgsConstructor`가 필드의 `@Qualifier`·`@Value`를 생성자로 옮기게 합니다. 이 파일이 빠지면 같은 타입 빈이 여럿인 곳에서 주입이 어긋납니다.

## 로컬에서 실행하기

### 인프라

루트의 [`docker-compose.yml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/docker-compose.yml)은 인프라만 띄웁니다. 애플리케이션은 호스트에서 실행합니다.

| 서비스 | 이미지 | 호스트 포트 | 비고 |
| :--- | :--- | :--- | :--- |
| PostgreSQL | `postgres:15-alpine` | 5433 | DB `ledger_db`, 사용자 `ledger_admin`, 비밀번호 기본값 `ledger_password` |
| Redis | `redis:7-alpine` | 6379 | |
| Kafka | `apache/kafka-native:3.8.0` | 9092 | KRaft 모드. 테스트와 같은 이미지입니다 |
| Prometheus | `prom/prometheus:v2.55.1` | 9090 | `host.docker.internal:8080/actuator/prometheus`를 15초마다 수집합니다 |
| Grafana | `grafana/grafana:10.0.3` | 3000 | 데이터 소스와 대시보드는 저장소에 없습니다. 데이터 소스로 `http://prometheus:9090`을 직접 추가합니다 |

애플리케이션의 접속 기본값(`localhost:5433`, `ledger_password` 등)이 이 파일과 맞춰져 있어 환경 변수 없이 붙습니다.

```bash
docker exec -it ledger-postgres psql -U ledger_admin -d ledger_db   # DB 접속
```

### 애플리케이션

`local` 프로파일로 실행합니다. 외부 시세 API 대신 더미 시세를 쓰고 SQL 로그를 출력합니다.

```bash
./gradlew bootRun --args='--spring.profiles.active=local'
```

- 기동할 때 Flyway가 스키마를 적용합니다.
- 더미 시세는 `BTC`와 다른 통화 사이를 1 BTC = 100,000,000으로, 그 밖의 쌍은 1:1로 돌려줍니다. 요청 단가는 이 값에서 2% 안이어야 합니다(`ledger.trade.max-price-deviation-ratio`).
- 게이트웨이 시크릿을 설정하지 않으면 `X-Auth-*` 헤더만으로 인증됩니다. 헤더 형식은 [API 레퍼런스](API-Reference)를 보십시오.

프로파일과 설정 키 전체는 [설정](Configuration)에 있습니다.

### 거래를 시험하려면

계좌 개설 API와 입금 API가 없습니다. 거래 API를 호출하려면 계좌(`accounts`)와 결제 통화 원장(`monthly_account_ledgers`) 행을 DB에 직접 넣어야 합니다. 필요한 행은 E2E 테스트의 `seedAccount`가 보여 줍니다([`TradeToLedgerE2ETest`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/test/java/com/github/raonjena99/multi_currency_ledger_service/e2e/TradeToLedgerE2ETest.java)).

시스템 계정 두 개(`00000000-0000-0000-0000-000000000000`, `...0001`)는 마이그레이션이 만듭니다. 지우지 마십시오.

## 테스트

```bash
./gradlew test                                   # 전체 (Docker 필요)
./gradlew test --tests "*MoneyTest*"             # 일부만
./gradlew test jacocoTestReport jacocoTestCoverageVerification   # CI와 같은 검사
```

- 통합 테스트는 [`IntegrationTestSupport`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/test/java/com/github/raonjena99/multi_currency_ledger_service/IntegrationTestSupport.java)를 상속합니다. PostgreSQL·Redis·Kafka 컨테이너를 JVM당 한 번만 띄우고 `test` 프로파일로 실행합니다.
- 커버리지 최소선은 명령어(INSTRUCTION) 기준 70%입니다. `./gradlew check`도 이 검사를 포함합니다.
- 리포트: `build/reports/tests/test/`, `build/reports/jacoco/test/`

### 테스트 위치

`src/test/java/.../multi_currency_ledger_service/` 아래입니다.

| 패키지 | 내용 |
| :--- | :--- |
| `account`, `transaction`, `portfolio`, `reconciliation`, `common` | 운영 코드와 같은 구조의 단위·통합 테스트 |
| `architecture` | 모듈 경계 검증과 구성도 생성 (`LedgerArchitectureTest`) |
| `e2e` | 매수 요청부터 실제 Kafka를 거쳐 분개 저장까지 목 없이 통과하는 테스트 |
| `regression` | 과거 결함의 재발 방지. 금액 보존, 스키마 제약, 권한, API 오류 형식 등 |
| `repository`, `domain` | 리포지토리 쿼리, 엔티티 매핑 |

`@DisplayName`은 `"분류: 설명"` 형식입니다(예: `"회귀 테스트: 스키마와 도메인 정합성"`).

### 테스트를 작성할 때

- 테스트 데이터를 지울 때 `TRUNCATE TABLE accounts`를 쓰지 마십시오. 시스템 계정이 사라져 이후 테스트가 외래키 위반으로 실패합니다. 자식 테이블을 비운 뒤 `deleteTestAccounts()`를 호출합니다.
- 시세는 `ExchangeRateProvider`를 `@MockitoBean`으로 바꿔 고정합니다. 단가 검증(2%)을 통과하도록 현실적인 값을 줍니다.

## 모듈 경계 검증

Spring Modulith가 `account`, `transaction`, `portfolio`, `reconciliation`, `common`을 모듈로 인식합니다. [`LedgerArchitectureTest`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/test/java/com/github/raonjena99/multi_currency_ledger_service/architecture/LedgerArchitectureTest.java)의 `modules.verify()`가 순환 참조와 허용되지 않은 모듈 간 참조를 잡습니다.

- `common`은 열린 모듈(`Type.OPEN`)이라 어느 모듈에서나 참조할 수 있습니다.
- `account.domain.event`와 `reconciliation.domain.event`는 `events`라는 이름으로 공개됩니다.
- 다른 모듈의 내부 패키지를 직접 참조하면 이 테스트가 실패합니다.

이 테스트는 Docker 없이 돌아갑니다. 모듈 구조는 [아키텍처](Architecture)를 보십시오.

## 구성도 자동 생성

[`architecture-docs.yml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/.github/workflows/architecture-docs.yml)이 `docs/architecture/modulith/`의 구성도를 코드와 맞춥니다.

| 항목 | 내용 |
| :--- | :--- |
| 실행 조건 | main 푸시 중 `src/main/java/**`, `build.gradle`, `.github/workflows/**`가 바뀐 경우. Actions 탭에서 수동 실행도 가능 |
| 1. 추출 | `LedgerArchitectureTest`를 실행해 `build/spring-modulith-docs/`에 PlantUML(`.puml`)을 만듭니다 |
| 2. 렌더링 | `plantuml/plantuml` 이미지로 SVG를 만들고 `.puml`·`.svg`를 `docs/architecture/modulith/`에 복사합니다 |
| 3. PR | `docs/auto-update-architecture` 브랜치로 `docs: 아키텍처 다이어그램 자동 동기화` PR을 엽니다 |

- 변경이 없으면 PR이 생기지 않습니다. 생긴 PR은 검토 후 머지합니다.
- `docs/architecture/modulith/`는 손으로 고치지 마십시오. 다음 실행에서 덮어씁니다.
- 연달아 머지되면 이전 실행은 취소되고 최신 실행만 남습니다.

## 브랜치와 PR

main은 저장소 규칙(ruleset)으로 보호됩니다.

| 규칙 | 내용 |
| :--- | :--- |
| PR 필수 | main에 직접 푸시할 수 없습니다. 필수 승인 수는 0입니다 |
| 선형 이력 | 머지 커밋을 만들 수 없습니다. squash 또는 rebase로 머지합니다 |
| 강제 푸시·삭제 금지 | |

- **필수 상태 검사는 설정되어 있지 않습니다.** CI가 실패해도 머지 버튼이 막히지 않으니 결과를 확인하고 머지하십시오.
- 관리자는 규칙을 우회할 수 있지만, 변경은 항상 PR로 넣습니다.
- 브랜치 이름은 `<타입>/<설명>` 형식입니다. 예: `fix/redis-resilience-deps`, `docs/readme-cleanup`, `ci/release-pipeline`
- squash 머지하면 커밋이 하나일 때는 그 커밋 제목이, 여럿일 때는 PR 제목이 main의 커밋 메시지가 됩니다. **PR 제목도 커밋 규칙에 맞춰 씁니다.** 이 메시지로 다음 버전이 정해집니다.

## 커밋 규칙

[Conventional Commits](https://www.conventionalcommits.org/ko/v1.0.0/) 형식에 한국어 제목 한 줄로 씁니다. 필요할 때만 본문을 붙입니다.

```text
fix: Redis 장애 시 거래가 14초씩 지연되던 문제 수정
docs: 보안 정책(SECURITY.md) 추가
ci: Dependabot 커밋 후 gradlew.bat 이 변경됨으로 보여 문서 자동화 워크플로가 실패하던 문제 수정
```

| 접두어 | 릴리스 | 비고 |
| :--- | :--- | :--- |
| `feat:` | 마이너 (1.0.6 → 1.1.0) | |
| `fix:`, `fix(deps):` | 패치 (1.0.6 → 1.0.7) | 배포되는 이미지가 바뀌는 변경 |
| `feat!:` 등 `!` 또는 `BREAKING CHANGE:` | 메이저 | release-please 기본 규칙 |
| `docs:`, `ci:`, `chore:`, `chore(ci):`, `refactor:`, `test:` | 없음 | CHANGELOG에도 나오지 않습니다 |

## 릴리스

[release-please](https://github.com/googleapis/release-please)가 커밋 메시지로 버전을 정합니다(`release-type: simple`). 흐름은 [`release.yml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/.github/workflows/release.yml)에 있습니다.

```mermaid
flowchart LR
    A[main 푸시] --> B[release-please<br/>릴리스 PR 갱신]
    B -->|릴리스 PR 머지| C[태그 vX.Y.Z<br/>GitHub Release]
    C --> D[test<br/>./gradlew test]
    D --> E[이미지 빌드]
    E --> F[스모크 테스트]
    F --> G[Trivy 스캔]
    G --> H[GHCR 푸시]
```

1. main에 푸시될 때마다 `release-please--branches--main` 브랜치의 릴리스 PR(`chore(main): release X.Y.Z`)을 갱신합니다. 이 PR에는 다음 버전의 `CHANGELOG.md`가 들어 있습니다.
2. 릴리스 PR을 머지하면 `vX.Y.Z` 태그와 GitHub Release가 만들어집니다.
3. 같은 실행 안에서 태그를 체크아웃해 테스트하고, 이미지를 빌드해 스모크 테스트와 취약점 스캔을 통과하면 GHCR에 푸시합니다.
4. 이미지 태그는 `X.Y.Z`, `X.Y`, `latest`, `sha-xxxxxxx`입니다.

- 발행을 별도 워크플로로 나누지 않습니다. `GITHUB_TOKEN`으로 만든 릴리스 이벤트는 다른 워크플로를 실행하지 않기 때문입니다.
- 릴리스는 한 번에 하나씩, 취소 없이 끝까지 진행합니다.
- `build.gradle`의 `version`(`0.0.1-SNAPSHOT`)은 릴리스 버전과 연동되지 않습니다. 릴리스 버전은 태그와 `CHANGELOG.md`를 보십시오.

발행된 이미지를 서버에 배포하는 절차는 [배포](Deployment)에 있습니다.

## CI

[`ci.yml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/.github/workflows/ci.yml)은 main 대상 PR, main 푸시, 매주 월요일 00:00(UTC)에 실행됩니다. 두 잡이 병렬로 돕니다.

| 잡 | 하는 일 |
| :--- | :--- |
| `test` | `./gradlew test jacocoTestReport jacocoTestCoverageVerification`. 테스트 리포트(`test-results`)와 커버리지 리포트(`jacoco-coverage`)를 7일간 아티팩트로 남깁니다 |
| `image-smoke` | Docker 이미지를 빌드해 스모크 테스트를 돌리고 Trivy로 취약점을 스캔합니다 |

- 매주 실행은 코드가 그대로여도 새로 공개된 취약점을 잡기 위한 것입니다.
- 같은 PR에 새 커밋이 올라오면 이전 실행을 취소합니다. main 푸시는 커밋마다 끝까지 검증합니다.

### 스모크 테스트

[`deploy/smoke-test.sh`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/deploy/smoke-test.sh)는 빌드한 이미지를 운영용 스택(`deploy/docker-compose.yml`)으로 띄워 다음을 확인합니다.

1. `/actuator/health`가 `UP`
2. 존재하지 않는 계좌의 포트폴리오 조회가 `404`
3. 게이트웨이 시크릿 없는 요청이 `401` 또는 `403`

단위·통합 테스트는 로컬 빌드 산출물로 돌기 때문에 "이미지로 만든 jar가 뜨는가"는 이 검사만 확인합니다. 로컬 실행 방법은 [README의 배포](https://github.com/RaonJena99/multi-currency-ledger-service#배포)에 있고, 포트는 `SMOKE_PORT`(기본 18080)로 바꿀 수 있습니다.

### 취약점 스캔

Trivy(`aquasec/trivy:0.74.0`)가 이미지에서 **수정판이 나온** HIGH·CRITICAL 취약점을 찾으면 실패합니다.

- 먼저 의존성 버전을 올려 해결합니다(Dependabot PR 또는 `build.gradle`).
- 이 앱에서 악용할 수 없는 항목만 [`.trivyignore`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/.trivyignore)에 적습니다. 한 줄에 ID 하나, 바로 위에 악용할 수 없는 이유와 다시 볼 시점을 주석으로 씁니다.

## Dependabot

[`dependabot.yml`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/.github/dependabot.yml) 기준으로 매주 월요일에 업데이트 PR을 받습니다. PR마다 CI가 검증합니다.

| 대상 | 커밋 접두어 | 묶음 규칙 |
| :--- | :--- | :--- |
| Gradle | `fix(deps)` | ShedLock 모듈은 메이저 포함 한 PR(`shedlock`). 나머지 마이너·패치는 한 PR(`gradle-minor-and-patch`). 메이저는 따로 받습니다. 동시에 열리는 PR은 최대 5개 |
| Docker (`Dockerfile`) | `fix(deps)` | `eclipse-temurin`의 메이저 업데이트는 받지 않습니다. 태그의 `21`이 Java 버전이라 `build.gradle` 툴체인과 함께 올려야 합니다 |
| GitHub Actions | `chore(ci)` | 전부 한 PR(`github-actions`). 워크플로만 바뀌므로 릴리스를 만들지 않습니다 |

- `shedlock-spring`과 `shedlock-provider-jdbc-template`은 같은 버전이어야 해서 한 PR로 묶었습니다.
- 취약점 알림과 보안 업데이트 PR(Dependabot security updates)도 저장소 설정에서 켜져 있습니다.

## DB 마이그레이션 (Flyway)

마이그레이션은 [`src/main/resources/db/migration/`](https://github.com/RaonJena99/multi-currency-ledger-service/tree/main/src/main/resources/db/migration)에 둡니다.

- **파일 이름:** `V<yyyyMMddHHmm>__<설명>.sql` 형식으로 짓습니다. 예: `V202608240001__fix_transaction_entry_amount_constraint.sql`. 설명은 snake_case로 씁니다. 같은 날 여러 개를 만들 때는 시각 자리에 `0001`, `0002`처럼 순번을 쓰기도 합니다. 버전 숫자 순서가 곧 적용 순서입니다.
- **베이스라인:** 첫 파일 `V202606190133__baseline_v1.sql`은 이전 마이그레이션 V1~V9를 하나로 합친 `pg_dump` 결과입니다.
- **`db/archive/`:** 합치기 전의 V1~V9 스크립트를 보관만 합니다. Flyway 경로(`classpath:db/migration`)에 없어 적용되지 않습니다. 새 파일을 여기에 넣지 마십시오.
- **엔티티를 바꾸면 마이그레이션도 추가합니다.** `ddl-auto: validate`라서 컬럼이 맞지 않으면 기동에 실패합니다.
- `validate`는 CHECK 제약과 인덱스를 검사하지 않습니다. 제약이 도메인 동작과 맞는지는 [`SchemaGuardTest`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/src/test/java/com/github/raonjena99/multi_currency_ledger_service/regression/SchemaGuardTest.java)가 확인합니다.
- 이미 적용된 파일은 수정하지 말고 새 파일로 고칩니다. Flyway가 체크섬 불일치로 기동을 거부합니다.
- DB와 애플리케이션 모두 UTC 기준입니다.

## 코드 스타일

- 포매터나 린터(Spotless, Checkstyle 등)는 빌드에 설정되어 있지 않습니다. 주변 코드의 형식을 따릅니다.
- 주석과 Javadoc은 한국어로 씁니다. 코드만 보고 알 수 없는 "왜"를 적습니다.
- 줄 끝: `gradlew`는 LF로 고정하고 `*.bat`은 변환하지 않습니다([`.gitattributes`](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/.gitattributes)).
