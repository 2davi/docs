---
title: "참고 자료"
date: 2026-11-26
lastmod: 2026-11-26
author: "Davi"
description: "확장 가상 동기성 시리즈가 근거로 삼은 자료를 모았다. 논문과 기술 보고서, Corosync와 Proxmox VE와 Galera Cluster, Kafka, RabbitMQ 등의 공식 문서, Corosync와 pve-cluster 소스 코드, 이 사이트의 관련 문서를 종류별로 정리한다."
slug: "evs-references"

section: "deep-dive"
category: "deep-dive/group-communication/extended-virtual-synchrony"
tags: [extended-virtual-synchrony]

# ── deep-dive 전용 필드 ──
doc_type: "technical-deep-dive"
milestone: ~
series: "Extended Virtual Synchrony"
series_order: 14

status: "wip"
difficulty: ~
order: 14
toc: true
search: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [drafting, research, diagramming]
  model: ["claude-opus-5.5"]
  review: "reviewed"
---

# 참고 자료 {#references}

아래 링크는 2026년 11월 25일과 26일에 접속해 내용을 확인했다. Corosync와 pve-cluster 소스는 각 저장소의 기본 브랜치를 기준으로 읽었다.

## 논문과 기술 보고서 {#papers}

- Moser, Amir, Melliar-Smith, Agarwal, "Extended Virtual Synchrony", Proceedings of the 14th International Conference on Distributed Computing Systems, IEEE, 1994, 56~65쪽. [doi:10.1109/ICDCS.1994.302392](https://doi.org/10.1109/ICDCS.1994.302392)
- Lamport, "Time, Clocks, and the Ordering of Events in a Distributed System", Communications of the ACM 21(7), 1978. [doi:10.1145/359545.359563](https://doi.org/10.1145/359545.359563)
- Schneider, "Implementing Fault-Tolerant Services Using the State Machine Approach: A Tutorial", ACM Computing Surveys 22(4), 1990. [doi:10.1145/98163.98167](https://doi.org/10.1145/98163.98167)
- Fischer, Lynch, Paterson, "Impossibility of Distributed Consensus with One Faulty Process", Journal of the ACM 32(2), 1985. [doi:10.1145/3149.214121](https://doi.org/10.1145/3149.214121)
- Birman, Joseph, "Exploiting Virtual Synchrony in Distributed Systems", Cornell University 기술 보고서 TR 87-811, 1987. [eCommons](https://hdl.handle.net/1813/6651)
- Birman, Schiper, Stephenson, "Lightweight Causal and Atomic Group Multicast", ACM Transactions on Computer Systems 9(3), 1991. [doi:10.1145/128738.128742](https://doi.org/10.1145/128738.128742)
- Birman, "A History of the Virtual Synchrony Replication Model", Replication: Theory and Practice, Springer, 2010. [PDF](https://ptolemy.berkeley.edu/projects/truststc/pubs/713/History%20of%20the%20Virtual%20Synchrony%20Replication%20Model%202010.pdf)
- Schiper, Sandoz, "Uniform Reliable Multicast in a Virtually Synchronous Environment", ICDCS 1993. [EPFL Infoscience](https://infoscience.epfl.ch/record/50195)
- Halpern, Moses, "Knowledge and Common Knowledge in a Distributed Environment", Journal of the ACM 37(3), 1990. [doi:10.1145/79147.79161](https://doi.org/10.1145/79147.79161)
- Gilbert, Lynch, "Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services", ACM SIGACT News 33(2), 2002. [doi:10.1145/564585.564601](https://doi.org/10.1145/564585.564601)
- Chockler, Keidar, Vitenberg, "Group Communication Specifications: A Comprehensive Study", ACM Computing Surveys 33(4), 2001. [doi:10.1145/503112.503113](https://doi.org/10.1145/503112.503113)
- Melliar-Smith, Moser, Agrawala, "Broadcast Protocols for Distributed Systems", IEEE TPDS 1(1), 1990. [doi:10.1109/71.80121](https://doi.org/10.1109/71.80121)
- Melliar-Smith, Moser, Agarwal, "Ring-Based Ordering Protocols", 1991. [Academia.edu](https://www.academia.edu/52853004/Ring_based_ordering_protocols)
- Amir, Moser, Melliar-Smith, Agarwal, Ciarfella, "The Totem Single-Ring Ordering and Membership Protocol", ACM TOCS 13(4), 1995. [doi:10.1145/210223.210224](https://doi.org/10.1145/210223.210224), [Corosync 문서 사본](https://corosync.github.io/corosync/doc/tocssrp95.ps.gz)
- Amir, "Replication Using Group Communication Over a Partitioned Network", 박사 논문, Hebrew University of Jerusalem, 1995. [Corosync 문서 사본](https://corosync.github.io/corosync/doc/Yair_phd.ps.gz)
- Amir, Danilov, Miskin-Amir, Schultz, Stanton, "The Spread Toolkit: Architecture and Performance", Johns Hopkins University 기술 보고서 CNDS-2004-1, 2004. [PDF](https://jhu-dsn.github.io/papers/cnds-2004-1.pdf)
- Babay, Amir, "Fast Total Ordering for Modern Data Centers", Johns Hopkins University 기술 보고서 CNDS-2016-1, 2016. [PDF](https://sites.pitt.edu/~babay/pubs/cnds-2016-1.pdf)
- Yeger Lotem, Keidar, Dolev, "Dynamic Voting for Consistent Primary Components", PODC 1997. [저자 페이지](https://people.csail.mit.edu/idish/Abstracts/podc97.html)
- Ingols, Keidar, "Availability Study of Dynamic Voting Algorithms", MIT LCS, 2000. [MIT DSpace](https://hdl.handle.net/1721.1/149301)
- Keidar, Khazan, "A Virtually Synchronous Group Multicast Algorithm for WANs: Formal Approach". [PDF](https://people.csail.mit.edu/idish/ftp/vs-sicomp.pdf)
- Ben-Or, "Another Advantage of Free Choice: Completely Asynchronous Agreement Protocols", PODC 1983. [doi:10.1145/800221.806707](https://doi.org/10.1145/800221.806707)
- Dwork, Lynch, Stockmeyer, "Consensus in the Presence of Partial Synchrony", Journal of the ACM 35(2), 1988. [doi:10.1145/42282.42283](https://doi.org/10.1145/42282.42283)

## 공식 문서 {#official-docs}

| 시스템 | 문서 |
| --- | --- |
| Corosync | [corosync_overview(7)](https://manpages.debian.org/trixie/corosync/corosync_overview.7.en.html), [corosync.conf(5)](https://manpages.debian.org/trixie/corosync/corosync.conf.5.en.html), [cpg_model_initialize(3)](https://manpages.debian.org/trixie/libcpg-dev/cpg_model_initialize.3.en.html), [cpg_mcast_joined(3)](https://manpages.debian.org/trixie/libcpg-dev/cpg_mcast_joined.3.en.html), [votequorum_overview(3)](https://manpages.debian.org/trixie/libvotequorum-dev/votequorum_overview.3.en.html), [votequorum(5)](https://manpages.debian.org/trixie/corosync/votequorum.5.en.html). Debian trixie의 corosync 3.1.9 기준 |
| Proxmox VE | [Cluster Manager](https://pve.proxmox.com/wiki/Cluster_Manager), [Proxmox Cluster File System](https://pve.proxmox.com/pve-docs/pmxcfs-plain.html) |
| Spread | [Spread Overview](https://spread.org/SpreadOverview.html), [Spread 4.0 메시지 종류](https://www.spread.org/docs/spread_docs_4/docs/message_types.html), [Spread 4.0 C API](https://www.spread.org/docs/spread_docs_4/docs/c_api.html), [SP_receive(3)](https://manpages.org/SP_receive/3) |
| Galera Cluster | [Introduction to Galera Architecture](https://mariadb.com/docs/galera-cluster/galera-architecture/introduction-to-galera-architecture), [Understanding Quorum, Monitoring, and Recovery](https://mariadb.com/docs/galera-cluster/high-availability/understanding-quorum-monitoring-and-recovery), [wsrep_provider_options](https://mariadb.com/docs/galera-cluster/reference/wsrep-variable-details/wsrep_provider_options) |
| JGroups | [JGroups 매뉴얼 API 장](https://github.com/belaban/JGroups/blob/master/doc/manual/api.adoc), [FLUSH 커뮤니티 문서](https://developer.jboss.org/docs/DOC-10887), [FLUSH 설계 문서](https://sources.debian.org/src/libjgroups-java/2.12.2.Final-6/doc/design/FLUSH.txt), [JavaGroups 사용자 안내서](https://www.cs.cornell.edu/Info/Projects/JavaGroupsNew/userguide/html/user/node97.html) |
| Infinispan (Red Hat Data Grid) | [Data Grid 8.3 분할 처리](https://docs.redhat.com/en/documentation/red_hat_data_grid/8.3/html/configuring_data_grid_caches/partition-handling), [Data Grid 8.6 분할 처리](https://docs.redhat.com/de/documentation/red_hat_data_grid/8.6/html/configuring_data_grid_caches/partition-handling) |
| Raft, etcd, Kubernetes | [Raft](https://raft.github.io/), [etcd FAQ](https://etcd.io/docs/next/faq), [Operating etcd clusters for Kubernetes](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/) |
| TCP | [RFC 9293](https://www.rfc-editor.org/rfc/rfc9293) |
| Kafka | [Kafka Replication](https://docs.confluent.io/kafka/design/replication.html), [Kafka 보장 범위 설명](https://developer.confluent.io/learn-kafka/architecture/guarantees/), [Streams for Apache Kafka 2.9의 KRaft 모드 문서](https://docs.redhat.com/en/documentation/red_hat_streams_for_apache_kafka/2.9/html/using_streams_for_apache_kafka_on_rhel_in_kraft_mode/assembly-kraft-mode-str) |
| RabbitMQ | [Clustering and Network Partitions](https://www.rabbitmq.com/docs/partitions), [같은 문서의 3.13판](https://www.rabbitmq.com/docs/3.13/partitions), [Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) |

## 소스 코드 {#source-code}

| 저장소 | 파일 | 확인한 내용 |
| --- | --- | --- |
| [corosync/corosync](https://github.com/corosync/corosync) | [include/corosync/totem/totem.h](https://github.com/corosync/corosync/blob/main/include/corosync/totem/totem.h) | 구성 종류 `TOTEM_CONFIGURATION_REGULAR`, `TOTEM_CONFIGURATION_TRANSITIONAL`, 링 식별자 구조체 |
| | [exec/totemsrp.c](https://github.com/corosync/corosync/blob/main/exec/totemsrp.c) | 코드의 출처 주석, 멤버십 상태, 토큰 구조체, 구성 변경 전달 순서, 로그 문구 |
| | [include/corosync/corotypes.h](https://github.com/corosync/corosync/blob/main/include/corosync/corotypes.h) | 링 식별자 출력 형식 `CS_PRI_RING_ID` |
| | [exec/sync.c](https://github.com/corosync/corosync/blob/main/exec/sync.c), [exec/main.c](https://github.com/corosync/corosync/blob/main/exec/main.c) | 서비스 동기화 단계와 완료 로그 |
| | [exec/vsf_quorum.c](https://github.com/corosync/corosync/blob/main/exec/vsf_quorum.c) | 주 컴포넌트 판정 로그 |
| [pve-cluster](https://git.proxmox.com/?p=pve-cluster.git) | [src/pmxcfs/dfsm.c](https://git.proxmox.com/?p=pve-cluster.git;a=blob;f=src/pmxcfs/dfsm.c;hb=HEAD), [src/pmxcfs/dcdb.c](https://git.proxmox.com/?p=pve-cluster.git;a=blob;f=src/pmxcfs/dcdb.c;hb=HEAD) | pmxcfs의 동기화 모드, 메시지 종류, 리더 선택 |

## 이 사이트의 관련 문서 {#related-docs}

- [네트워크 학습 Stage 5](../../../notes/linux/network/06-stage-5.md): Corosync Totem 프로토콜의 동작과 FLP 불가능성을 다룬 학습 노트
