# 블록체인 예측시장 학습 프로젝트

DDD, TDD, Clean Architecture를 실제 개발 흐름에서 적용하고 검증하기 위한 개인 프로젝트입니다.

이 프로젝트의 가장 중요한 목표는 예측시장 서비스 자체를 빠르게 완성하는 것이 아닙니다. 비즈니스 규칙을 도메인 모델로 표현하고, 테스트를 통해 설계를 발전시키며, 데이터베이스·블록체인·결제·AI 같은 외부 기술을 도메인에서 분리하는 전 과정을 경험하는 데 목적이 있습니다.

## 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 개발 형태 | 개인 학습 프로젝트 |
| Core MVP | 9주 |
| Extension 포함 | 12주 |
| 주당 예상 시간 | 약 18시간 |
| 아키텍처 | Modular Monolith + Clean Architecture |
| Backend | Spring Boot, JPA |
| Database | PostgreSQL |
| Smart Contract | Solidity |
| Contract Test | Foundry |
| 개발 체인 | Anvil 로컬 체인, 필요 시 Testnet |
| Frontend | 핵심 사용자 흐름을 확인할 수 있는 최소 UI |

## 학습 목표

- DDD로 비즈니스 용어, 규칙, 도메인 경계를 식별한다.
- 핵심 불변식과 상태 전이를 TDD로 구현한다.
- Domain이 Spring, JPA, HTTP, Web3 등의 구현 기술에 의존하지 않게 한다.
- 기능을 기술 계층별로 나누지 않고 Vertical Slice 단위로 완성한다.
- 구현 과정에서 발견한 문제를 바탕으로 도메인 모델과 경계를 반복해서 수정한다.
- 온체인과 오프체인의 경계, 비동기 상태, 멱등성 및 장애 복구를 경험한다.
- DDD, TDD, Clean Architecture가 유용한 지점과 과도해지는 지점을 기록한다.

## 핵심 사용자 흐름

Core MVP는 다음 흐름을 완성하는 것을 목표로 합니다.

```text
회원가입 및 지갑 연결
        ↓
포인트 충전 및 PointToken mint
        ↓
시장 조회
        ↓
PointToken approve
        ↓
시장에 베팅하고 자산 escrow
        ↓
관리자가 결과 확정 또는 시장 취소
        ↓
사용자가 claim 또는 refund
        ↓
PointToken burn 후 인출
```

초기 베팅은 사용자가 직접 트랜잭션을 전송하는 방식으로 구현합니다. EIP-712 서명, Relayer 및 Batch 처리는 Core MVP 이후 Extension에서 도입합니다.

## 도메인 구성

### Prediction Market — Core Domain

프로젝트에서 DDD와 TDD를 가장 강하게 적용하는 영역입니다.

주요 모델 후보:

- `Market`
- `Bet`
- `MarketResult`
- `SettlementPolicy`
- `Claim`
- `Refund`

주요 규칙:

- `OPEN` 상태의 시장에만 베팅할 수 있다.
- 참여 마감 이후에는 베팅할 수 없다.
- 한 사용자는 한 시장에 한 번만 참여할 수 있다.
- 최소·최대 베팅 금액을 준수해야 한다.
- 시장 결과는 한 번만 확정할 수 있다.
- 취소된 시장은 결과를 확정할 수 없다.
- 승자 측 풀이 0이면 모든 참여자가 원금을 환불받는다.
- claim과 refund는 사용자별로 한 번만 실행할 수 있다.
- `SETTLED` 이후에는 이전 상태로 돌아갈 수 없다.

### Membership — Supporting Context

- 회원가입, 로그인 및 로그아웃
- 지갑 nonce 발급과 서명 검증
- 지갑 소유권 확인 및 계정 바인딩
- `USER`, `ADMIN` 권한 관리
- 인증·인가와 도메인 자격의 분리

### Funds — Supporting Context

- Mock PG를 통한 포인트 충전
- PointToken mint 및 burn
- 충전과 인출의 비동기 상태 관리
- 블록체인 트랜잭션 상태 및 재처리 관리
- 온체인 잔액을 최종 Source of Truth로 사용

### Rewards — Extension Context

- 정산 완료 후 Mileage 적립
- Raffle, Entry 및 Drawing
- Prediction Market과 Domain Event로 연결
- 이벤트 중복 수신에 대한 멱등성 보장

### Insights — Extension Context

- 경기 사전 정보
- 경기 및 베팅 사후 복기
- 사용자 베팅 통계 설명
- 외부 AI를 `GameInsightPort` 뒤의 교체 가능한 Adapter로 연결

## Context 관계

```text
Membership ── 사용자·관리자 자격 ──▶ Prediction Market
Funds ─────── 포인트·자산 처리 ────▶ Prediction Market
Prediction Market ── 정산 이벤트 ─▶ Rewards
Insights ─────────── 조회·설명 ────▶ Prediction Market
```

