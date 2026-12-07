---
title: "확장 가상 동기성(Extended Virtual Synchrony) 개요"
date: 2026-11-26
lastmod: 2026-11-26
author: "Davi"
description: "확장 가상 동기성(EVS) 시리즈의 출발점이다. 가상 동기성과 EVS가 네트워크 분할에 대응하는 방식을 표로 견주고, 논문의 알고리즘이 Totem과 Corosync를 거쳐 Proxmox VE로 이어지는 맥락, 시리즈의 범위와 원칙, 1부부터 부록까지 읽는 순서를 안내한다."
slug: "evs-overview"

section: "deep-dive"
category: "deep-dive/group-communication/extended-virtual-synchrony"
tags: [distributed-systems, group-communication, virtual-synchrony, extended-virtual-synchrony, totem, corosync]

# ── deep-dive 전용 필드 ──
doc_type: "technical-deep-dive"
milestone: ~
series: "Extended Virtual Synchrony"
series_order: 0

status: "wip"
difficulty: "advanced"
order: 0
toc: true
search: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [drafting, research, diagramming]
  model: ["claude-opus-5.5"]
  review: "reviewed"
---

# 확장 가상 동기성(Extended Virtual Synchrony) 개요 {#overview}

확장 가상 동기성(Extended Virtual Synchrony, EVS)은 여러 프로세스가 메시지를 주고받으며 같은 상태를 유지하도록 돕는 그룹 통신 모델이다. 네트워크가 여러 조각으로 갈라졌다가 다시 합쳐지거나, 장애를 겪은 프로세스가 디스크 기록을 간직한 채 돌아와도 **모든 프로세스가 서로 모순 없는 메시지 기록을 갖게 한다.** Moser, Amir, Melliar-Smith, Agarwal이 1994년 분산 컴퓨팅 시스템 국제 학술대회(ICDCS)에서 발표한 논문이 이 모델을 정식화했다([원문](https://doi.org/10.1109/ICDCS.1994.302392)).

이 모델은 논문 속에만 있지 않다. 논문의 알고리즘은 Totem 프로토콜로 구현되었고, Totem은 지금도 Corosync의 핵심 프로토콜이다. Corosync는 Proxmox VE 같은 클러스터가 노드 사이 통신과 설정 복제에 쓰는 엔진이다. `pvecm status`에 보이는 Ring ID와 멤버 목록, 쿼럼을 잃은 노드가 읽기 전용으로 바뀌는 동작이 모두 이 모델과 이어진다.

## 가상 동기성과 확장 가상 동기성 {#vs-and-evs-at-a-glance}

EVS는 먼저 나온 가상 동기성(virtual synchrony, VS)을 넓힌 모델이다. 두 모델은 이름이 한 단어만 다르지만, 네트워크가 갈라졌을 때의 대응은 정반대다. 이 차이를 먼저 잡아 두면 나머지 내용이 쉽게 읽힌다.

| 구분 | 가상 동기성(VS) | 확장 가상 동기성(EVS) |
| --- | --- | --- |
| 제안 | Birman, Isis 툴킷 | Moser 외, 1994년 논문 |
| 네트워크가 갈라지면 | 주 컴포넌트 하나만 계속 일하고 나머지는 멈춘다 | 모든 컴포넌트가 계속 일한다 |
| 일관성을 지키는 방법 | 살아남는 기록을 하나로 제한한다 | 각 메시지가 어떤 멤버 구성에서 전달되었는지 애플리케이션에 알린다 |
| 멤버 목록의 이름 | 뷰(view) | 구성(configuration) |
| 장애 뒤 돌아온 프로세스 | 새 식별자를 받은 새 프로세스로 취급한다 | 같은 식별자로 돌아오고 디스크 기록도 이어진다 |
| 대가 | 소수 쪽 컴포넌트는 아무 일도 하지 못한다 | 병합 뒤 기록 조정은 애플리케이션의 책임이다 |

컴포넌트와 주 컴포넌트의 정확한 뜻은 1부와 2부에서 정의한다.

## 이 시리즈의 범위와 원칙 {#scope-and-conventions}

이 시리즈는 EVS 논문 전체를 배경 지식부터 다시 풀어 쓴 해설이다. 원문은 이용 허락 표시가 없는 IEEE 출판물이므로 논문의 문단을 옮긴 번역문은 싣지 않았고, 내용은 빠짐없이 다루되 설명은 새로 썼다. 다만 이력 조건 C1~C3과 L1~L5, 명세 1~7처럼 정의의 문구 자체가 중요한 곳은 원문을 그대로 싣고 풀이를 붙인다. 원문 그림은 옮기지 않았고, 이 시리즈의 다이어그램은 모두 새로 그렸다. 논문의 각 절이 이 시리즈의 어디에 대응하는지는 [부록 C](./appendix-c-paper-map.md)에 표로 정리했다.

논문 밖의 내용도 함께 다룬다. 논문의 알고리즘이 Totem과 Corosync에서 어떤 모습으로 남아 있는지 소스 코드와 API 문서로 확인했다. 같은 문제를 다른 방식으로 푸는 Spread, Galera Cluster, Raft와 etcd, JGroups와 Infinispan, Kafka와 RabbitMQ도 나란히 놓았다.

다음 원칙으로 적는다.

- 원문의 절 번호는 확인용으로 괄호에 적는다. 예: (원문 2.1절)
- 공식 문서와 소스 코드로 확인한 내용에는 출처 링크를 단다. 근거를 직접 확인하지 못하고 추론으로 덧붙인 설명에는 논리적 추론이라고 표시한다.
- 형식 모델의 사건과 기호는 수식으로 적고, 같은 내용을 쉬운 문장으로 함께 풀어 쓴다.

## 시리즈의 흐름 {#document-flow}

각 부는 앞 부가 남긴 질문에 답하는 순서로 놓였다.

1. [1부 배경 지식](./01-background.md): 복제가 왜 같은 순서를 요구하는지, 장애와 네트워크 분할이 그 순서를 어떻게 흔드는지
2. [2부 가상 동기성](./02-virtual-synchrony.md): EVS의 출발점인 모델의 정의, 형식 모델, 한계
3. [3부 확장 가상 동기성 모델](./03-evs-model.md): 구성, 정규 구성과 전이 구성, 세 단계의 전달 서비스
4. [4부 명세 1~7](./04-specifications.md): 모델을 이벤트와 순서 관계로 정확히 적은 규칙
5. [5부 EVS 구현 알고리즘](./05-algorithm.md): 명세를 지키는 복구 알고리즘과 그것이 명세를 지키는 근거
6. [6부 주 컴포넌트와 가상 동기성 필터](./06-primary-component-and-filter.md): EVS 위에서 VS를 다시 만드는 방법과 두 모델의 비교
7. [7부 실무 시스템에 남은 EVS](./07-implementations.md): Totem, Corosync, Spread, Galera Cluster, Proxmox VE, JGroups와 Infinispan
8. [8부 메시지 큐와 비교](./08-message-queues.md): Kafka, RabbitMQ와 같은 점과 다른 점
9. [9부 한계와 설계 지침](./09-limits-and-design.md): 보장이 끝나는 지점과 설계할 때의 점검 목록

부록에는 [용어 정리](./appendix-a-glossary.md), [원문 표기 정정](./appendix-b-errata.md), [원문 대응표](./appendix-c-paper-map.md), [논문의 참고 문헌](./appendix-d-paper-references.md), [참고 자료](./references.md)를 모았다.

이 사이트의 [네트워크 학습 Stage 5](../../../notes/linux/network/06-stage-5.md)가 Corosync Totem 프로토콜의 동작을 다뤘다면, 이 시리즈는 그 프로토콜이 지키는 약속인 EVS 모델을 다룬다.
