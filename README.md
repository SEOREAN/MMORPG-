### [GitHub README.md 초안]

````markdown
# ⚖️ MMORPG: Intelligent Fraud Detection & Punitive System (IFDS)
> **"경제 사범에게는 박탈감을, 피해자에게는 효능감을."**<br>
> MMORPG 경제 생태계를 위한 자율 규제 및 징벌적 금융 치료 모듈

[![Tech Stack](https://img.shields.io/badge/Language-C%23-green)]
[![Database](https://img.shields.io/badge/Database-MySQL%20%7C%20Redis-blue)]
[![Architecture](https://img.shields.io/badge/Design-Microservices-orange)]

---

## 📋 Project Overview (프로젝트 개요)

**MMORPG-IFDS**는 온라인 게임 내의 비대칭 정보와 시스템 허점을 이용한 '경제 사기(Fraud)'를 실시간으로 탐지하고, 자동화된 사법 처리를 수행하는 **경제 거버넌스 모듈**입니다.

과거 물류 현장에서 흐름을 제어하던 경험을 바탕으로, 디지털 경제의 불건전한 자금 흐름(사기, 작업장)을 차단하고 **'인플레이션 제어(Gold Sink)'**와 **'정의 구현(Entertainment)'**을 동시에 달성하는 것을 목표로 설계되었습니다.

### 🎯 Key Objectives
1.  **3-Layer Detection:** 가격 데이터, 유저 행동 패턴, 자연어 처리(NLP)를 결합한 정밀 탐지.
2.  **Automated Justice:** 적발 즉시 자산 압류, 피해 보상, 차액 소각의 원자적(Atomic) 실행.
3.  **Psychological UX:** 가해자에게는 '시각적 불편함'을, 피해자에게는 '즉각적 보상'을 제공하여 행동 교정.

---

## 🏗 System Architecture (시스템 아키텍처)

이 시스템은 성능 최적화를 위해 **비용이 낮은 연산부터 순차적으로 필터링**하는 파이프라인 구조를 따릅니다.

### 1. Logic Flowchart
```mermaid
flowchart TD
    Start([Transaction Attempt]) --> Step1{Price > High Watermark?}
    Step1 -- Yes --> Step2{Seller Playtime >> Buyer?}
    Step1 -- No --> Pass([Allow Trade])
    Step2 -- Yes (Risk) --> Step3[NLP Analysis (Redis Snapshot)]
    Step2 -- No --> Pass
    Step3 --> Judge{Deceptive Intent?}
    Judge -- Yes --> Safety{Mode Check}
    Safety -- Learning Mode --> Log[Log Only (Shadow Run)]
    Safety -- Active Mode --> Execute[PUNISHMENT PROTOCOL]
    
    subgraph Execution Engine
    Execute --> Confiscate[10x Penalty]
    Confiscate --> Refund[Victim Refund]
    Refund --> Burn[Incineration]
    Burn --> Debtor{Insolvent?}
    Debtor -- Yes --> Slave[Debtor Status Applied]
    end
````

### 2\. Core Features

  * **High Watermark Logic:** 상위 1% 아웃라이어를 제거한 75분위(P75) 가격을 기준으로 폭리 여부 판별.
  * **Redis Circular Buffer:** 채팅 로그를 메모리에 5분간만 임시 저장하여 개인정보 이슈 최소화 및 스토리지 비용 절감.
  * **Insurance Fund:** 깡통 계정(Mule Account)에 의한 사기 발생 시, 시스템 잉여금으로 피해자 우선 구제.

-----

## 💾 Database Design (ERD)

데이터 무결성과 금융 추적을 위해 정규화된 RDBMS 설계를 기본으로 하며, 증거 보존을 위해 NoSQL(JSON) 구조를 혼합했습니다.

```mermaid
erDiagram
    MARKET_METRICS {
        varchar item_id PK
        varchar stat_hash PK "Option Composite Key"
        decimal p75_price
    }
    FRAUD_JUDGMENT_LOG {
        varchar case_id PK
        json evidence_snapshot "Chat Log Dump"
        enum execution_mode "LEARNING/ACTIVE"
    }
    DEBTOR_LEDGER {
        bigint debt_id PK
        decimal total_debt
        boolean is_insolvent
    }
    
    MARKET_METRICS ||--o{ FRAUD_JUDGMENT_LOG : references
    FRAUD_JUDGMENT_LOG ||--|{ DEBTOR_LEDGER : triggers
```

  * **`stat_hash`:** 동일 아이템이라도 옵션(Stat)에 따라 시세가 다른 MMORPG 특성을 반영한 복합 키 설계.
  * **`execution_mode`:** 시스템 초기 도입 시 오탐(False Positive) 방지를 위한 학습 모드 플래그.

-----

## 📱 UX/UI Design Philosophy

백엔드 로직을 사용자 경험으로 시각화하여, 시스템의 개입을 엔터테인먼트로 승화시켰습니다.

### 1\. For Victim: Justice Report

> *"정의가 구현되었습니다."*

  * 사건 해결 즉시 전송되는 **영수증 형태의 리포트**.
  * 회수된 원금, 가해자의 처벌 내역, 그리고 **[실시간 노역 관전하기]** 버튼 제공.

### 2\. For Offender: Debtor HUD

> *"갚지 않으면, 게임은 지옥이 된다."*

  * 화면 상단에 제거 불가능한 **붉은색 빚 카운터(HUD)** 고정.
  * 모든 골드 획득 시 `+100G` 대신 `+10G (90G 압류됨)` 텍스트 출력으로 박탈감 부여.

-----

## ⚙️ Engineering Challenges & Solutions

### Q1. NLP 분석으로 인한 거래 지연(Latency) 문제

  * **Problem:** 거래 시점마다 AI 분석을 수행하면 동기 방식(Synchronous) 처리 시 UX 저하 발생.
  * **Solution:** \*\*'낙관적 업데이트(Optimistic UI)'\*\*와 **'사후 검증'** 도입. 거래는 즉시 체결시키고, 5초 내 비동기 분석 후 사기 판정 시 **Saga Pattern**을 이용한 보상 트랜잭션(강제 롤백) 실행.

### Q2. 동시성(Concurrency) 및 자금 빼돌리기

  * **Problem:** 처벌 확정 직전 자산을 다른 계정으로 이체하는 Race Condition.
  * **Solution:** `SELECT ... FOR UPDATE` 구문을 활용한 **비관적 락(Pessimistic Lock)** 적용으로 분석 진행 중 계좌 동결.

-----

## 👨‍💻 Author Info

**SEOREAN (서리안)**

  * **Role:** System Architect & Backend Developer
  * **Vision:** "현실의 물류 흐름을 최적화하던 감각으로, 디지털 세계의 가치 흐름을 설계합니다."
  * **Focus:** Economic Governance, System Architecture, C\# Game Dev.

<!-- end list -->