각 Context는 코드 수준에서 경계를 유지하지만 하나의 애플리케이션으로 배포합니다. 분산 시스템의 운영 복잡성을 피하면서 Strategic DDD와 모듈 경계를 학습하기 위한 선택입니다.

## 아키텍처

의존성은 항상 외부에서 내부로 향합니다.

```text
Adapter
   ↓
Application
   ↓
Domain
```

예상 패키지 구조:

```text
backend/
├─ prediction/
│  ├─ domain/
│  ├─ application/
│  │  └─ port/
│  │     ├─ in/
│  │     └─ out/
│  └─ adapter/
│     ├─ in/web/
│     └─ out/
│        ├─ persistence/
│        └─ blockchain/
├─ membership/
├─ funds/
├─ rewards/
└─ insights/
```

Domain 계층은 다음 기술을 알지 않아야 합니다.

- Spring 및 JPA
- PostgreSQL
- HTTP
- Solidity와 Web3
- Mock PG
- AI API

Port는 실제 외부 경계가 존재할 때만 만듭니다. Repository, 결제, 블록체인, 시간 및 외부 AI는 좋은 Port 후보지만, 근거 없는 `ServiceImpl`, `ManagerImpl` 구조는 만들지 않습니다.

## 주요 상태 모델

### 시장

```text
OPEN
 ↓
CLOSED
 ├──▶ SETTLED
 └──▶ CANCELLED
```

다음 전이는 허용하지 않습니다.

```text
SETTLED   → OPEN
CANCELLED → SETTLED
OPEN      → SETTLED
```

### 온체인 베팅

```text
REQUESTED
    ↓
CHAIN_PENDING
    ├──▶ CONFIRMED
    └──▶ FAILED
```

### 포인트 충전

```text
PAYMENT_REQUESTED
    ↓
PAYMENT_SUCCEEDED
    ↓
MINT_PENDING
    ├──▶ CONFIRMED
    └──▶ FAILED
```

### 인출

```text
WITHDRAWAL_REQUESTED
    ↓
BURN_PENDING
    ↓
BURN_CONFIRMED
    ↓
WITHDRAWAL_COMPLETED
```

burn 성공 후 Mock 지급이 실패하는 상황을 retry, idempotency, reconciliation 학습 시나리오로 사용합니다.

## 정산과 환불

정산은 파라뮤추얼 방식을 사용하며 기본 rake는 5%입니다. 정수 나눗셈으로 발생하는 dust 처리 정책은 구현 전에 명시적으로 결정합니다.

정산과 취소 모두 관리자가 여러 사용자에게 반복 송금하지 않고 Pull 방식으로 처리합니다.

```text
SETTLED   → Claim Entitlement  → 사용자 claim()
CANCELLED → Refund Entitlement → 사용자 refund()
```

이를 통해 대량 반복 전송과 gas 문제를 줄이고, reentrancy 및 중복 수령 방지를 명시적인 도메인 규칙으로 다룹니다.

## TDD 전략

다음 항목에는 TDD를 집중적으로 적용합니다.

- 시장 상태 전이
- 참여 마감 시간
- 최소·최대 베팅 금액
- 중복 베팅
- 결과 중복 확정
- 정산 공식과 예외 사례
- 중복 claim 및 refund
- 권한과 도메인 자격
- 이벤트 재처리와 Mileage 중복 적립

단순 DTO 매핑, getter/setter, Controller 위임, 설정 파일 및 단순 UI에는 같은 강도로 적용하지 않습니다. 테스트는 내부 구현보다 비즈니스 행위를 표현해야 합니다.

## Vertical Slice 개발 루프

각 Slice는 다음 순서로 진행합니다.

1. Example과 Acceptance Criteria를 작성한다.
2. 실패하는 Domain Test를 만든다.
3. 테스트를 통과하는 최소 Domain 코드를 구현한다.
4. 발견된 개념을 모델과 Value Object에 반영한다.
5. Application Use Case를 구현한다.
6. 필요한 외부 경계에만 Port를 정의한다.
7. REST, JPA, Blockchain 등의 Adapter를 구현한다.
8. Integration Test와 E2E Test로 전체 흐름을 확인한다.
9. 아키텍처를 검토하고 ADR과 Learning Log를 작성한다.

완료 단위는 `BE 완료`, `Contract 완료`, `FE 완료`가 아니라 사용자가 실제로 수행할 수 있는 하나의 흐름입니다.

## 12주 로드맵

