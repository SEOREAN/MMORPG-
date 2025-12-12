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
