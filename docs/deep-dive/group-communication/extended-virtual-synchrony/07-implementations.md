---
title: "7부 실무 시스템에 남은 EVS"
date: 2026-11-26
lastmod: 2026-11-26
author: "Davi"
description: "EVS가 실무 시스템에 남긴 흔적을 추적한다. Totem 단일 링 프로토콜, Corosync의 CPG와 설정, Spread 툴킷, Galera Cluster, Proxmox VE의 pmxcfs와 쿼럼, JGroups와 Infinispan을 소스 코드와 공식 문서로 확인하며 대응시킨다."
slug: "evs-implementations"

section: "deep-dive"
category: "deep-dive/group-communication/extended-virtual-synchrony"
tags: [distributed-systems, group-communication, extended-virtual-synchrony, totem, corosync, proxmox, spread, galera, jgroups, quorum]

# ── deep-dive 전용 필드 ──
doc_type: "technical-deep-dive"
milestone: ~
series: "Extended Virtual Synchrony"
series_order: 7

status: "wip"
difficulty: "advanced"
order: 7
toc: true
search: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [drafting, research, diagramming]
  model: ["claude-opus-5.5"]
  review: "reviewed"
---

# 7부 실무 시스템에 남은 EVS {#part-7-implementations}

논문은 결론에서 이 알고리즘이 UC Santa Barbara의 Totem 프로토콜과 Hebrew University of Jerusalem의 Transis 시스템에서 동작한다고 밝힌다(원문 6절). 이 계보는 오늘날의 오픈 소스 그룹 통신 엔진으로 이어졌다. 이 부는 계보를 먼저 정리하고, Totem 단일 링 프로토콜에서 출발해 Corosync, Spread, Galera, Proxmox VE, JGroups와 Infinispan 순서로 EVS의 개념이 어디에 남아 있는지 확인한다. 각 시스템의 내용은 공식 문서와 소스 코드에서 확인했다.

## 계보 {#lineage}

