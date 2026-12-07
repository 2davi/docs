---
title: "8부 메시지 큐와 비교"
date: 2026-11-26
lastmod: 2026-11-26
author: "Davi"
description: "EVS를 Kafka, RabbitMQ 같은 메시지 큐와 비교한다. 상태 기계 복제라는 공통 원리와 개념의 대응, 기록을 보관하는 주체와 순서 보장 범위와 분할 처리 주체의 차이, 브로커 내부의 분할 처리를 정리하고, 이벤트로 DB를 동기화하는 설계를 점검할 질문을 모은다."
slug: "evs-message-queues"

section: "deep-dive"
category: "deep-dive/group-communication/extended-virtual-synchrony"
tags: [distributed-systems, extended-virtual-synchrony, kafka, rabbitmq, consensus]

# ── deep-dive 전용 필드 ──
doc_type: "technical-deep-dive"
milestone: ~
series: "Extended Virtual Synchrony"
series_order: 8

status: "wip"
difficulty: "advanced"
order: 8
toc: true
search: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [drafting, research, diagramming]
  model: ["claude-opus-5.5"]
  review: "reviewed"
---

# 8부 메시지 큐와 비교 {#part-8-message-queues}

이벤트 메시지로 DB 사이 데이터를 동기화해 본 개발자라면 EVS가 Kafka나 RabbitMQ 같은 메시지 큐와 닮았다고 느낄 수 있다. 둘은 실제로 같은 원리 위에 있지만, 문제를 푸는 층이 다르다. 이 부는 공통 원리, 핵심 차이, 브로커 내부의 분할 처리, 설계 점검 질문 순서로 정리한다.

## 공통 원리 {#shared-principle}

