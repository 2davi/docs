---
title: "9부 한계와 설계 지침"
date: 2026-11-26
lastmod: 2026-11-26
author: "Davi"
description: "EVS의 보장이 끝나는 지점과 설계 지침을 정리한다. 병합 뒤 상태 조정, 주 컴포넌트가 없는 분할, 복구의 종료 조건, 안전 전달의 지연 같은 주의점과 CAP 정리로 본 두 모델의 선택을 짚고, 복제 시스템을 설계할 때 확인할 점검 목록과 더 읽을 논문과 보고서를 모은다."
slug: "evs-limits-and-design"

section: "deep-dive"
category: "deep-dive/group-communication/extended-virtual-synchrony"
tags: [distributed-systems, extended-virtual-synchrony, split-brain, consensus, quorum]

# ── deep-dive 전용 필드 ──
doc_type: "technical-deep-dive"
milestone: ~
series: "Extended Virtual Synchrony"
series_order: 9

status: "wip"
difficulty: "advanced"
order: 9
toc: true
search: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [drafting, research, diagramming]
  model: ["claude-opus-5.5"]
  review: "reviewed"
---

# 9부 한계와 설계 지침 {#part-9-limits}

EVS는 무엇이 확실한지를 정확히 알려 주는 계층이다. 그 정보로 무엇을 할지는 위 계층과 애플리케이션의 몫이고, 보장이 성립하는 범위에도 조건이 붙는다. 이 부는 한계와 주의점을 정리하고, 분할 상황의 선택을 CAP 정리와 나란히 놓은 뒤, 설계할 때 점검할 질문으로 마무리한다.

## 한계와 주의점 {#limitations-and-caveats}