| 시스템 | 출발점 | EVS와의 관계 | 출처 |
| --- | --- | --- | --- |
| Trans, Total | UC Santa Barbara, 1990 | 근거리 통신망의 브로드캐스트 위에서 신뢰성 있는 브로드캐스트(Trans)와 전순서(Total)를 제공한 프로토콜이다. 저자들은 이 경험을 Totem 설계의 바탕으로 삼았다 | [Melliar-Smith, Moser, Agrawala 1990](https://doi.org/10.1109/71.80121), 원문 1절 |
| Transis | Hebrew University of Jerusalem, 1992 | 분할 중에도 동작하는 그룹 통신 시스템이다. 논문 발표 당시 EVS 알고리즘이 동작하던 시스템 가운데 하나다 | [Transis, FTCS 1992](https://cris.huji.ac.il/en/publications/transis-a-communication-subsystem-for-high-availability/), 원문 6절 |
| Totem | UC Santa Barbara, 1993 | 논리적 토큰 링으로 순서와 멤버십을 정하는 프로토콜이다. EVS 알고리즘이 동작하던 다른 시스템이다 | [Totem 단일 링 프로토콜, TOCS 1995](https://doi.org/10.1145/210223.210224), 원문 6절 |
| Spread | Johns Hopkins University | Totem 링 프로토콜의 변형을 쓰는 그룹 통신 툴킷이다. 논문 공저자 Yair Amir가 참여했다 | [Babay, Amir 2016](https://sites.pitt.edu/~babay/pubs/cnds-2016-1.pdf), [Spread Overview](https://spread.org/SpreadOverview.html) |
| Corosync | 저작권 표기는 MontaVista Software(2005)와 Red Hat(2006년부터) | Totem 단일 링 프로토콜의 구현이다. 첫 판은 Yair Amir의 박사 논문을 바탕으로 했고, 지금 판은 Totem 단일 링 논문의 명세를 구현한다 | [totemsrp.c](https://github.com/corosync/corosync/blob/main/exec/totemsrp.c), [totem.h](https://github.com/corosync/corosync/blob/main/include/corosync/totem/totem.h) |
| Galera Cluster | MySQL과 MariaDB의 동기 복제 | 그룹 통신 계층 gcomm이 가상 동기성 수준의 서비스를 구현한다 | [Galera 아키텍처](https://mariadb.com/docs/galera-cluster/galera-architecture/introduction-to-galera-architecture) |
| Proxmox VE | 가상화 플랫폼 | 노드 사이의 그룹 통신에 Corosync를 쓴다 | [Cluster Manager](https://pve.proxmox.com/wiki/Cluster_Manager) |
| JGroups | Java 그룹 통신 라이브러리 | Totem 계보는 아니다. 뷰와 병합 뷰를 제공하고, FLUSH 프로토콜로 가상 동기성을 구현했다 | [JGroups 매뉴얼](https://github.com/belaban/JGroups/blob/master/doc/manual/api.adoc) |

## Totem 단일 링 프로토콜 {#totem-single-ring}

Totem 단일 링 프로토콜은 브로드캐스트 도메인의 프로세서들 위에 논리적 링을 세우고, 그 링을 도는 토큰의 순번으로 메시지의 전순서를 정한다. 프로세서 장애와 재시작, 네트워크 분할과 재병합 때의 재구성을 다루며, 확장 가상 동기성으로 메시지와 구성 변경을 시스템 전체에서 일관된 전순서로 애플리케이션에 전달한다. 효과적인 흐름 제어 덕분에 당시의 가장 좋은 전순서 프로토콜보다 훨씬 높은 순서 결정 속도를 냈다([Amir 외, TOCS 1995](https://doi.org/10.1145/210223.210224)).

<figure>
  <img src="./_embeds/img/07-implementations/totem_token_ring.svg" alt="프로세서 네 대가 논리적 링을 이루고 토큰이 차례로 돈다. 토큰을 받은 프로세서는 토큰의 seq 다음 번호를 붙여 메시지를 멀티캐스트하고, 빠진 메시지는 rtr 목록으로 재전송을 요청하며, aru로 모든 프로세서가 받은 지점을 판단한다" />
  <figcaption>Totem 단일 링의 토큰 순환. 필드 이름은 Corosync 소스의 토큰 구조체를 따랐다.</figcaption>
</figure>

동작은 토큰 하나에 모여 있다. 토큰을 받은 프로세서만 메시지를 멀티캐스트할 수 있고, 보낼 때 토큰이 가진 정보로 메시지에 순번을 붙인다. 그래서 메시지는 보내는 순간 순서가 정해진다. 토큰 하나가 순서 결정, 안정성 판단, 흐름 제어, 빠른 장애 감지를 모두 맡는다([Babay, Amir 2016](https://sites.pitt.edu/~babay/pubs/cnds-2016-1.pdf)). Corosync 소스의 토큰 구조체 `struct orf_token`에는 `seq`, `aru`, `aru_addr`, `rtr_list`, `fcc`, `backlog`, `ring_id` 같은 필드가 있다([totemsrp.c](https://github.com/corosync/corosync/blob/main/exec/totemsrp.c)).

| 필드 | 역할 |
| --- | --- |
| `seq` | 링에서 지금까지 브로드캐스트된 메시지의 가장 큰 순번. 메시지를 보낸 프로세서가 올린다 |
| `aru` | 모든 프로세서가 어느 순번까지 빠짐없이 받았는지 판단하는 값(all-received-up-to). 안전 전달은 이 값으로 링 전체가 메시지를 받았는지 확인한다 |
| `rtr_list` | 재전송 요청 목록. 빠진 메시지를 발견한 프로세서가 채우고, 그 메시지를 가진 프로세서가 다시 보낸다 |
| `fcc`, `backlog` | 흐름 제어에 쓰는 값 |
| `ring_id` | 현재 링, 곧 구성의 식별자 |

필드 역할은 Ring-based ordering protocols 논문과 Totem 단일 링 논문의 설명을 따랐다([Melliar-Smith, Moser, Agarwal 1991](https://www.academia.edu/52853004/Ring_based_ordering_protocols)). 메시지를 순번 순서대로 전달하면 합의 전달이고, aru로 링의 모든 프로세서가 받았다고 확인한 뒤 전달하면 안전 전달이다. 흐름 제어는 두 상수로 조절한다. Corosync 기준으로 `window_size`는 토큰 한 바퀴 동안 보낼 수 있는 최대 메시지 수(기본 50)이고, `max_messages`는 한 프로세서가 토큰을 한 번 받았을 때 보낼 수 있는 최대 메시지 수(기본 17)다([corosync.conf(5)](https://manpages.debian.org/trixie/corosync/corosync.conf.5.en.html)).

장애 감지도 토큰으로 한다. 토큰이 정해진 시간 안에 돌아오지 않으면 토큰을 잃었다고 판단하고 새 구성을 만들기 시작한다. Corosync의 멤버십 상태는 OPERATIONAL, GATHER, COMMIT, RECOVERY 네 가지다([totemsrp.c](https://github.com/corosync/corosync/blob/main/exec/totemsrp.c)). 평상시에는 OPERATIONAL 상태로 토큰을 돌린다. 토큰을 잃거나 consensus 제한 시간이 지나면 GATHER 상태로 들어가 새 멤버를 모으고, 대표 노드가 commit 토큰을 만들어 COMMIT 상태로 넘어간다. 이어 RECOVERY 상태를 거쳐 OPERATIONAL로 돌아올 때 새 링이 만들어졌다는 로그가 남는다. RECOVERY 상태가 논문의 복구 알고리즘 단계 3~5에 해당한다는 대응은 논리적 추론이다.

성능 면에서 Totem 링 프로토콜은 10Mbit 이더넷에서 약 75%의 네트워크 사용률을 냈고, Totem 링의 변형을 쓰는 Spread는 100Mbit 고속 이더넷에서 약 80%에 이르렀다([Babay, Amir 2016](https://sites.pitt.edu/~babay/pubs/cnds-2016-1.pdf)). 같은 보고서는 토큰을 더 일찍 넘기는 Accelerated Ring 프로토콜로 1Gbit 네트워크를 포화시키는 결과를 제시한다.

## Corosync에 남은 EVS의 흔적 {#corosync-evs-traces}

Corosync는 Proxmox VE 클러스터의 바탕이 되는 그룹 통신 엔진이다. 공식 문서와 소스 코드 곳곳에 EVS의 개념이 그대로 남아 있다.

<figure>
  <img src="./_embeds/img/07-implementations/corosync_evs_layers.svg" alt="Corosync의 계층. 맨 아래 knet 전송 위에 Totem 단일 링 프로토콜이 순서 결정과 멤버십을 맡고, 그 위 실행 엔진이 서비스 동기화를 거쳐 CPG, votequorum 같은 서비스를 제공하며, 맨 위에서 pmxcfs 같은 애플리케이션이 CPG를 쓴다. 구성이 바뀌면 전이 구성, 남은 메시지, 정규 구성 순서로 전달된다" />
  <figcaption>Corosync의 계층과 구성 변경 전달 순서. 논문의 계층 구조(원문 그림 7)와 맞대어 그렸다.</figcaption>
</figure>

### 문서와 소스 코드의 표현 {#corosync-docs-and-source}

- 실행 엔진(corosync executive)은 Totem 확장 가상 동기성 프로토콜을 쓴다. 그룹 메시지 API인 CPG(Closed Process Group)는 확장 가상 동기성을 보장하는 폐쇄 그룹 메시징 모델을 구현한다([corosync_overview(7)](https://manpages.debian.org/trixie/corosync/corosync_overview.7.en.html)).
- `totemsrp.c`의 머리 주석은 코드의 첫 판이 Yair Amir의 박사 논문 4장과 5장을 바탕으로 했고, 지금 판은 Totem 단일 링 논문([tocssrp95](https://corosync.github.io/corosync/doc/tocssrp95.ps.gz))이 정한 프로토콜을 구현한다고 밝힌다.
- `totem.h`는 구성 종류를 `TOTEM_CONFIGURATION_REGULAR`와 `TOTEM_CONFIGURATION_TRANSITIONAL` 두 값으로 정의한다. 논문의 정규 구성과 전이 구성이 그대로 자료형이 되었다. 링 식별자 `struct memb_ring_id`는 대표 노드(`rep`)와 순번(`seq`)으로 이루어진다([totem.h](https://github.com/corosync/corosync/blob/main/include/corosync/totem/totem.h)).
- `totemsrp.c`의 `memb_state_operational_enter()`는 새 링에 들어갈 때 전이 구성의 구성 변경을 먼저 알리고, 남은 메시지를 애플리케이션에 전달한 뒤, 정규 구성의 구성 변경을 알린다. 떠난 멤버 목록은 옛 멤버에서 전이 구성 멤버를 뺀 집합이고, 합류한 멤버 목록은 새 멤버에서 전이 구성 멤버를 뺀 집합이다. 이 순서는 논문 복구 알고리즘의 단계 6.c, 6.d, 6.e와 같은 흐름이며, 이 대응은 논리적 추론이다.

로그와 상태 출력의 링 식별자도 이 구조체에서 나온다. Corosync는 링 식별자를 `CS_PRI_RING_ID`라는 형식(`"%" PRIx32 ".%" PRIx64`)으로 찍는다([corotypes.h](https://github.com/corosync/corosync/blob/main/include/corosync/corotypes.h)). 대표 노드 ID와 순번을 16진수로 적고 마침표로 잇는 형식이다. `pvecm status`의 Ring ID `1.1a8`은 대표 노드가 1이고 순번이 0x1a8인 링이라는 뜻으로 읽힌다. 이 읽기는 형식 정의에서 끌어낸 논리적 추론이다. CPG man page도 링 식별자의 nodeid는 현재 Totem 리더이고 seq는 증가하는 번호라고 설명한다([cpg_model_initialize(3)](https://manpages.debian.org/trixie/libcpg-dev/cpg_model_initialize.3.en.html)).

### CPG가 애플리케이션에 보여 주는 정보 {#cpg-api}

CPG 애플리케이션은 두 콜백으로 구성 변경을 받는다([cpg_model_initialize(3)](https://manpages.debian.org/trixie/libcpg-dev/cpg_model_initialize.3.en.html)).

- `cpg_confchg_fn`: 그룹의 구성이 바뀌면 호출된다. 현재 멤버 목록, 떠난 멤버 목록, 합류한 멤버 목록을 받는다. 떠나거나 합류한 이유는 `CPG_REASON_JOIN`, `CPG_REASON_LEAVE`, `CPG_REASON_NODEDOWN`, `CPG_REASON_NODEUP`, `CPG_REASON_PROCDOWN` 가운데 하나다.
- `cpg_totem_confchg_fn`: Totem 멤버십이 바뀌면 호출되며 링 식별자를 받는다. 첫 구성 변경 때도 받으려면 `CPG_MODEL_V1_DELIVER_INITIAL_TOTEM_CONF` 플래그를 켠다.

메시지 전달 보장은 `cpg_mcast_joined`의 guarantee 인자로 고른다([cpg_mcast_joined(3)](https://manpages.debian.org/trixie/libcpg-dev/cpg_mcast_joined.3.en.html)).

| 값 | man page의 설명 | 구현 여부 |
| --- | --- | --- |
| `CPG_TYPE_UNORDERED` | 전달은 보장하되 순서는 없다 | 구현되지 않음 |
| `CPG_TYPE_FIFO` | 먼저 보낸 메시지를 먼저 전달한다 | `CPG_TYPE_AGREED`와 같음 |
| `CPG_TYPE_AGREED` | 모든 프로세스가 전달 순서에 합의한다 | 구현됨 |
| `CPG_TYPE_SAFE` | 순서 합의에 더해, 모든 프로세스가 메시지 사본을 가진 뒤에 전달한다 | 구현되지 않음 |

표가 보여 주듯 CPG 애플리케이션이 실제로 쓸 수 있는 보장은 합의 전달이다. 논문이 초점을 맞춘 안전 전달은 CPG 라이브러리에서 구현되지 않았다. man page에는 전이 구성을 따로 알리는 콜백도 없다. CPG 애플리케이션이 보는 구성 변경은 멤버, 떠난 멤버, 합류한 멤버 목록으로 정리된 결과이며, 전이 구성의 세부는 엔진 안에서 처리된다고 보는 것이 자연스럽다. 이 해석은 논리적 추론이다.

### 구성 변경 시점을 정하는 설정 {#corosync-timeouts}

[5부](./05-algorithm.md#termination)에서 본 종료 조건은 Corosync에서 시간 제한 설정으로 드러난다([corosync.conf(5)](https://manpages.debian.org/trixie/corosync/corosync.conf.5.en.html)).

| 설정 | 뜻 | 기본값 |
| --- | --- | --- |
| `token` | 토큰을 받지 못한 채 이 시간이 지나면 토큰을 잃었다고 판단한다. 현재 구성의 프로세서 장애를 감지하는 데 쓰는 시간이며, 새 구성을 만드는 데는 이 시간에 더해 약 50밀리초가 걸린다 | 3000밀리초 |
| `token_coefficient` | nodelist에 노드가 3개 이상일 때 실제 토큰 제한 시간을 계산하는 데 쓰는 값 | 650밀리초 |
| `token_retransmits_before_loss_const` | 새 구성을 만들기 전에 토큰 재전송을 시도하는 횟수 | 4회 |
| `join` | 멤버십 프로토콜에서 join 메시지를 기다리는 시간 | 50밀리초 |
| `consensus` | 합의가 이루어지기를 기다리는 시간. 지나면 멤버십 구성을 새로 시작한다. 최솟값은 `token`의 1.2배다 | 3600밀리초 |
| `merge` | 멀티캐스트 트래픽이 없을 때 분할 여부를 확인하기까지 기다리는 시간 | 200밀리초 |
| `fail_recv_const` | 받아야 할 메시지를 받지 못한 채 토큰이 이 횟수만큼 돌면 새 구성을 만든다 | 2500회 |

소스 코드의 로그 문구도 같은 흐름을 보여 준다([totemsrp.c](https://github.com/corosync/corosync/blob/main/exec/totemsrp.c)). 토큰 제한 시간이 지나면 "A processor failed, forming new configuration:"과 "token timed out (%ums), waiting %ums for consensus."가 남는다. GATHER 상태로 들어갈 때는 "entering GATHER state from %d(%s)."와 함께 "The token was lost in the OPERATIONAL state.", "The consensus timeout expired." 같은 이유가 붙는다. 새 링이 만들어지면 "A new membership (...) was formed. Members..." 줄이 남는다.

### 서비스 동기화와 votequorum 예외 {#corosync-sync-and-votequorum}

Totem이 새 링을 설치한 뒤 Corosync 실행 엔진은 서비스 동기화를 한 번 더 거친다. `sync.c`의 동기화는 서비스 목록을 모으는 단계(`SYNC_SERVICELIST_BUILD`), 각 서비스의 동기화 처리를 돌리는 단계(`SYNC_PROCESS`), 모든 멤버의 배리어 메시지를 기다리는 단계(`SYNC_BARRIER`)로 이루어진다. 모든 멤버가 배리어 메시지를 보내야 서비스가 활성화된다([sync.c](https://github.com/corosync/corosync/blob/main/exec/sync.c)). 동기화가 끝나면 "Completed service synchronization, ready to provide service."가 로그에 남는다([main.c](https://github.com/corosync/corosync/blob/main/exec/main.c)).

이 동기화 단계에서 예외가 하나 있다. votequorum은 동기화 단계 중에도 라이브러리와 통신할 수 있는 유일한 서비스다. 그 부작용으로 votequorum 서비스에서는 확장 가상 동기성이 깨지고, 동기화 중 보낸 메시지가 그 직전에 보낸 메시지보다 먼저 전달될 수 있다([votequorum_overview(3)](https://manpages.debian.org/trixie/libvotequorum-dev/votequorum_overview.3.en.html)). 같은 엔진 안에서도 서비스마다 보장 범위가 다를 수 있다는 뜻이다. 그러므로 쓰는 API의 man page에서 보장과 예외를 직접 확인해야 한다.

## Spread 툴킷 {#spread-toolkit}

Spread는 논문 공저자 Yair Amir가 참여한 그룹 통신 툴킷이다. 확장 가상 동기성 의미론 아래에서 프로세스 장애와 복구, 네트워크 분할과 병합을 다루고, 표준 가상 동기성도 지원한다([Spread 아키텍처 보고서](https://jhu-dsn.github.io/papers/cnds-2004-1.pdf), [Spread Overview](https://spread.org/SpreadOverview.html)). EVS의 개념이 API에 가장 그대로 드러난 시스템이다.

Spread가 정의하는 메시지 종류는 신뢰성과 순서 수준에 따라 여섯 가지다([Spread 4.0 메시지 종류](https://www.spread.org/docs/spread_docs_4/docs/message_types.html)). `UNRELIABLE_MESS`, `RELIABLE_MESS`, `FIFO_MESS`, `CAUSAL_MESS`, `AGREED_MESS`, `SAFE_MESS` 순서로 보장이 강해진다. 마지막 두 단계가 EVS의 합의 전달과 안전 전달에 대응한다. 문서는 SAFE 메시지를 어떤 애플리케이션 하나가 받으면, 기계나 프로그램이 멈추지 않는 한 그 그룹의 모든 애플리케이션도 받는다고 설명한다.

멤버십 메시지는 두 종류다. `REG_MEMB_MESS`는 정규 구성의 멤버십을, `TRANSITION_MESS`는 전이 구성의 시작을 알린다. `SP_receive(3)`는 TRANSITION 메시지를 받은 뒤부터 같은 그룹의 REG_MEMB 메시지 전까지 받는 메시지가 멤버십을 바꾸기 전에 메시지를 일관된 상태로 맞추는 정리 메시지라고 설명한다([SP_receive(3)](https://manpages.org/SP_receive/3)). 3부의 전이 구성이 API의 메시지 종류로 그대로 옮겨진 모습이다. Spread C API에는 멤버십 메시지에서 가상 동기성 집합(vs_set) 목록을 꺼내는 `SP_get_vs_sets_info` 함수도 있다([Spread 4.0 C API](https://www.spread.org/docs/spread_docs_4/docs/c_api.html)).

## Galera Cluster {#galera-cluster}

Galera Cluster의 그룹 통신 프레임워크 gcomm은 가상 동기성 수준의 서비스 품질(Quality of Service)을 구현한다. 여러 송신자의 메시지에 전순서를 매겨 전역 트랜잭션 ID(Global Transaction ID)를 만든다. 가상 동기성이 노드 사이의 처리 시점까지 맞추지는 않으므로, 그 차이를 1초 미만으로 유지하는 흐름 제어(flow control)를 따로 둔다([Galera 아키텍처](https://mariadb.com/docs/galera-cluster/galera-architecture/introduction-to-galera-architecture)).

Galera 설정에서는 구성 변경이 일어나는 시점을 정하는 값을 직접 볼 수 있다. `evs.suspect_timeout`(기본 5초)은 응답이 없는 노드를 장애로 의심하기까지의 시간이며, 모든 노드가 동의하면 그 노드를 클러스터에서 뺀다. `evs.install_timeout`(기본 7.5초)은 새 구성을 설치하는 메시지의 확인 응답을 기다리는 시간이다([wsrep_provider_options](https://mariadb.com/docs/galera-cluster/reference/wsrep-variable-details/wsrep_provider_options)). evs 접두어를 확장 가상 동기성의 약자로 읽는 것은 논리적 추론이며, 공식 문서는 이 약자를 풀어 적지 않는다.

주 컴포넌트 판단은 과반으로 한다. 과반 노드가 통신하는 쪽이 Primary Component가 되고, 나머지는 non-primary 상태가 되어 쿼리 처리를 멈추고 읽기 전용 safe mode에 들어간다([Galera 쿼럼](https://mariadb.com/docs/galera-cluster/high-availability/understanding-quorum-monitoring-and-recovery)).

## Proxmox VE {#proxmox-ve}

Proxmox VE는 신뢰성 있는 그룹 통신에 Corosync Cluster Engine을 쓰며, 그 위로 보낸 메시지는 모든 노드에 각자의 순서대로 신뢰성 있게 전달되어야 한다고 설명한다. Corosync 망에는 모든 노드 사이 지연 시간이 5ms 미만인 안정적인 네트워크를 요구한다([Cluster Manager](https://pve.proxmox.com/wiki/Cluster_Manager)).

### 관찰 지점 {#observing-in-proxmox-ve}

이 시리즈의 개념 대부분은 Proxmox VE 클러스터에서 직접 확인할 수 있다. 아래 대응은 공식 문서, 소스 코드, 실제 출력을 맞대어 본 논리적 추론이다.

| 문서의 개념 | Proxmox VE에서 보이는 모습 |
| --- | --- |
| 뷰, 구성의 멤버 목록 | `pvecm status`의 Membership information 표 |
| 구성 식별자 | `pvecm status`의 Ring ID(예: 1.1a8). 클러스터가 갈라지면 노드마다 다른 Ring ID가 보인다 |
| 구성 변경 | Corosync 로그의 "A new membership (1.9) was formed. Members joined: 1 2" 같은 줄 |
| 싱글턴 구성 | 노드가 시작하자마자 자기만 멤버인 구성을 만들고, 다른 노드와 병합하는 로그 |
| 서비스 동기화 완료 | "Completed service synchronization, ready to provide service." |
| 주 컴포넌트 | 쿼럼을 가진 쪽. 로그의 "This node is within the primary component and will provide service." |
| 블록 | 쿼럼을 잃은 노드의 "Activity blocked" 표시와 읽기 전용 모드. 로그의 "This node is within the non-primary component and will NOT provide any services." |

주 컴포넌트 관련 두 로그 문구는 Corosync 소스의 `quorum_api_set_quorum` 함수에 있다([vsf_quorum.c](https://github.com/corosync/corosync/blob/main/exec/vsf_quorum.c)).

### pmxcfs의 상태 동기화 {#pmxcfs-sync}

pmxcfs(Proxmox Cluster File System)는 클러스터 설정 파일을 담는 파일 시스템이다. Corosync로 모든 노드에 실시간 복제되고, 데이터는 디스크의 SQLite 데이터베이스에 저장하며 RAM에도 사본을 둔다. RAM 사용량 때문에 최대 크기는 128 MiB다. 노드가 쿼럼을 잃으면 읽기 전용이 된다([pmxcfs 문서](https://pve.proxmox.com/pve-docs/pmxcfs-plain.html)).

EVS가 "병합 뒤의 조정은 애플리케이션 몫"이라고 남겨 둔 일을 pmxcfs가 어떻게 하는지는 소스 코드에서 볼 수 있다. pmxcfs의 분산 상태 기계 `dfsm.c`는 CPG 위에서 동작하며, 메시지를 모두 `CPG_TYPE_AGREED`로 보낸다([dfsm.c](https://git.proxmox.com/?p=pve-cluster.git;a=blob;f=src/pmxcfs/dfsm.c;hb=HEAD)).

<figure>
  <img src="./_embeds/img/07-implementations/pmxcfs_sync_flow.svg" alt="pmxcfs의 동기화 흐름. CPG 구성 변경을 받으면 모든 멤버가 START_SYNC 모드로 들어가고, nodeid가 가장 낮은 노드가 SYNC_START를 보낸다. 각 노드가 STATE를 보내고, 모든 상태가 모이면 version이 가장 높은 노드를 리더로 고른다. 리더와 같은 인덱스를 가진 노드는 곧바로 SYNCED가 되고, 나머지는 UPDATE 모드에서 리더가 보낸 UPDATE를 적용한 뒤 UPDATE_COMPLETE를 받고 SYNCED가 된다" />
  <figcaption>pmxcfs의 동기화 흐름. dfsm.c와 dcdb.c의 모드, 메시지 이름을 따랐다.</figcaption>
</figure>

1. CPG 구성 변경을 받으면 멤버가 둘 이상일 때 모든 노드가 `DFSM_MODE_START_SYNC` 모드로 들어간다. 멤버 가운데 nodeid가 가장 낮은 노드가 `DFSM_MESSAGE_SYNC_START`를 보낸다. 멤버가 혼자면 곧바로 `DFSM_MODE_SYNCED`가 된다.
2. 각 노드는 자기 데이터베이스의 인덱스를 `DFSM_MESSAGE_STATE`로 보낸다.
3. 모든 상태가 모이면 "received all states"를 남기고 리더를 고른다. 리더는 `version`이 가장 높은 노드이고, 같으면 `mtime`이 늦은 노드다. 리더와 인덱스가 바이트 단위로 같은 노드는 동기화된 것으로 표시한다. 로그에는 "leader is %d/%d"와 "synced members: %s"가 남는다([dcdb.c](https://git.proxmox.com/?p=pve-cluster.git;a=blob;f=src/pmxcfs/dcdb.c;hb=HEAD)).
4. 리더는 자기 인덱스와 다른 항목만 골라 `DFSM_MESSAGE_UPDATE`로 보내고, 마지막에 `DFSM_MESSAGE_UPDATE_COMPLETE`를 보낸다. 데이터베이스 전체를 보내지는 않는다.
5. 동기화된 노드는 `DFSM_MODE_SYNCED`로 들어가 대기열의 메시지를 처리한다. 나머지 노드는 `DFSM_MODE_UPDATE`에서 갱신을 적용한 뒤 동기화된다.

EVS 관점에서 보면 구조가 분명하다. CPG는 합의 순서와 구성 변경 경계를 제공하고, 그 경계마다 pmxcfs가 애플리케이션 수준의 상태 전송을 수행한다. 쓰기는 쿼럼을 가진 쪽에서만 일어나므로, 가장 높은 version을 가진 사본은 직전 주 컴포넌트의 상태일 가능성이 높다. 두 해석 모두 논리적 추론이다.

### 쿼럼과 QDevice {#proxmox-quorum}

Proxmox VE의 쿼럼은 Corosync의 votequorum이 정한다. 노드마다 투표 수를 두고, 투표의 과반(50%+1)이 모였을 때만 클러스터 작업을 허용한다([votequorum_overview(3)](https://manpages.debian.org/trixie/libvotequorum-dev/votequorum_overview.3.en.html), [votequorum(5)](https://manpages.debian.org/trixie/corosync/votequorum.5.en.html)). 노드 수가 짝수인 클러스터를 위해 Proxmox VE는 Corosync QDevice를 지원하며, 2노드 클러스터에는 사용을 권장한다. QDevice는 Corosync와 달리 TCP/IP로 클러스터에 연결하고, 한 시점에 한 파티션에만 투표한다. 크기가 같은 두 파티션이 서로를 보지 못하면 노드 ID가 가장 낮은 노드가 있는 파티션에 투표한다. 노드 수가 홀수인 클러스터에는 QDevice 사용을 권하지 않는다([Cluster Manager](https://pve.proxmox.com/wiki/Cluster_Manager)).

## 주 컴포넌트를 정하는 계층 {#who-decides-the-primary}

EVS는 분할된 모든 컴포넌트가 메시지를 계속 전달하게 할 뿐이고, 어느 컴포넌트가 공유 상태를 바꿔도 되는지는 정하지 않는다. 논문은 이 결정을 별도의 주 컴포넌트 알고리즘에 맡긴다. 실무 시스템에서는 쿼럼이 이 역할을 한다. 갈라진 두 컴포넌트가 동시에 과반을 가질 수는 없으므로, 쿼럼은 양쪽이 각자 상태를 바꾸는 스플릿 브레인을 막는다.

| 모델·시스템 | 상태를 바꿔도 되는 컴포넌트 | 나머지 컴포넌트의 동작 | 출처 |
| --- | --- | --- | --- |
| 가상 동기성(Isis) | 주 파티션 하나 | 블록됨 | [원문](https://doi.org/10.1109/ICDCS.1994.302392) 4절 |
| 확장 가상 동기성 | 정하지 않음. 위 계층이 정함 | 메시지 전달을 계속하고, 각 메시지가 확정된 구성을 앎 | [원문](https://doi.org/10.1109/ICDCS.1994.302392) 1절 |
| Proxmox VE (Corosync votequorum) | 과반 투표를 가진 컴포넌트 | 클러스터가 읽기 전용 모드로 바뀜 | [votequorum_overview(3)](https://manpages.debian.org/trixie/libvotequorum-dev/votequorum_overview.3.en.html), [Cluster Manager](https://pve.proxmox.com/wiki/Cluster_Manager) |
| Galera Cluster | 과반 노드가 통신하는 Primary Component | non-primary 상태가 되어 쿼리를 멈추고 읽기 전용 safe mode에 들어감 | [Galera 쿼럼](https://mariadb.com/docs/galera-cluster/high-availability/understanding-quorum-monitoring-and-recovery) |
| etcd (Raft) | 과반 멤버가 모인 쪽 | 진행을 멈추지만 틀린 결과를 내지는 않음 | [etcd FAQ](https://etcd.io/docs/next/faq), [Raft](https://raft.github.io/) |

표를 놓고 보면 두 가지 대응이 보인다. 첫째, Corosync는 CPG로 확장 가상 동기성을 제공하고 votequorum이 그 위에서 주 컴포넌트를 정한다. 확장 가상 동기성과 주 컴포넌트 알고리즘을 나눈 논문의 구조와 같은 분업이다. 둘째, Raft는 처음부터 과반 쪽만 진행하는 합의 알고리즘이므로, 분할 중의 동작이 확장 가상 동기성보다 가상 동기성의 주 파티션 모델에 가깝다. 두 대응 모두 공식 문서의 서술을 대조한 논리적 추론이다.

votequorum은 단순 과반을 넘어서는 선택지도 제공한다([votequorum(5)](https://manpages.debian.org/trixie/corosync/votequorum.5.en.html)).

| 기능 | 동작 |
| --- | --- |
| `two_node` | 2노드 클러스터 운용을 켠다. 쿼럼을 인위적으로 1로 두며, 켜면 `wait_for_all`도 자동으로 켜진다 |
| `wait_for_all` | 클러스터가 처음 쿼럼을 얻으려면 모든 노드가 한 번은 함께 보여야 한다 |
| `last_man_standing` | 노드가 빠지고 `last_man_standing_window`(기본 10초)가 지나면 expected_votes와 쿼럼을 다시 계산한다. 8노드 예에서 세 노드가 빠지면 expected_votes와 쿼럼이 8과 5에서 5와 3으로 내려간다 |
| `auto_tie_breaker` | 클러스터가 절반씩 갈리면, 기본값으로 nodeid가 가장 낮은 노드가 있는 쪽이 쿼럼을 유지하고 나머지는 쿼럼을 잃는다 |

`last_man_standing`은 6부에서 본 동적 투표와 발상이 같다. 직전 구성을 기준으로 과반을 다시 계산해, 차례로 빠지는 장애를 견디는 주 컴포넌트를 이어 간다. `auto_tie_breaker`는 필터 규칙 3이 병합 순서를 정할 때처럼 결정적 규칙으로 대칭을 깬다. 두 대응은 논리적 추론이다.

과반 쿼럼은 주 컴포넌트 모델의 연속성 조건과도 맞닿는다. 전체 멤버 목록이 그대로라면 두 과반은 반드시 한 멤버 이상 겹치므로, 과반으로 고른 연이은 주 컴포넌트는 항상 공통 멤버를 갖는다. 이 정리 역시 논리적 추론이다.

실무 교훈도 여기서 나온다. 과반에 기대는 클러스터에서 노드 2대는 장애를 하나도 견디지 못한다. 한 대가 빠지면 남은 한 대는 절반일 뿐 과반이 아니기 때문이다. etcd FAQ의 표에서 멤버 2개의 장애 허용 수는 0이고, Galera 문서도 외부 투표 노드가 없는 2노드 클러스터는 장애를 견디지 못한다고 적는다. Proxmox VE가 2노드 클러스터에 QDevice를 권하는 이유도 같다. Kubernetes는 모든 클러스터 데이터를 etcd에 저장하므로([Kubernetes 문서](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)), etcd 멤버를 홀수로 두라는 권고도 같은 원리에서 나온다.

## JGroups와 Infinispan {#jgroups-infinispan}

JGroups는 Totem 계보 밖에서 같은 문제를 다룬 Java 그룹 통신 라이브러리다. 전신인 JavaGroups의 사용자 안내서는 가상 동기성을 근거로, 새 뷰를 설치하기 전에 현재 뷰에서 보낸 모든 메시지를 모든 멤버가 보아야 한다고 설명한다([JavaGroups 사용자 안내서](https://www.cs.cornell.edu/Info/Projects/JavaGroupsNew/userguide/html/user/node97.html)).

JGroups의 뷰(View)는 그룹의 현재 멤버 목록이다. 뷰 ID는 뷰를 만든 멤버의 주소와 순번으로 이루어지며, 뷰의 첫 멤버가 새 뷰를 내보내는 코디네이터(coordinator)다. 그룹의 모든 멤버는 같은 순서의 뷰를 본다. 네트워크 분할로 갈라진 하위 그룹이 다시 합쳐지면 애플리케이션은 일반 View 대신 MergeView를 받는다. MergeView는 병합된 뷰들의 목록을 함께 담으며, 애플리케이션은 연이어 오는 중복 MergeView도 처리할 수 있어야 한다([JGroups 매뉴얼](https://github.com/belaban/JGroups/blob/master/doc/manual/api.adoc)). 구성 식별자, 구성 변경, 병합 사실을 애플리케이션에 알린다는 점에서 EVS의 구성 변경 메시지와 같은 역할이다. 이 대응은 논리적 추론이다.

가상 동기성 자체는 FLUSH 프로토콜이 맡았다. FLUSH는 JGroups 2.4에서 도입되었고, 멤버들이 대기 중인 메시지를 모두 내보내게 하면서 새 메시지 송신을 막는다. 새 뷰 V2를 설치하기 전에 FLUSH를 거치면, 현재 뷰 V1에서 보낸 모든 메시지가 장애 없는 멤버들에게 V2가 아니라 V1 안에서 전달된다. 문서는 이것이 본질적으로 가상 동기성이라고 설명하고, 아무도 메시지를 보낼 수 없다는 뜻에서 stop-the-world 모델이라고도 부른다([JBoss 커뮤니티 문서](https://developer.jboss.org/docs/DOC-10887), [FLUSH 설계 문서](https://sources.debian.org/src/libjgroups-java/2.12.2.Final-6/doc/design/FLUSH.txt)). 이후 JGroups는 뷰를 설치하기 전에 모든 멤버가 같은 뷰에서 같은 메시지 집합을 보도록 메시지 교환 단계를 FLUSH에 더했다([JGRP-341](https://lists.jboss.org/archives/list/jboss-jira@lists.jboss.org/thread/3HU6LRYC75GM263JZJO5PFXPGR4UE4CS)). EVS 복구 알고리즘의 단계 5와 같은 목적이다. 이 대응은 논리적 추론이다. 최근 JGroups 개발 논의에서는 FLUSH가 맡던 기능을 애플리케이션 수준이나 다른 프로토콜로 옮기거나, Raft 기반 CP 시스템을 쓰라는 방향이 제시된다([jgroups-dev, 2024](https://groups.google.com/g/jgroups-dev/c/zSIsz2tSiQk)). 쓰는 판에서 FLUSH를 지원하는지는 그 판의 문서로 확인해야 한다.

JGroups 위의 데이터 그리드 Infinispan(Red Hat Data Grid)은 분할 처리를 캐시 설정으로 고르게 한다. 파티션에 노드 과반이 없거나, 어떤 세그먼트의 소유자를 모두 잃으면 그 파티션의 캐시는 DEGRADED 모드에 들어간다([Data Grid 8.3 문서](https://docs.redhat.com/en/documentation/red_hat_data_grid/8.3/html/configuring_data_grid_caches/partition-handling)).

| 분할 처리 전략 | 동작 | 가까운 모델 |
| --- | --- | --- |
| `DENY_READ_WRITES` | 세그먼트의 소유자를 모두 갖지 못한 파티션에서는 그 세그먼트의 읽기와 쓰기를 모두 거부한다 | 가상 동기성의 주 컴포넌트 방식 |
| `ALLOW_READS` | 키가 파티션에 있으면 읽기는 허용하고, 쓰기는 세그먼트의 소유자를 모두 가진 파티션에서만 허용한다 | 두 방식의 중간 |
| `ALLOW_READ_WRITES` | 파티션마다 데이터가 갈라지는 것을 허용하고, 병합할 때 충돌을 해결한다. Data Grid 8.3의 기본값이다 | 분할 중에도 모든 쪽이 일하는 EVS의 방향 |

가까운 모델 열은 논리적 추론이다. 병합 때의 충돌 해결은 병합 정책(merge policy)으로 정한다. `NONE`은 충돌을 해결하지 않는 기본값이고, `PREFERRED_ALWAYS`는 클러스터의 과반 노드에 있는 값을, `PREFERRED_NON_NULL`은 처음 찾은 null이 아닌 값을 쓰며, `REMOVE_ALL`은 충돌한 항목을 지운다. DEGRADED 모드의 파티션이 다시 합쳐질 때는 항상 사용 가능한 파티션에서 DEGRADED 파티션으로 상태를 전송한다(같은 문서). 분할이 일어난 뒤 감지되기 전까지는 소수 파티션에서 오래된 값을 읽을 수 있다는 경고도 있다([Data Grid 8.6 문서](https://docs.redhat.com/de/documentation/red_hat_data_grid/8.6/html/configuring_data_grid_caches/partition-handling)).

## 7부 요점 {#part-7-takeaways}

- EVS의 알고리즘은 Totem과 Transis에서 출발해 Corosync와 Spread로 이어졌다. Corosync 소스에는 정규 구성과 전이 구성이 자료형으로 남아 있고, 구성 변경은 전이 구성, 남은 메시지, 정규 구성 순서로 전달된다.
- Totem 단일 링은 토큰 하나로 순서 결정, 안정성 판단, 흐름 제어, 장애 감지를 모두 한다. 토큰 제한 시간과 consensus 시간이 구성 변경 시점을 정한다.
- CPG 라이브러리에서 실제로 쓸 수 있는 보장은 합의 전달이고, 안전 전달은 구현되지 않았다. votequorum 서비스에서는 동기화 단계 중 EVS가 깨진다. 보장의 범위는 API마다 man page로 확인해야 한다.
- Spread는 TRANSITION 메시지와 REG_MEMB 메시지로 전이 구성과 정규 구성을 API에 그대로 드러낸다.
- 주 컴포넌트 결정은 쿼럼 계층이 맡는다. Proxmox VE의 votequorum, Galera의 Primary Component, etcd의 Raft 과반이 그 역할이다. 병합 뒤 상태 조정은 pmxcfs의 동기화나 Infinispan의 병합 정책처럼 애플리케이션 계층이 설계한다.
