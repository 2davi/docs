---
title: "부록 A 용어 정리"
date: 2026-11-26
lastmod: 2026-11-26
author: "Davi"
description: "확장 가상 동기성 시리즈에 나오는 용어를 모은 부록이다. 복제와 순서, 장애와 분할 같은 배경 개념, 가상 동기성과 EVS의 개념, Totem과 Corosync, Proxmox VE, Kafka, RabbitMQ 같은 실무 시스템 용어를 세 묶음의 짧은 정의로 정리한다."
slug: "evs-appendix-a-glossary"

section: "deep-dive"
category: "deep-dive/group-communication/extended-virtual-synchrony"
tags: [distributed-systems, group-communication, virtual-synchrony, extended-virtual-synchrony]

# ── deep-dive 전용 필드 ──
doc_type: "technical-deep-dive"
milestone: ~
series: "Extended Virtual Synchrony"
series_order: 10

status: "wip"
difficulty: ~
order: 10
toc: true
search: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [drafting, research, diagramming]
  model: ["claude-opus-5.5"]
  review: "reviewed"
---

# 부록 A 용어 정리 {#glossary}

본문에 나온 용어를 세 묶음으로 정리했다. 묶음 안에서는 본문에서 설명하는 순서로 적었다.

## 배경 개념 {#glossary-background}

| 용어 | 설명 |
| --- | --- |
| 복제(replication) | 같은 서비스나 데이터를 여러 서버에 두는 기법. 한 서버가 멈춰도 다른 서버가 서비스를 이어 간다 |
| 상태 기계 복제(state machine replication) | 모든 복제본이 같은 초기 상태에서 같은 명령을 같은 순서로 실행하게 하는 복제 기법. 서비스가 결정적이면 모든 복제본이 같은 상태에 이른다 |
| 결정적(deterministic) | 같은 상태에서 같은 명령을 실행하면 항상 같은 결과가 나오는 성질 |
| 그룹 통신(group communication) | 여러 프로세스가 같은 메시지를 정해진 순서로 받도록 돕는 통신 계층. 애플리케이션과 네트워크 사이에 놓인다 |
| 프로세스(process) | 그룹 통신에 참여하는 실행 단위 |
| 프로세스 그룹(process group) | 하나의 주소처럼 다루는 프로세스 집합 |
| 멀티캐스트(multicast) | 메시지 하나를 그룹의 모든 멤버에게 보내는 전송 방식. 보낸 프로세스 자신도 그 메시지를 받는다 |
| 수신(receipt) | 메시지가 네트워크를 거쳐 그룹 통신 계층에 도착하는 사건 |
| 전달(delivery) | 그룹 통신 계층이 메시지를 애플리케이션에 넘기는 사건. 앞서야 할 메시지가 모두 전달될 때까지 메시지는 버퍼에서 기다린다 |
| FIFO(First In, First Out) 순서 | 한 프로세스가 보낸 메시지를 보낸 순서대로 전달하는 순서 보장 |
| 인과 순서(causal order) | 어떤 메시지를 본 뒤에 보낸 메시지를 그 메시지보다 뒤에 전달하는 순서 보장. FIFO 순서를 포함한다 |
| 전순서(total order) | 모든 메시지 쌍의 앞뒤를 모든 수신자에게 같게 맞추는 순서 보장 |
| 인과 관계(happened-before) | Lamport가 정의한 사건 사이의 앞뒤 관계. 같은 프로세스 안의 사건 순서에, 메시지 송신이 그 메시지의 수신보다 앞선다는 규칙을 이어 붙여 얻는다 |
| 추이적 폐포(transitive closure) | 관계를 거듭 이어 붙여 얻는 가장 작은 추이적 관계. $A$가 $B$보다 앞서고 $B$가 $C$보다 앞서면 $A$가 $C$보다 앞선다는 관계까지 포함한다 |
| 부분 순서(partial order) | 모든 쌍의 앞뒤가 정해지지는 않는 순서 관계. 서로 영향을 주고받지 않은 두 사건은 앞뒤가 없다 |
| 논리 시간(logical time) | 인과적으로 앞선 사건이 더 작은 값을 받도록 사건마다 붙이는 번호. 벽시계 시각과는 관계가 없다 |
| fail-stop | 프로세스가 잘못된 동작 없이 그냥 멈추는 장애 모델 |
| 누락 장애(omission fault) | 메시지가 전송 도중 사라지는 장애 |
| 안정 저장소(stable storage) | 장애가 나도 내용이 남는 저장 공간. 디스크가 대표적이다 |
| 네트워크 분할(network partition) | 프로세스는 살아 있지만 통신 경로가 끊겨 서로 닿지 않는 묶음으로 나뉜 상태 |
| 컴포넌트(component) | 네트워크 분할로 나뉜 프로세스 집합. 안에서는 서로 통신할 수 있지만 다른 컴포넌트의 프로세스와는 통신할 수 없다 |
| 재병합(remerging) | 갈라졌던 컴포넌트가 다시 연결되는 사건. 갈라진 동안 쌓인 기록을 하나로 맞춰야 한다 |
| 스플릿 브레인(split-brain) | 갈라진 양쪽이 서로 자기가 살아남은 쪽이라고 믿고 같은 데이터를 각자 바꾼 상태. 다시 연결되면 서로 다른 두 기록이 남는다 |
| 쿼럼(quorum) | 분산 시스템에서 작업을 수행하려면 얻어야 하는 최소 투표 수. 과반으로 정하면 갈라진 두 컴포넌트가 동시에 쿼럼을 가질 수 없다 |
| 멤버십 서비스(membership service) | 장애와 복구, 분할과 병합을 감지해 현재 멤버 목록을 정하는 구성 요소. 정한 목록은 모든 멤버에게 알린다 |
| 뷰(view) | 멤버십 서비스가 통보한 현재 멤버 목록. 가상 동기성에서 쓰는 용어다 |
| 뷰 변경(view change) | 프로세스가 새 뷰를 받아들이는 사건. 멤버가 빠지거나 들어오면 일어난다 |