| 주차 | 목표 | 주요 결과물 |
|---|---|---|
| 1주차 | DDD 탐색 + Walking Skeleton | 문제 정의, 용어집, Context Map, 관리자 시장 생성 Slice |
| 2주차 | Membership | 가입, 로그인, nonce, 서명 검증, Wallet Binding, ADMIN |
| 3주차 | Market | 시장 생성·목록·상세, `OPEN → CLOSED` |
| 4주차 | PointToken + 충전 | Mock PG, mint, 충전 상태 관리 |
| 5주차 | Direct On-chain Betting | approve, placeBet, escrow, 베팅 상태 관리 |
| 6주차 | Result / Cancel / Settlement | resolve, cancel, 정산, claim/refund entitlement |
| 7주차 | Claim + Mileage | claim, refund, 정산 이벤트와 Mileage 적립 |
| 8주차 | Withdrawal + My Page | burn, Mock 인출, 거래·베팅·정산 이력 |
| 9주차 | Hardening | 동시성, 트랜잭션, 멱등성, retry, 보안, invariant |
| 10주차 | Rewards / Raffle | 새로운 Bounded Context와 응모 흐름 |
| 11주차 | EIP-712 + Relayer + Batch | BetIntent, queue, batch, relayer |
| 12주차 | AI / Insights | Fake Provider와 LLM Adapter를 이용한 기능 1개 이상 |

9주차가 Core MVP 종료 지점이며 10~12주차는 Extension입니다.

## 1주차 시작 범위

첫 Vertical Slice는 다음 흐름을 완성합니다.

```text
POST /admin/markets
        ↓
CreateMarketUseCase
        ↓
Market Domain
        ↓
MarketRepository Port
        ↓
JPA Adapter
        ↓
PostgreSQL
```

Acceptance Criteria:

- 유효한 참여 마감, 경기 시작 시각 및 min/max 조건이면 `OPEN` 시장이 생성된다.
- 참여 마감이 경기 시작과 같거나 늦으면 생성이 거절된다.
- `minStake > maxStake`이면 생성이 거절된다.
- 생성된 시장을 PostgreSQL에서 다시 조회할 수 있다.
- Domain 코드가 Spring과 JPA를 직접 참조하지 않는다.

1주차 완료 시점에는 용어집, Context Map, 첫 Domain Test, HTTP부터 DB까지 연결된 시장 생성 기능, 통합 테스트, ADR 및 Learning Log가 존재해야 합니다.

## 주간 작업 루틴

| 요일 | 작업 | 예상 시간 |
|---|---|---:|
| 월 | 다음 Slice의 Example / Acceptance Criteria | 2시간 |
| 화 | Domain TDD | 2시간 |
| 수 | Application 구현 및 Test | 2시간 |
| 목 | Adapter 구현 | 2시간 |
| 금 | Integration Test 및 Refactoring | 2시간 |
| 토 | Frontend·Blockchain을 포함한 E2E | 4시간 |
| 일 | Refactoring, ADR, Learning Log, 다음 Slice 준비 | 4시간 |

## 아키텍처 결정

현재 채택한 주요 결정은 다음과 같습니다.

| ADR | 결정 |
|---|---|
| ADR-001 | Bounded Context 경계를 유지하는 Modular Monolith를 사용한다. |
| ADR-002 | PointToken은 ERC-20으로 구현한다. |
| ADR-003 | 초기 베팅은 Direct Transaction으로 구현한다. |
| ADR-004 | 취소와 정산 지급은 Pull 방식으로 처리한다. |
| ADR-005 | 포인트 잔액의 최종 기준은 온체인으로 둔다. |
| ADR-006 | AI 기능은 Core 완료 후 교체 가능한 Adapter로 추가한다. |

구현 중 전제가 바뀌면 기존 결정을 조용히 덮어쓰지 않고 새로운 ADR로 변경 이유와 트레이드오프를 기록합니다.

## Slice 종료 체크리스트

- 규칙이 올바른 Bounded Context에 있는가?
- Domain이 Framework 또는 외부 기술을 알고 있지 않은가?
- Application Service가 도메인 규칙을 대신 소유하고 있지 않은가?
- Port가 실제 외부 경계를 표현하는가?
- 근거 없이 추상화를 일찍 만들지 않았는가?
- 테스트가 구현 세부사항에 종속되지 않았는가?
- 실패, 중복 요청 및 재처리 시나리오가 검증되었는가?
- 하나의 사용자 가치 흐름이 끝까지 동작하는가?

## Learning Log

각 Slice가 끝나면 다음 질문에 답합니다.

1. 처음 어떤 설계를 선택했는가?
2. 개발하면서 어떤 문제가 발생했는가?
3. 설계를 어떻게 변경했는가?
4. DDD, TDD, Clean Architecture 중 무엇이 도움이 되었는가?
5. 적용하지 않았다면 코드가 어떻게 달라졌을 것 같은가?
6. 다음 Slice에서는 무엇을 바꿀 것인가?

## 프로젝트 문서

- [상세 기획안](./ddd_tdd_clean_architecture_prediction_market_plan.md)
- [로드맵 및 실행 관리 스프레드시트](./ddd_tdd_clean_architecture_prediction_market_plan.xlsx)

## 현재 상태

현재는 기획 및 초기 설계 단계입니다. 구현을 시작하면 이 섹션에 로컬 실행 방법, 환경 변수, 데이터베이스와 Anvil 실행 절차, 테스트 명령 및 주요 API를 추가합니다.