메시지 큐로 DB를 동기화하는 방식과 EVS는 모두 상태 기계 복제의 원리를 바탕으로 한다. 같은 상태에서 출발해 같은 명령을 같은 순서로 적용하면 같은 상태에 이른다는 원리다([1부](./01-background.md#state-machine-replication)). 아래 대응은 두 쪽 개념을 맞대어 본 논리적 추론이다.

| EVS | Kafka | RabbitMQ |
| --- | --- | --- |
| 합의 전달: 구성 안의 모든 메시지를 하나의 순서로 전달 | 파티션 안의 순서 | 큐 안의 FIFO 순서 |
| 안전 전달: 구성의 모든 멤버가 받은 뒤에 전달 | committed: ISR 전원이 로그에 반영한 메시지만 소비자에게 보인다 | quorum queue: 과반 복제본이 큐의 상태에 동의한다 |
| 구성: 멤버 목록과 식별자 | ISR 집합, 컨트롤러 쿼럼의 LeaderEpoch | Raft 멤버 |
| 주 컴포넌트 | KRaft 컨트롤러 쿼럼(Raft 과반) | Khepri와 quorum queue의 Raft 과반 |

Kafka에서 committed 메시지는 ISR(in-sync replica) 전원이 로그에 반영한 메시지이며, 소비자는 committed 메시지만 받는다([Kafka Replication](https://docs.confluent.io/kafka/design/replication.html)). Kafka의 메타데이터는 KRaft 모드에서 Raft 기반 컨트롤러 쿼럼이 관리한다([KRaft 모드](https://docs.redhat.com/en/documentation/red_hat_streams_for_apache_kafka/2.9/html/using_streams_for_apache_kafka_on_rhel_in_kraft_mode/assembly-kraft-mode-str)). RabbitMQ의 quorum queue는 Raft 합의 알고리즘을 기반으로 한 내구성 있는 복제 FIFO 큐다([Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues)).

## 핵심 차이 {#key-differences}

1. 기록을 보관하는 주체가 다르다. Kafka는 브로커가 파티션 로그를 디스크에 보관한다. 끊겼다 돌아온 소비자는 자기 오프셋부터 다시 읽어 빠진 메시지를 따라잡는다. EVS에는 브로커가 없다. 멤버끼리 멀티캐스트하며, 갈라진 동안 반대편에서 오간 메시지는 나중에 다시 받을 수 없다. 그래서 EVS는 이력이 불완전할 수 있다고 처음부터 명시하고, 병합 뒤 조정은 애플리케이션에 맡긴다.
2. 순서를 보장하는 범위가 다르다. EVS의 합의 전달은 구성 안의 모든 메시지를 하나의 순서로 세운다. Kafka는 [파티션 안에서만](https://developer.confluent.io/learn-kafka/architecture/guarantees/) 순서를 보장한다. 같은 엔터티의 이벤트를 같은 키로 보내 한 파티션에 모으는 관례가 여기서 나온다.
3. 멤버십과 분할을 감당하는 주체가 다르다. EVS는 구성 변경을 애플리케이션에 그대로 보여 준다. 메시지 큐는 브로커 클러스터가 이를 내부에서 처리하고 생산자와 소비자에게는 숨긴다. 문제가 사라진 것이 아니라 브로커 안으로 옮겨 간 것이다.

## 브로커 내부의 분할 처리 {#partition-handling-in-brokers}

- Kafka: unclean leader election은 ISR 밖의 복제본도 리더가 될 수 있게 허용하는 설정이다. 설계 문서는 이를 가용성과 일관성 사이의 트레이드오프로 설명한다. 허용하면 서비스는 계속되지만, committed 메시지를 모두 갖고 있다는 보장이 없는 로그가 기준이 된다([Kafka Replication](https://docs.confluent.io/kafka/design/replication.html)). 소수 쪽을 멈출지 계속 돌릴지라는 가상 동기성과 EVS의 갈림길이 브로커 안에서 다시 나타나는 셈이다. 이 해석은 논리적 추론이다.
- RabbitMQ: 4.2까지는 분할 처리 전략을 골라야 했다. pause-minority는 소수 쪽 노드를 멈춰 스플릿 브레인을 막는 방식으로, 가상 동기성의 주 컴포넌트 방식과 발상이 같다. autoheal은 이긴 파티션을 정하고 나머지 노드를 재시작한다. 양쪽이 계속 돌다가 진 쪽 기록을 버리는 방식이다([RabbitMQ 3.13 문서](https://www.rabbitmq.com/docs/3.13/partitions)). 4.3.0부터는 Mnesia를 걷어 내고 Raft 기반 Khepri만 남기면서 분할 처리 전략도 없앴다. 지금은 연결이 끊긴 쪽에서 quorum queue 전달이 멈춘다([RabbitMQ 분할 문서](https://www.rabbitmq.com/docs/partitions)). 브로커 내부 상태는 과반 기반의 주 컴포넌트 방식으로 정리되는 흐름으로 볼 수 있다. 이 해석도 논리적 추론이다.

7부의 Infinispan 분할 처리 전략도 같은 갈림길을 설정으로 드러낸다. `DENY_READ_WRITES`는 소수 쪽을 멈추는 쪽이고, `ALLOW_READ_WRITES`는 모든 쪽이 일하고 병합 때 충돌을 해결하는 쪽이다([7부](./07-implementations.md#jgroups-infinispan)).

## 이벤트 기반 동기화 점검 질문 {#event-sync-checklist}

EVS의 관점은 이벤트로 DB를 동기화하는 설계를 점검할 때 세 가지 질문으로 쓸 수 있다.

1. 순서는 어디까지 보장되는가. Kafka라면 파티션 단위이므로, 같은 순서가 필요한 이벤트는 같은 파티션 키를 써야 한다.
2. 소비자에게 보이는 메시지는 어느 복제본까지 받은 것인가. committed 여부와 복제 설정이 답이다.
3. 분할되면 브로커는 어느 쪽을 살리는가. 쿼럼 설정과 분할 처리 방식이 답이다.

## 8부 요점 {#part-8-takeaways}

- 메시지 큐와 EVS는 모두 상태 기계 복제의 원리를 따른다. 합의 전달은 파티션 순서에, 안전 전달은 committed 메시지에 대응한다.
- 차이는 층에 있다. 메시지 큐는 브로커가 기록을 보관하고 분할을 내부에서 처리한다. EVS는 기록을 멤버끼리 주고받고, 구성 변경을 애플리케이션에 그대로 보여 준다.
- 분할 때 소수 쪽을 멈출지 계속 돌릴지라는 갈림길은 브로커 안에서도 똑같이 나타난다.