## 가상 동기성과 EVS 개념 {#glossary-vs-evs}

| 용어 | 설명 |
| --- | --- |
| 가상 동기성(virtual synchrony, VS) | 메시지 전달과 뷰 변경이 모든 프로세스에서 같은 논리 시간에 일어난 것처럼 보이게 하는 그룹 통신 모델. 분할되면 주 컴포넌트 하나만 작업을 계속한다 |
| 비동기 시스템(asynchronous system) | 메시지 지연과 처리 속도에 상한이 없는 시스템 모델. 메시지가 언제 도착할지 미리 알 수 없다 |
| 이력(history) | 프로세스들이 겪은 사건을 모은 기록 |
| 완전한 이력(complete history) | 가상 동기성 모델의 조건 C1~C3을 만족하는 이력. 원인이 빠진 결과가 없고, 보낸 메시지마다 전달이 있으며, 같은 뷰의 멤버가 같은 메시지를 전달한다 |
| 적법한 이력(legal history) | 완전한 이력 가운데 조건 L1~L5를 만족하는 이력. 사건에 논리 시간을 모순 없이 붙일 수 있고, 뷰 변경과 $abcast$ 메시지 전달이 모든 프로세스에서 같은 논리 시간을 받는다 |
| 이력 확장(extend) | 장애로 끊긴 이력에 빠진 전달 사건과 뷰 사건을 덧붙이는 규칙. 장애 프로세스의 빠진 사건은 stop 사건 바로 앞에 넣는다 |
| 허용 가능한 실행(acceptable execution) | 확장한 이력 가운데 올바르고 적법한 이력이 있는 시스템 실행 |
| 균일 멀티캐스트(uniform multicast) | 어떤 프로세스가 한 뷰에서 전달하면, 그 프로세스가 이후 장애를 겪어도 모든 프로세스가 같은 뷰에서 전달하는 멀티캐스트 |
| 주 컴포넌트(primary component) | 분할 중에 공유 상태를 바꿀 수 있는 컴포넌트. 한 시점에 많아야 하나이며, Birman의 용어로는 주 파티션(primary partition)이다 |
| 블록(block) | 프로세스가 살아 있지만 그룹 작업을 멈춘 상태. 새 메시지를 받지 않고 주 컴포넌트에 다시 합류할 때까지 기다린다 |
| 확장 가상 동기성(extended virtual synchrony, EVS) | 분할과 재병합, 장애 뒤 복구가 있어도 모든 프로세스가 모순 없는 메시지 기록을 갖게 하는 그룹 통신 모델. 분할 중에도 모든 컴포넌트가 계속 동작하며, 각 메시지가 어느 구성에서 전달되었는지 애플리케이션에 알린다 |
| 구성(configuration) | 멤버 목록에 고유 식별자를 붙인 단위. 가상 동기성의 뷰에 해당하며, 같은 멤버 목록이 다시 나타나도 식별자로 구별한다 |
| 구성 변경 메시지(configuration change message) | 구성이 바뀌었음을 애플리케이션에 알리는 메시지. 일반 메시지와 같은 흐름 안에 끼어 전달된다 |
| 싱글턴 구성(singleton configuration) | 자기 혼자만 멤버인 구성. 막 복구된 프로세스가 가장 먼저 설치한다 |
| 정규 구성(regular configuration) | 새 메시지를 보내고 전달하는 평소의 구성 |
| 전이 구성(transitional configuration) | 직전 정규 구성에서 전달하지 못하고 남은 메시지를 정리하는 짧은 구성. 새 메시지는 보낼 수 없다 |
| 확인 응답(acknowledgment) | 메시지를 받았고 장애가 없는 한 전달하겠다는 표시. 안전 전달과 의무 집합을 판단하는 근거가 된다 |
| 인과 전달(causal delivery) | 같은 구성 안에서 인과적으로 앞선 메시지를 먼저 전달하는 서비스 단계. Isis의 $cbcast$에 대응한다 |
| 합의 전달(agreed delivery) | 컴포넌트 안의 모든 프로세스가 같은 전순서로 메시지를 전달하는 서비스 단계. Isis의 $abcast$에 대응한다 |
| 안전 전달(safe delivery) | 다른 모든 멤버에게서 확인 응답을 받은 뒤에야 전달하는 서비스 단계. 한 프로세스가 전달하면 같은 구성의 다른 프로세스도 장애가 없는 한 전달한다 |
| 명세(specification) | 구현이 반드시 지켜야 할 동작을 빈틈없이 정한 규칙 집합. 논문은 EVS를 명세 1~7로 정의한다 |
| 선행 관계(precedes relation) | 명세에서 사건의 앞뒤를 정하는 부분 순서. 기호 $\rightarrow$로 쓴다 |
| $ord$ 함수 | 사건을 자연수에 대응시켜 논리 시간의 전순서를 정하는 함수. 같은 구성 변경과 같은 메시지의 전달은 같은 값을 받으므로 일대일 함수가 아니다 |
| 복구 알고리즘(recovery algorithm) | 멤버십 알고리즘이 새 구성을 제안할 때 각 프로세스가 실행하는 절차. 남은 메시지를 정리하고 전이 구성을 거쳐 새 정규 구성을 설치한다 |
| 원자적 동작(atomic action) | 전부 수행되거나 전혀 수행되지 않는 동작. 복구 알고리즘의 단계 6이 이 방식으로 수행된다 |
| 의무 집합(obligation set) | 프로세스 $p$가 의무를 지는 프로세스의 집합. $p$의 확인 응답 덕분에 다른 프로세스가 $q$의 메시지를 안전 메시지로 전달할 수 있게 되었다면 $p$는 $q$에 의무를 진다 |
| 유일성(uniqueness) | 주 컴포넌트들의 이력이 선행 관계로 전순서를 이루는 성질. 주 컴포넌트는 한 시점에 많아야 하나다 |
| 연속성(continuity) | 연이은 두 주 컴포넌트에 두 구성 모두의 멤버인 프로세스가 적어도 하나 있는 성질 |
| 주 컴포넌트 알고리즘(primary component algorithm) | 새 구성이 주 컴포넌트인지 표시해 애플리케이션에 넘기는 알고리즘. EVS는 이 결정을 스스로 하지 않고 이 알고리즘에 맡긴다 |
| 동적 투표(dynamic voting) | 직전 주 컴포넌트의 과반이 연결되어 있으면 그 묶음을 새 주 컴포넌트로 고르는 주 컴포넌트 결정 방식 |
| 가상 동기성 필터(virtual synchrony filter) | EVS가 만든 실행을 가상 동기성 모델이 허용하는 실행으로 바꾸는 계층. 각 프로세스가 로컬로 실행한다 |
| 공통 지식(common knowledge) | 모두가 어떤 사실을 알고, 모두가 안다는 사실을 모두가 알며, 이 관계가 끝없이 이어지는 상태. 메시지가 사라질 수 있는 시스템에서는 얻을 수 없다 |
| FLP 불가능성(FLP impossibility) | 비동기 시스템에서는 장애 프로세스가 하나만 있어도 합의 문제를 푸는 모든 결정적 프로토콜에 끝나지 않을 가능성이 있다는 결과. Fischer, Lynch, Paterson이 1985년에 증명했다 |

