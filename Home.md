법정화폐·암호화폐를 함께 다루는 복식부기 원장 서비스의 위키입니다.
서비스 소개와 빠른 시작은 [README](https://github.com/RaonJena99/multi-currency-ledger-service#readme)에 있고, 위키에는 API 사용법, 운영 절차, 설계 배경, 설정과 개발 규칙을 정리합니다.

## 문서 목록

### API

| 페이지 | 내용 |
| :--- | :--- |
| [API 레퍼런스](API-Reference) | 인증 헤더, 엔드포인트별 요청·응답, 에러 코드 |

### 운영

| 페이지 | 내용 |
| :--- | :--- |
| [배포](Deployment) | 서버 설치, 버전 업그레이드, 롤백, 기동 확인 |
| [데드레터 처리](Dead-Letters) | 아웃박스·원장·대사 데드레터 확인과 재처리 |
| [모니터링](Monitoring) | Prometheus 지표, 로그, 헬스체크 |
| [문제 해결](Troubleshooting) | 증상별 원인과 조치 |

### 설계

| 페이지 | 내용 |
| :--- | :--- |
| [아키텍처](Architecture) | 모듈 구성과 핵심 흐름 |
| [도메인 모델](Domain-Model) | Money, 월차 원장, 분개, 대사 |
| [설계 결정 기록](Design-Decisions) | 주요 설계를 고른 이유와 트레이드오프 |

### 설정·개발

| 페이지 | 내용 |
| :--- | :--- |
| [설정](Configuration) | 설정 키와 환경 변수 전체 목록 |
| [개발 가이드](Development-Guide) | 로컬 환경, 테스트, 커밋·PR·릴리스 규칙 |

## 함께 보기

- [코드 읽기 가이드](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/docs/CODE_READING_GUIDE.md): 코드를 어떤 순서로 읽을지 안내합니다.
- [릴리스](https://github.com/RaonJena99/multi-currency-ledger-service/releases)와 [CHANGELOG](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/CHANGELOG.md)
- [컨테이너 이미지](https://github.com/RaonJena99/multi-currency-ledger-service/pkgs/container/multi-currency-ledger-service)
- [보안 정책](https://github.com/RaonJena99/multi-currency-ledger-service/security/policy)

> [!NOTE]
> 위키는 코드와 따로 관리되므로 내용이 코드보다 늦게 반영될 수 있습니다. 둘이 다르면 코드가 기준입니다.
