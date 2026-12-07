---
title: "부록 B 원문 표기 정정"
date: 2026-11-26
lastmod: 2026-11-26
author: "Davi"
description: "EVS 원 논문을 읽으며 확인한 표기 오류와 서지 차이 여섯 가지를 모은 부록이다. 명세 표기와 사건 이름, 조건 번호의 오기와 참고 문헌의 제목, 쪽수, 학술지 표기 차이를 원문 위치, 바르게 읽는 법, 근거와 함께 하나의 표로 정리해 논문을 함께 읽을 때 참고하게 한다."
slug: "evs-appendix-b-errata"

section: "deep-dive"
category: "deep-dive/group-communication/extended-virtual-synchrony"
tags: [extended-virtual-synchrony]

# ── deep-dive 전용 필드 ──
doc_type: "technical-deep-dive"
milestone: ~
series: "Extended Virtual Synchrony"
series_order: 11

status: "wip"
difficulty: ~
order: 11
toc: true
search: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [drafting, research, diagramming]
  model: ["claude-opus-5.5"]
  review: "reviewed"
---

# 부록 B 원문 표기 정정 {#appendix-errata}

원문을 읽으면서 확인한 표기 오류와 서지 차이를 모았다. 앞의 세 항목은 정의와 문맥에서 끌어낸 논리적 추론이고, 뒤의 세 항목은 출판 기록과 대조해 확인했다.

| 위치 | 원문 표기 | 바르게 읽는 법 | 근거 |
| --- | --- | --- | --- |
| 2.1절, 명세 표기 설명 | $deliver\_conf_p(m, c)$ | $deliver\_conf_p(c)$ | 2절은 $deliver\_conf$ 사건이 구성 하나만 인자로 받는다고 정의한다 |
| 5절, 필터 규칙 1 | $deliver\_config$ | $deliver\_conf$ | 2절에서 정의한 사건 이름은 $deliver\_conf$다 |
| 5.3절, 자기 전달 비교 | 속성 C1 | 속성 C2 | 보낸 메시지마다 대응하는 전달이 있어야 한다는 조건은 4절의 C2다 |
| 참고 문헌 [2]의 제목 | Membership algorithms in broadcast domains | 출판 제목은 Membership Algorithms for Multicast Communication Groups | [LNCS 647, doi:10.1007/3-540-56188-9_20](https://doi.org/10.1007/3-540-56188-9_20) |
| 참고 문헌 [9]의 쪽수 | 882~891쪽 | 222~230쪽. 원문의 쪽수는 [12]와 같아 옮겨 적는 과정의 오류로 보인다 | [VU Amsterdam 연구 포털](https://research.vu.nl/en/publications/group-communication-in-the-amoeba-distributed-operating-system-2/) |
| 참고 문헌 [13]의 학술지와 시기 | ACM Transactions on Computing Systems 7, 3 (January 1989) | ACM Transactions on Computer Systems 7(3), August 1989 | [doi:10.1145/65000.65001](https://doi.org/10.1145/65000.65001) |
