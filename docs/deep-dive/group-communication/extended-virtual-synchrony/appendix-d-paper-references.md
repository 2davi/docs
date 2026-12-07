---
title: "부록 D 논문의 참고 문헌"
date: 2026-11-26
lastmod: 2026-11-26
author: "Davi"
description: "EVS 원 논문이 인용한 참고 문헌 14편을 정리한 부록이다. Transis, Isis, Totem의 바탕이 된 논문과 Lamport의 논리 시계, 공통 지식 연구, 균일 멀티캐스트 연구 등을 원문 번호 순서로 적고, 직접 확인한 DOI 링크와 출판 기록의 차이를 덧붙였다."
slug: "evs-appendix-d-paper-references"

section: "deep-dive"
category: "deep-dive/group-communication/extended-virtual-synchrony"
tags: [extended-virtual-synchrony, virtual-synchrony]

# ── deep-dive 전용 필드 ──
doc_type: "technical-deep-dive"
milestone: ~
series: "Extended Virtual Synchrony"
series_order: 13

status: "wip"
difficulty: ~
order: 13
toc: true
search: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [drafting, research, diagramming]
  model: ["claude-opus-5.5"]
  review: "reviewed"
---

# 부록 D 논문의 참고 문헌 {#appendix-paper-references}

원문 참고 문헌 14편이다. 서지는 원문 표기를 따르고, 확인한 링크와 출판 기록의 차이를 덧붙였다.

1. Y. Amir, D. Dolev, S. Kramer, D. Malki, "Transis: A communication sub-system for high availability", 22nd Annual International Symposium on Fault-Tolerant Computing, Boston, 1992년 7월, 76~84쪽. [Hebrew University 연구 기록](https://cris.huji.ac.il/en/publications/transis-a-communication-subsystem-for-high-availability/)
2. Y. Amir, D. Dolev, S. Kramer, D. Malki, "Membership algorithms in broadcast domains", 6th International Workshop on Distributed Algorithms, Haifa, 1992년 11월, LNCS 647, 292~312쪽. 출판 제목은 "Membership Algorithms for Multicast Communication Groups"다. [doi:10.1007/3-540-56188-9_20](https://doi.org/10.1007/3-540-56188-9_20)
3. Y. Amir, L. E. Moser, P. M. Melliar-Smith, D. A. Agarwal, P. Ciarfella, "Fast message ordering and membership using a logical token-passing ring", IEEE 13th International Conference on Distributed Computing Systems, Pittsburgh, 1993년 5월, 551~560쪽. 확장판은 "The Totem Single-Ring Ordering and Membership Protocol"이다. [doi:10.1145/210223.210224](https://doi.org/10.1145/210223.210224)
4. K. P. Birman, T. A. Joseph, "Exploiting virtual synchrony in distributed systems", ACM Symposium on Operating System Principles, 1987, 123~138쪽. 같은 제목의 Cornell 기술 보고서 TR 87-811이 공개되어 있다. [eCommons](https://hdl.handle.net/1813/6651)
5. K. P. Birman, A. Schiper, P. Stephenson, "Lightweight causal and atomic group multicast", ACM Transactions on Computer Systems 9(3), 1991년 8월, 272~314쪽. [doi:10.1145/128738.128742](https://doi.org/10.1145/128738.128742)
6. K. P. Birman, "Virtual synchrony model", Reliable Distributed Computing with the Isis Toolkit, IEEE Press.
7. D. R. Cheriton, W. Zwaenepoel, "Distributed process groups in the V kernel", ACM Transactions on Computer Systems 3(2), 1985년 5월, 77~107쪽. [doi:10.1145/214438.214439](https://doi.org/10.1145/214438.214439)
8. J. Y. Halpern, Y. Moses, "Knowledge and common knowledge in a distributed environment", Journal of the ACM 37(3), 1990년 7월, 549~587쪽. [doi:10.1145/79147.79161](https://doi.org/10.1145/79147.79161)
9. M. F. Kaashoek, A. S. Tanenbaum, "Group communication in the Amoeba distributed operating system", IEEE 11th International Conference on Distributed Computing Systems, 1991년 5월. 원문은 882~891쪽으로 적었지만 출판 기록은 222~230쪽이다. [VU Amsterdam 연구 포털](https://research.vu.nl/en/publications/group-communication-in-the-amoeba-distributed-operating-system-2/)
10. L. Lamport, "Time, clocks, and the ordering of events in a distributed system", Communications of the ACM, 1978년 7월, 558~565쪽. [doi:10.1145/359545.359563](https://doi.org/10.1145/359545.359563)
11. P. M. Melliar-Smith, L. E. Moser, V. Agrawala, "Broadcast protocols for distributed systems", IEEE Transactions on Parallel and Distributed Systems 1(1), 1990년 1월, 17~25쪽. [doi:10.1109/71.80121](https://doi.org/10.1109/71.80121)
12. P. M. Melliar-Smith, L. E. Moser, D. A. Agarwal, "Ring-based ordering protocols", International Conference on Information Engineering, Singapore, 1991년 12월, 882~891쪽. [Academia.edu](https://www.academia.edu/52853004/Ring_based_ordering_protocols)
13. L. L. Peterson, N. C. Buchholz, R. D. Schlichting, "Preserving and using context information in interprocess communication", ACM Transactions on Computer Systems 7(3), 217~246쪽. 원문은 학술지 이름을 "ACM Transactions on Computing Systems", 시기를 1989년 1월로 적었지만 출판 기록은 1989년 8월이다. [doi:10.1145/65000.65001](https://doi.org/10.1145/65000.65001)
14. A. Schiper, A. Sandoz, "Uniform reliable multicast in a virtually synchronous environment", 13th International Conference on Distributed Computing Systems, Pittsburgh, 1993년 5월, 561~568쪽. [EPFL Infoscience](https://infoscience.epfl.ch/record/50195)
