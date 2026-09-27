<div align="center">

<h2>Multi-Currency Ledger Service</h2>

법정화폐·암호화폐를 함께 다루는 복식부기 원장 서비스

[![Release](https://img.shields.io/github/v/release/RaonJena99/multi-currency-ledger-service?label=release)](https://github.com/RaonJena99/multi-currency-ledger-service/releases)
[![CI](https://github.com/RaonJena99/multi-currency-ledger-service/actions/workflows/ci.yml/badge.svg)](https://github.com/RaonJena99/multi-currency-ledger-service/actions/workflows/ci.yml)

[README](https://github.com/RaonJena99/multi-currency-ledger-service#readme) · [릴리스](https://github.com/RaonJena99/multi-currency-ledger-service/releases) · [컨테이너 이미지](https://github.com/RaonJena99/multi-currency-ledger-service/pkgs/container/multi-currency-ledger-service) · [보안 정책](https://github.com/RaonJena99/multi-currency-ledger-service/security/policy)

</div>

## 어디서부터 볼까요

| 하고 싶은 일 | 먼저 볼 문서 |
| :--- | :--- |
| API를 호출하고 싶다 | [API 레퍼런스](API-레퍼런스) |
| 서버에 설치하거나 버전을 올린다 | [배포](배포) → [설정](설정) |
| 장애가 났다 | [문제 해결](문제-해결) → [데드레터 처리](데드레터-처리) |
| 지표와 로그를 보고 싶다 | [모니터링](모니터링) |
| 구조와 설계 이유를 알고 싶다 | [아키텍처](아키텍처) → [설계 결정 기록](설계-결정-기록) |
| 코드를 고치고 싶다 | [개발 가이드](개발-가이드) |

## 문서 지도

<table>
<tr>
<td width="50%" valign="top">

**🔌 API**

- [API 레퍼런스](API-레퍼런스)<br>인증 헤더, 엔드포인트, 오류 코드

**🧭 설계**

- [아키텍처](아키텍처)<br>모듈 구성과 요청 처리 흐름
- [도메인 모델](도메인-모델)<br>Money, 월차 원장, 분개, 대사 규칙
- [설계 결정 기록](설계-결정-기록)<br>주요 결정의 배경과 트레이드오프

</td>
<td width="50%" valign="top">

**🛠️ 운영**

- [배포](배포)<br>설치, 업그레이드, 롤백
- [데드레터 처리](데드레터-처리)<br>격리된 건 확인과 재처리
- [모니터링](모니터링)<br>지표, 헬스 체크, 로그
- [문제 해결](문제-해결)<br>증상별 원인과 조치

**⚙️ 설정·개발**

- [설정](설정)<br>설정 키와 환경 변수 전체
- [개발 가이드](개발-가이드)<br>로컬 환경, 테스트, PR·릴리스 규칙

</td>
</tr>
</table>

## 한눈에 보는 흐름

잔고는 요청 안에서 바로 바뀌고, 분개는 Kafka를 거쳐 비동기로 기록됩니다.

```mermaid
flowchart LR
    req["매수·매도 요청"] --> bal["잔고 갱신<br/>+ 아웃박스 저장"]
    bal --> kafka[["Kafka"]]
    kafka --> ledger["복식부기 분개 기록"]
    price["외부 시세"] --> bal
    price --> pf["포트폴리오 평가"]
    batch["월간 대사 배치"] -->|"수수료 보정"| kafka
```

자세한 흐름은 [아키텍처](아키텍처)에 있습니다. 코드를 어떤 순서로 읽을지는 [코드 읽기 가이드](https://github.com/RaonJena99/multi-currency-ledger-service/blob/main/docs/CODE_READING_GUIDE.md)를 보십시오.