| 주의점 | 내용 | 근거 |
| --- | --- | --- |
| 병합 뒤의 상태 조정 | 분할된 컴포넌트는 서로 다른 메시지를 처리할 수 있다. 분할 중 어떤 처리가 적절한지는 애플리케이션이 정한다. 병합 뒤 갈라진 기록을 합치는 방법도 애플리케이션이 설계해야 한다는 것은 논리적 추론에 따른 결론이다 | [원문](https://doi.org/10.1109/ICDCS.1994.302392) 1절 |
| 주 컴포넌트가 없는 분할 | 주 컴포넌트의 이력을 유지하는 알고리즘은 가상 동기성에서도 EVS에서도 블록될 수 있다. Galera에서 4노드 클러스터가 2대 2로 갈리면 어느 쪽도 과반이 아니어서 양쪽 모두 non-primary 상태가 된다 | [원문](https://doi.org/10.1109/ICDCS.1994.302392) 5.2절, [Galera 쿼럼](https://mariadb.com/docs/galera-cluster/high-availability/understanding-quorum-monitoring-and-recovery) |
| 복구 알고리즘의 종료 조건 | 복구 알고리즘은 멤버십 알고리즘이 끝나야 끝난다. 제안한 정규 구성이 제한 시간 안에 설치되지 않으면 멤버를 줄이는 멤버십 알고리즘이어야 결국 종료한다 | [원문](https://doi.org/10.1109/ICDCS.1994.302392) 3.2절 |
| 구성 경계에서 끊기는 인과 관계 | 인과 관계는 한 구성 안에서만 성립하고 멤버십 변경과 함께 끝난다. 구성 변경을 넘어서도 순서 의존이 필요하면 애플리케이션이 의존 정보를 메시지에 직접 실어야 한다(논리적 추론) | [원문](https://doi.org/10.1109/ICDCS.1994.302392) 2.1절 |
| 공통 지식의 불가능성 | 구성의 모든 멤버가 전달하지 않으면 아무도 전달하지 않는다는 속성은 완벽하게 달성할 수 없다. 두 모델 모두 근사할 뿐이다 | [원문](https://doi.org/10.1109/ICDCS.1994.302392) 5.3절, [Halpern, Moses 1990](https://doi.org/10.1145/79147.79161) |
| 안전 전달의 지연 | 모든 멤버의 확인 응답을 기다리므로 가장 느린 멤버가 지연을 정한다(논리적 추론). Proxmox VE 문서도 Corosync가 지연 시간의 흔들림(jitter)에 민감하다고 경고한다 | [Cluster Manager](https://pve.proxmox.com/wiki/Cluster_Manager) |
| 구현마다 다른 보장 범위 | Corosync CPG 라이브러리는 합의 전달만 구현하고 안전 전달은 구현하지 않았다. votequorum은 동기화 단계 중에도 라이브러리와 통신할 수 있는 유일한 서비스이며, 그 부작용으로 이 서비스에서는 확장 가상 동기성이 깨진다 | [cpg_mcast_joined(3)](https://manpages.debian.org/trixie/libcpg-dev/cpg_mcast_joined.3.en.html), [votequorum_overview(3)](https://manpages.debian.org/trixie/libvotequorum-dev/votequorum_overview.3.en.html) |

종료 조건은 분산 시스템의 고전적 결과와 이어진다. 메시지 지연에 상한이 없는 비동기 시스템에서는 장애 프로세스가 하나만 있어도, 합의 문제를 푸는 모든 결정적 프로토콜에 끝나지 않을 가능성이 있다. 세 저자의 머리글자를 따 FLP 불가능성(FLP impossibility)이라 부르는 결과다([Fischer, Lynch, Paterson 1985](https://doi.org/10.1145/3149.214121)). 같은 내용을 [네트워크 학습 Stage 5](../../../notes/linux/network/06-stage-5.md#flp-impossibility)에서도 다뤘다. Corosync의 `token`과 `consensus`, Galera의 `evs.suspect_timeout` 같은 제한 시간으로 장애를 의심하고 멤버십 결정을 끝내는 것은 이 한계를 피해 가는 장치로 볼 수 있다. 이 연결은 논리적 추론에 따른 설명이다.

마지막 행은 문서를 읽는 습관으로 이어진다. 같은 엔진 안에서도 API와 서비스마다 보장 범위가 다를 수 있다. 그러므로 쓰는 API의 man page에서 보장과 예외를 직접 확인해야 한다.

## 분할과 CAP 정리 {#cap-perspective}

Gilbert와 Lynch는 비동기 네트워크에서 일관성(consistency), 가용성(availability), 분할 내성(partition tolerance)을 동시에 보장하는 서비스는 만들 수 없음을 증명했다([Gilbert, Lynch 2002](https://doi.org/10.1145/564585.564601)). 분할이 일어나면 일관성과 가용성 가운데 하나를 포기해야 한다는 뜻이다.

이 관점으로 보면 두 모델의 차이가 한 문장으로 정리된다. 가상 동기성은 주 컴포넌트 밖의 프로세스를 블록해 일관성을 지키고, 그만큼 가용성을 내준다. EVS는 그 선택을 모델 안에서 하지 않는다. 모든 컴포넌트가 계속 메시지를 전달하게 두고, 각 메시지가 확정된 구성을 알려 주어 애플리케이션이 작업마다 선택하게 한다. 논문의 항공 예약 시스템은 초과 예약의 위험을 감수하고 가용성을 고른 예이고, ATM은 작은 로컬 데이터베이스로 인출을 승인하되 거래 반영을 재연결 뒤로 미루는 절충이다. 실무에서는 같은 선택이 쿼럼 설정과 분할 처리 전략의 형태로 드러난다. Infinispan의 `DENY_READ_WRITES`와 `ALLOW_READ_WRITES`가 두 끝이다([7부](./07-implementations.md#jgroups-infinispan)). 이 대응은 논리적 추론이다.

## 설계 점검 목록 {#design-checklist}

EVS와 비슷한 보장을 주는 계층 위에서 복제 시스템을 설계할 때는 다음 질문을 차례로 확인한다. 앞 부의 내용을 설계 질문으로 옮긴 정리다.

1. 분할 중 각 컴포넌트가 할 수 있는 작업과 할 수 없는 작업을 정했는가. 원문 1절의 항공 예약, ATM, 레이더 예처럼 작업마다 답이 다를 수 있다.
2. 주 컴포넌트를 어떻게 정하는가. 과반 규칙, 동점일 때의 결정 규칙, 2노드 클러스터의 처리를 정해야 한다(7부의 votequorum과 QDevice).
3. 쓰는 API가 어떤 전달 보장을 실제로 구현하는가. 문서에 적힌 보장 종류와 구현된 보장 종류를 구분해서 확인한다(7부의 CPG 보장 표).
4. 구성 변경을 넘는 의존성이 있는가. 있다면 의존 정보를 메시지에 직접 실어야 한다.
5. 병합 뒤 상태를 어떻게 맞추는가. 기준 사본을 고르는 규칙, 충돌 해결 정책, 상태 전송 방식을 정한다(7부의 pmxcfs 동기화와 Infinispan 병합 정책).
6. 장애 감지 시간 제한이 네트워크의 지연과 흔들림에 맞는가. 너무 짧으면 불필요한 구성 변경이 잦고, 너무 길면 장애 대응이 늦다(7부의 Corosync 설정).
7. 복구한 노드는 같은 식별자로 돌아오는가. 돌아온다면 디스크에 남은 장애 전 기록을 새 구성의 기록과 어떻게 맞출지 정한다(3부의 같은 식별자로 돌아오는 복구).

## 더 읽을거리 {#further-reading}

- Chockler, Keidar, Vitenberg, "Group Communication Specifications: A Comprehensive Study", ACM Computing Surveys 33(4), 2001. 그룹 통신 명세를 체계적으로 비교한 연구다. [doi:10.1145/503112.503113](https://doi.org/10.1145/503112.503113)
- Birman, "A History of the Virtual Synchrony Replication Model", 2010. 가상 동기성의 역사를 제안자가 직접 정리했다. [PDF](https://ptolemy.berkeley.edu/projects/truststc/pubs/713/History%20of%20the%20Virtual%20Synchrony%20Replication%20Model%202010.pdf)
- Amir, Moser, Melliar-Smith, Agarwal, Ciarfella, "The Totem Single-Ring Ordering and Membership Protocol", ACM TOCS 13(4), 1995. EVS를 구현한 프로토콜의 전체 설명이며, Corosync가 구현하는 명세다. [doi:10.1145/210223.210224](https://doi.org/10.1145/210223.210224)
- Yair Amir의 박사 논문, "Replication Using Group Communication Over a Partitioned Network", Hebrew University of Jerusalem, 1995. Corosync 첫 판의 바탕이 된 논문이다. [PostScript](https://corosync.github.io/corosync/doc/Yair_phd.ps.gz)
- Keidar, Khazan, "A Virtually Synchronous Group Multicast Algorithm for WANs: Formal Approach". 가상 동기성 그룹 통신을 형식 명세와 증명으로 다룬다. [PDF](https://people.csail.mit.edu/idish/ftp/vs-sicomp.pdf)
- Babay, Amir, "Fast Total Ordering for Modern Data Centers", 2016. 토큰 기반 프로토콜을 현대 데이터 센터에 맞게 고친 Accelerated Ring 프로토콜을 다룬다. [PDF](https://sites.pitt.edu/~babay/pubs/cnds-2016-1.pdf)

## 9부 요점 {#part-9-takeaways}

- EVS는 무엇이 확실한지를 알려 줄 뿐이다. 분할 중의 작업, 병합 뒤의 조정, 구성 경계를 넘는 의존성은 애플리케이션이 설계한다.
- 주 컴포넌트가 없는 분할에서는 어느 모델이든 블록될 수 있고, 복구의 종료는 멤버십 알고리즘의 시간 제한에 달려 있다.
- CAP 정리로 보면 가상 동기성은 일관성을 고른 모델이고, EVS는 그 선택을 애플리케이션에 넘기는 모델이다.
- 보장의 범위는 구현과 API마다 다르다. 설계 전에 man page와 설정 문서에서 보장과 예외를 확인한다.
