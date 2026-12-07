---
title: "쿠버네티스 Node Drain"
original_title: ~
date: 2026-08-03
lastmod: 2026-08-03
original_published: ~

author: "The Kubernetes Authors"
translator: "Davi"

original_url: ~
original_lang: "en"
translation_lang: "ko"
translation_fidelity: ~

license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/deed.ko"

description: "운영 중인 노드를 워크로드 가용성을 깨지 않고 내리고 되돌리기까지, 쿠버네티스 공식 문서 여섯 편을 학습 순서로 재배치한 번역 시리즈의 표지."
slug: "node-drain-index"

section: "translations"
category: "kubernetes/node-drain"
tags: [kubernetes, node, drain, eviction, poddisruptionbudget, cluster-administration]

order: 0
series: "쿠버네티스 Node Drain"
series_order: ~

status: "wip"
toc: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [translation, research]
  model: ["claude-opus-5-5"]
  review: "reviewing"
---

# 쿠버네티스 Node Drain {#node-drain-series}

> **원문:** [Kubernetes Documentation](https://kubernetes.io/docs/home/) · The Kubernetes Authors · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)
> 이 표지는 원문 없이 역자가 작성했다. 시리즈 각 편은 쿠버네티스 공식 문서를 학습 목적으로 재구성하고 역자 주와 다이어그램을 더한 번역이며, 편마다 원문과 라이선스를 따로 밝힌다. 비공식 번역이며 원저작자와 프로젝트의 공인을 받지 않았다. 원문과 번역이 어긋날 경우 원문이 우선한다.
> 번역 2026-08-03

## 이 시리즈가 답하는 질문 {#the-question}

운영 중인 워커 노드 한 대를 내려야 한다. 커널을 올리든, 디스크를 갈든, 클러스터를 축소하든 이유는 매번 다르지만 절차는 하나로 수렴한다. 그 위에서 돌던 워크로드를 다른 노드로 옮기고, 노드를 끄고, 작업이 끝나면 되돌린다.

`kubectl drain` 한 줄이 이 일을 해 준다고 알려져 있다. 그런데 실제로 쳐 보면 두 가지 중 하나가 벌어진다. 아무 일도 없이 끝나거나, 아니면 끝나지 않는다. 끝나지 않을 때 무엇을 봐야 하는지가 이 시리즈의 주제다.

## 세 겹의 기계장치 {#three-layers}

노드를 비우는 일은 단일 동작이 아니라 세 겹이 합성된 절차다. 이 구분이 시리즈 전체를 관통하는 뼈대이며, 공식 문서 어느 페이지도 이 셋을 한자리에서 말하지 않는다. 흩어진 문서를 이 순서로 다시 엮은 것이 시리즈를 만든 이유다.

| 층 | 하는 일 | 다루는 편 |
| --- | --- | --- |
| 스케줄 차단 | 노드를 스케줄 불가로 표시해 새 Pod이 더 들어오지 못하게 막는다 | 4편 |
| 축출 심사 | Pod마다 축출 요청을 올리고, PodDisruptionBudget이 그 요청을 승인하거나 거절한다 | 1·2·3편 |
| 종료 | 승인된 Pod을 유예 기간 안에 정리하고 API에서 지운다 | 3편 |

`kubectl drain`이 멈추는 자리는 거의 언제나 두 번째 층이다. 그래서 도구를 먼저 배우지 않고 제약을 먼저 배운다.

## 학습 목표 {#learning-goals}

시리즈를 끝낸 시점에 다음을 할 수 있어야 한다.

1. 운영 중인 워커 노드를 워크로드 가용성을 깨지 않고 내리고 되돌린다.
2. 드레인이 멈췄을 때 원인이 PodDisruptionBudget인지, 축출 제외 대상 Pod인지, 클러스터의 스케줄 여력인지 갈라낸다.
3. 워크로드 성격에 맞는 PodDisruptionBudget을 고른다. 무상태 프론트엔드, 정족수 기반 상태 저장 애플리케이션, 단일 인스턴스, 배치 잡은 각각 처방이 다르다.
4. 드레인 없이 노드가 꺼졌을 때 무슨 일이 벌어지는지 예측하고 복구 조치를 고른다.
5. "축출(eviction)"이라는 한 단어가 가리키는 세 가지 서로 다른 기계장치를 구분한다.

다섯 번째가 특히 중요하다. API 축출, kubelet의 자원 압박 축출, taint 기반 축출은 이름만 같고 동작도 제약도 다르다. 셋을 뒤섞으면 장애 분석이 통째로 어긋난다.

## 구성 {#contents}

| 편 | 제목 | 다루는 것 |
| --- | --- | --- |
| 1 | [중단과 PodDisruptionBudget](./disruptions) | 자발적 중단과 비자발적 중단의 구분, PDB가 막는 것과 막지 못하는 것 |
| 2 | [PodDisruptionBudget 설정](./pod-disruption-budget) | `minAvailable`·`maxUnavailable` 선택, 백분율 올림, 정상 판정, 비정상 Pod 축출 정책 |
| 3 | [축출 API와 Pod 종료](./api-initiated-eviction) | `Eviction` 객체, 200·429·500 응답의 의미, 종료 흐름(유예 기간·`preStop`)과 강제 종료 |
| 4 | [`kubectl drain` 절차](./kubectl-drain) | cordon과 축출의 합성, 축출 제외 대상 네 종류, drain 옵션 전량 |
| 5 | [노드 정지와 복구](./node-shutdown) | kubelet이 감지한 종료와 감지하지 못한 종료, `out-of-service` taint |
| 6 | [노드 자원 압박에 의한 축출](./node-pressure-eviction) | kubelet의 축출 신호와 임계값, API 축출과의 결정적 차이 |

1편부터 순서대로 읽는 것을 전제로 썼다. 뒤 편이 앞 편의 용어를 정의 없이 쓴다.

## 선행 지식 {#prerequisites}

- Deployment와 StatefulSet으로 워크로드를 띄워 본 경험
- `kubectl get`·`describe`로 클러스터 상태를 읽을 수 있는 정도
- 레이블과 셀렉터의 동작

노드를 실제로 내려 볼 수 있는 클러스터가 있으면 좋지만 필수는 아니다. 워커 노드가 최소 두 대인 환경이면 1편의 시나리오를 그대로 재현할 수 있다.

## 원문 목록과 시점 {#source-inventory}

각 편의 주 원문과 최종 수정 시점이다. 편마다 보조 원문이 더 있으며, 그 목록은 각 편의 참고 출처 절에 있다.

| 편 | 주 원문 | 원문 시점 |
| --- | --- | --- |
| 1 | [Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) | 2025-05-16 (307d6a6855) |
| 2 | [Specifying a Disruption Budget for your Application](https://kubernetes.io/docs/tasks/run-application/configure-pdb/) | 2026-10-27 (094b800617) |
| 3 | [API-initiated Eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/) | 2026-11-02 (256cae0a8f) |
| 4 | [Safely Drain a Node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/) | 2026-06-06 (e8108b1e22) |
| 5 | [Node Shutdowns](https://kubernetes.io/docs/concepts/cluster-administration/node-shutdown/) | 2026-11-24 (5e7ccdabeb) |
| 6 | [Node-pressure Eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/) | 2026-10-31 (4249546c9b) |

전 편의 본문과 코드 예시는 모두 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)을 따른다. 근거는 [kubernetes/website 리포의 루트 LICENSE](https://github.com/kubernetes/website/blob/main/LICENSE)이며, 이 리포에는 별도의 코드 라이선스 파일이 없다.
