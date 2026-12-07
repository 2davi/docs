---
title: "부록 C 원문 대응표"
date: 2026-11-26
lastmod: 2026-11-26
author: "Davi"
description: "EVS 원 논문의 각 부분이 이 시리즈의 어느 문서에서 다뤄지는지 정리한 부록이다. 저자와 소속, 초록부터 서론, 모델, 알고리즘, 필터, 결론과 참고 문헌까지 원문의 절마다 다루는 내용과 대응하는 문서를 표로 묶어, 원문과 나란히 읽을 때 지금 읽는 절의 위치를 찾게 한다."
slug: "evs-appendix-c-paper-map"

section: "deep-dive"
category: "deep-dive/group-communication/extended-virtual-synchrony"
tags: [extended-virtual-synchrony]

# ── deep-dive 전용 필드 ──
doc_type: "technical-deep-dive"
milestone: ~
series: "Extended Virtual Synchrony"
series_order: 12

status: "wip"
difficulty: ~
order: 12
toc: true
search: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [drafting, research, diagramming]
  model: ["claude-opus-5.5"]
  review: "reviewed"
---

# 부록 C 원문 대응표 {#appendix-paper-map}

원문의 각 부분이 이 시리즈의 어디에서 다뤄지는지 정리했다. 원문을 함께 읽을 때 위치를 찾는 용도다.

| 원문 | 내용 | 이 시리즈 |
| --- | --- | --- |
| 저자와 소속, 연구 지원 | L. E. Moser, Y. Amir, P. M. Melliar-Smith, D. A. Agarwal. UC Santa Barbara 전기·컴퓨터공학과, Amir는 Hebrew University of Jerusalem. 미국 국립과학재단(NCR-9016361), 고등연구계획국(N00174-93-K-0097), 캘리포니아주 MICRO 프로그램을 통한 Rockwell CMC(92-101), 미국-이스라엘 양국 과학재단(92-00189)의 지원 | [개요](./00-overview.md), 이 표 |
| 초록 | EVS의 정의와 두 가지 의의, 알고리즘과 필터 | [핵심 아이디어](./03-evs-model.md#evs-core-idea) |
| 1절 서론 | 멀티캐스트의 필요, 프로세스 그룹과 V 커널, 가상 동기성 요약, 안정 저장소로 생기는 불일치, 분할 가능성, 블록을 받아들일 수 없는 애플리케이션 세 가지, 연구 계보 | [그룹 통신의 기본 개념](./01-background.md#group-communication-basics), [가상 동기성의 직관](./02-virtual-synchrony.md#vs-intuition), [가상 동기성의 한계](./02-virtual-synchrony.md#vs-limitations), [계보](./07-implementations.md#lineage) |
| 2절 모델과 제공 서비스 | 시스템 모델, 멤버십과 구성, 순서 결정, 수신과 전달, 전달 서비스 세 단계, 정규 구성과 전이 구성, 구성 표기, 네 가지 사건, 선행 관계와 $ord$ | [3부](./03-evs-model.md), [명세의 구성 요소](./04-specifications.md#spec-building-blocks) |
| 2.1절 EVS 모델 | 명세 1~7, 그림 1~5의 기호, 명세 사이의 관계 | [4부](./04-specifications.md) |
| 2.2절 주 컴포넌트 모델 | 유일성, 연속성 | [주 컴포넌트 모델](./06-primary-component-and-filter.md#primary-component-model) |
| 3절 알고리즘 | 단계 1~6, 의무 집합 | [5부](./05-algorithm.md) |
| 3.1절 예 | 그림 6의 구성 변경, 메시지 $l$, $m$, 자기 메시지, $n$ | [논문 예의 구성 흐름](./03-evs-model.md#paper-example-configurations), [논문 예에 적용](./05-algorithm.md#algorithm-on-paper-example) |
| 3.2절 증명 | 명세별 성립 근거, 종료 속성 | [명세별 성립 근거](./05-algorithm.md#correctness-argument), [종료 조건](./05-algorithm.md#termination) |
| 4절 가상 동기성 모델 | Lamport 인과 관계, 사건, C1~C3, L1~L5, $extend$, 허용 가능한 실행 | [형식 모델](./02-virtual-synchrony.md#vs-formal-model) |
| 4.1절 장애 모델 | fail-stop, 주 파티션, 속성 1~3, 컴포넌트와 파티션의 용어 차이 | [장애 모델과 주 파티션](./02-virtual-synchrony.md#vs-failure-model) |
| 4.2절 멀티캐스트 전달 보장 | 균일 멀티캐스트와 비균일 멀티캐스트 | [균일 멀티캐스트와 비균일 멀티캐스트](./02-virtual-synchrony.md#uniform-multicast) |
| 5절 필터 | 그림 7의 계층, 주 컴포넌트 알고리즘, 필터 규칙 1~4, 복구된 프로세스의 처리 | [주 컴포넌트 알고리즘](./06-primary-component-and-filter.md#primary-component-algorithm), [가상 동기성 필터](./06-primary-component-and-filter.md#virtual-synchrony-filter) |
| 5.1절 가상 동기성 충족 증명 | $ord$와 $time$의 대응, C1~C3과 L1~L5의 근거 | [필터의 정확성](./06-primary-component-and-filter.md#filter-correctness) |
| 5.2절 장애 모델 비교 | 일반성, 속성 1~3과 명세의 관계 | [장애 모델 비교](./06-primary-component-and-filter.md#failure-model-comparison) |
| 5.3절 멀티캐스트 속성 비교 | 공통 지식, $extend$와 안전 전달, 구성 크기의 축소, 자기 전달 | [멀티캐스트 속성 비교](./06-primary-component-and-filter.md#multicast-comparison) |
| 6절 결론 | EVS의 의의, Totem과 Transis, 필터의 의미. 감사의 글은 Danny Dolev에게 바쳤다 | [논문의 결론](./06-primary-component-and-filter.md#paper-conclusion) |
| 참고 문헌 | [1]~[14] | [부록 D](./appendix-d-paper-references.md) |