## 실무 시스템 용어 {#glossary-systems}

| 용어 | 설명 |
| --- | --- |
| Totem 단일 링 프로토콜(Totem single-ring protocol) | 브로드캐스트 도메인의 프로세서들 위에 논리적 링을 세우고, 링을 도는 토큰의 순번으로 메시지 전순서를 정하는 프로토콜. EVS 알고리즘이 처음 동작한 시스템 가운데 하나다 |
| 토큰(token) | Totem 링을 차례로 도는 제어 메시지. 순번, 수신 확인 지점, 재전송 요청, 흐름 제어 정보를 담는다 |
| aru(all-received-up-to) | 링의 모든 프로세서가 어느 순번까지 빠짐없이 받았는지 판단하는 토큰 필드. 안전 전달의 근거가 된다 |
| Ring ID | Corosync가 링, 곧 구성마다 붙이는 식별자. 대표 노드 ID와 순번을 16진수로 적고 마침표로 잇는다 |
| CPG(Closed Process Group) | Corosync의 그룹 메시지 API. 확장 가상 동기성을 보장하는 폐쇄 그룹 메시징 모델을 구현하며, 라이브러리가 구현한 전달 보장은 합의 전달이다 |
| votequorum | Corosync의 쿼럼 서비스. 노드마다 투표 수를 두고 과반이 모였을 때만 클러스터 작업을 허용한다 |
| QDevice | Proxmox VE 클러스터에 표를 하나 더해 주는 외부 투표 장치. 노드 수가 짝수인 클러스터에서 쓰며, 크기가 같은 두 파티션이 서로를 보지 못하면 노드 ID가 가장 낮은 노드가 있는 파티션에 표를 준다 |
| pmxcfs(Proxmox Cluster File System) | Proxmox VE의 클러스터 설정을 담는 파일 시스템. Corosync로 모든 노드에 실시간 복제하며, 쿼럼을 잃은 노드에서는 읽기 전용이 된다 |
| TRANSITION_MESS | Spread가 전이 구성의 시작을 알리는 멤버십 메시지 종류. 다음 REG_MEMB_MESS 전까지 받는 메시지는 멤버십을 바꾸기 전의 정리 메시지다 |
| MergeView | 갈라졌던 하위 그룹이 다시 합쳐질 때 JGroups가 애플리케이션에 주는 뷰. 병합된 뷰들의 목록을 함께 담는다 |
| FLUSH | 새 뷰를 설치하기 전에 현재 뷰의 메시지를 모두 현재 뷰 안에서 전달하게 하는 JGroups 프로토콜. 가상 동기성을 구현한다 |
| DEGRADED 모드 | Infinispan(Red Hat Data Grid)에서 노드 과반이 없거나 세그먼트의 소유자를 모두 잃은 파티션의 캐시가 들어가는 상태. 분할 처리 전략에 따라 읽기와 쓰기를 제한한다 |
| 병합 정책(merge policy) | Infinispan에서 분할이 끝난 뒤 갈라진 값의 충돌을 해결하는 규칙 |
| ISR(in-sync replica) | 리더와 동기화 상태를 유지하는 Kafka 복제본 집합. ISR 전원이 로그에 반영한 메시지가 committed 메시지다 |
| committed 메시지 | ISR 전원이 로그에 반영한 Kafka 메시지. 소비자는 committed 메시지만 받는다 |
| unclean leader election | ISR 밖의 복제본도 리더가 될 수 있게 허용하는 Kafka 설정. 서비스는 계속되지만 committed 메시지를 잃을 수 있다 |
| KRaft | Kafka 메타데이터를 Raft 기반 컨트롤러 쿼럼이 관리하는 운영 모드 |
| Raft | 과반 멤버의 동의로 로그 순서를 정하는 합의 알고리즘. etcd, KRaft, RabbitMQ quorum queue가 이 알고리즘을 쓴다 |
| quorum queue | Raft 합의 알고리즘을 기반으로 한 RabbitMQ의 복제 FIFO 큐 |
| Khepri | RabbitMQ가 메타데이터를 저장하는 Raft 기반 저장소. 4.3.0부터는 Mnesia를 대신하는 유일한 메타데이터 저장소다 |
