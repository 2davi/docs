---
title: "중단과 PodDisruptionBudget (번역)"
original_title: "Disruptions"
date: 2026-12-04
lastmod: 2026-12-04
original_published: 2026-10-31

author: "The Kubernetes Authors"
translator: "Davi"

original_url: "https://kubernetes.io/docs/concepts/workloads/pods/disruptions/"
original_lang: "en"
translation_lang: "ko"
translation_fidelity: "restructured"

license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/deed.ko"

description: "Pod이 사라지는 경우를 자발적 중단과 비자발적 중단으로 나누고, PodDisruptionBudget의 제약이 축출 API 경유 여부로 갈린다는 점을 설명한다. 예산이 소진됐을 때 노드 드레인이 멈추는 지점과 다시 진행되는 조건, Pod 중단 컨디션의 종료 사유도 정리한다."
slug: "disruptions"

section: "translations"
category: "kubernetes/node-drain"
tags: [kubernetes, pod, disruption, poddisruptionbudget, eviction, high-availability]

order: 1
series: "쿠버네티스 Node Drain"
series_order: 1

status: "wip"
toc: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [translation, research]
  model: ["claude-opus-5-5"]
  review: "reviewing"
---

# 중단과 PodDisruptionBudget {#disruptions}

> **원문:** [Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/) · The Kubernetes Authors · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)
> 이 문서는 원문을 학습 목적으로 재구성하고 역자 주와 다이어그램을 더했다. 두괄식 종합 결론을 선두에 두고 대응 도형 없는 다이어그램 두 장을 실었다. 문서 본문과 코드 예시는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)을 따른다. 비공식 번역이며 원저작자와 프로젝트의 공인을 받지 않았다. 원문과 번역이 어긋날 경우 원문이 우선한다.
> 원문 시점 2026-10-31(726a767815) · 번역 2026-12-04

## 결론 {#conclusion}

Pod이 사라지는 경우는 두 가지다. 사람이나 컨트롤러가 Pod을 삭제하는 경우와, 피할 수 없는 하드웨어 또는 시스템 소프트웨어 오류가 일어나는 경우다. 앞의 경우를 자발적 중단(voluntary disruption), 뒤의 경우를 비자발적 중단(involuntary disruption)이라고 한다.

PodDisruptionBudget(PDB)은 자발적 중단으로 동시에 내려가는 Pod 수를 제한해 **자발적 중단이 일어나는 속도를 조절하는 기능**이다. 다만 모든 자발적 중단을 제한하지는 않는다. PDB의 제약을 받는지는 중단이 자발적인지가 아니라 **그 동작이 축출(eviction) API를 거치는지**로 갈린다. `kubectl drain`은 축출 API를 거치므로 PDB의 제약을 받는다. `kubectl delete pod`이나 Deployment 삭제는 축출 API를 거치지 않으므로 PDB의 제약을 받지 않는다.

비자발적 중단은 PDB로 막을 수 없지만 예산에서는 차감된다. 노드 한 대가 하드웨어 장애로 내려가도 PDB는 그 장애를 막지 못한다. 그런데도 장애로 사라진 Pod은 예산을 소진하므로, 남은 노드의 드레인이 PDB에 막힐 수 있다.

PDB는 축출을 영구히 **금지**하지 않는다. 허용되는 중단 수가 0인 동안 축출 요청을 **거절**할 뿐이고, `kubectl drain`은 거절된 요청을 주기적으로 재시도한다. 예산이 회복되면 드레인은 다시 진행된다. 그래서 드레인이 끝나지 않고 재시도만 반복하는 상황은 고장이 아니라 의도된 동작이다.

다만 같은 Pod을 PDB 둘 이상이 선택하면 축출 API는 그 Pod의 축출을 거절한다. 그래서 PDB의 셀렉터는 서로 겹치지 않게 구성해야 한다.

## 대상 독자 {#audience}

이 문서의 독자는 고가용성(high availability) 애플리케이션을 만들려는 애플리케이션 소유자다. 고가용성 애플리케이션을 만들려면 Pod에 어떤 종류의 중단이 일어날 수 있는지 알아야 한다.

클러스터 업그레이드나 오토스케일링(autoscaling) 같은 클러스터 작업을 자동화하려는 클러스터 관리자도 이 문서의 독자다.

## 중단 유형 {#disruption-classes}

![중단을 비자발적 중단과 자발적 중단으로 나눈 다이어그램. 자발적 중단은 다시 축출 API를 거치는 경로와 우회하는 경로로 나뉘며, PodDisruptionBudget이 제약하는 범위를 함께 표시한다.](./_embeds/img/disruptions/disruption-map.svg)

*이 그림은 원문이 산문과 목록으로 서술한 분류를 한 장으로 종합한 것이다(논리적 추론에 따른 배치). 대응하는 단일 도형은 원문에 없다.*

Pod은 사람이나 컨트롤러가 삭제하거나, 피할 수 없는 하드웨어 또는 시스템 소프트웨어 오류가 일어나기 전까지는 사라지지 않는다.

### 비자발적 중단 {#involuntary-disruptions}

이 가운데 피할 수 없는 경우를 애플리케이션의 *비자발적 중단*이라고 한다. 예를 들면 다음과 같다.

- 노드가 실행되는 물리 머신의 하드웨어 장애
- 클러스터 관리자의 실수로 인한 VM(인스턴스) 삭제
- 클라우드 제공자나 하이퍼바이저의 장애로 VM이 사라지는 상황
- 커널 패닉(kernel panic)
- 클러스터 네트워크 분할(network partition)로 노드가 클러스터에서 사라지는 상황
- 노드의 [자원 부족](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/)으로 인한 Pod 축출

자원 부족을 제외한 나머지 상황은 대부분의 사용자에게 익숙하며, 쿠버네티스에만 해당하는 문제도 아니다.

> **역자 주 · 보충**
> 마지막 항목의 자원 부족 축출은 kubelet이 메모리나 디스크 같은 노드 자원을 회수하기 위해 Pod을 직접 종료하는 동작이며, 이 시리즈 6편에서 다룬다. 이름에 '축출'이 포함되지만 아래에서 설명하는 축출 API와는 별개의 메커니즘(mechanism)이고, [PodDisruptionBudget을 따르지 않는다](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/). 사용자가 시작하는 동작이 아니고 PDB로 제한할 수도 없다는 점이 이 동작을 비자발적 중단으로 분류하는 근거로 보인다(논리적 추론에 따른 해석).

### 자발적 중단 {#voluntary-disruptions}

그 밖의 경우는 *자발적 중단*이라고 한다. 애플리케이션 소유자가 시작한 동작과 클러스터 관리자가 시작한 동작이 모두 자발적 중단에 속한다. 애플리케이션 소유자의 대표적인 동작은 다음과 같다.

- Pod을 관리하는 Deployment 또는 다른 컨트롤러 삭제
- 재시작을 일으키는 Deployment의 Pod 템플릿 변경
- Pod 직접 삭제(실수로 삭제하는 경우 포함)

클러스터 관리자의 동작은 다음과 같다.

- 수리나 업그레이드를 위한 [노드 드레인](./kubectl-drain)
- 클러스터 축소를 위한 노드 드레인([노드 오토스케일링](https://kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/) 참고)
- 다른 워크로드를 노드에 배치하기 위한 Pod 제거

이러한 동작은 클러스터 관리자가 직접 수행하기도 하고, 관리자가 운영하는 자동화 도구나 클러스터 호스팅 제공자가 수행하기도 한다.

클러스터에서 자발적 중단을 일으키는 기능이 활성화되어 있는지는 클러스터 관리자에게 문의하거나 클라우드 제공자 또는 배포판(distribution) 문서에서 확인한다. 활성화된 기능이 없다면 PodDisruptionBudget을 만들지 않아도 된다.

::: warning 주의
모든 자발적 중단이 PodDisruptionBudget의 제약을 받지는 않는다. 예를 들어 Deployment나 Pod을 삭제하는 동작은 PodDisruptionBudget을 우회한다.
:::

## 비자발적 중단 완화 {#mitigating-involuntary}

비자발적 중단을 완화하는 방법은 다음과 같다.

- Pod이 필요한 [자원을 요청](https://kubernetes.io/docs/tasks/configure-pod-container/assign-memory-resource/)하도록 설정한다.
- 더 높은 가용성이 필요하면 애플리케이션을 복제해 실행한다. 복제 실행 방법은 [무상태(stateless)](https://kubernetes.io/docs/tasks/run-application/run-stateless-application-deployment/) 애플리케이션과 [상태 저장(stateful)](https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/) 애플리케이션 문서를 참고한다.
- 복제 실행하는 애플리케이션의 가용성을 더 높이려면 [안티어피니티(anti-affinity)](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity)로 애플리케이션을 여러 랙에 분산하거나, [멀티 존 클러스터](https://kubernetes.io/docs/setup/best-practices/multiple-zones/)라면 여러 존에 분산한다.

## 자발적 중단 빈도 {#voluntary-frequency}

자발적 중단의 빈도는 환경마다 다르다. 기본 구성의 쿠버네티스 클러스터에는 자동으로 일어나는 자발적 중단이 없고, 사용자가 일으키는 중단만 있다. 다만 클러스터 관리자나 호스팅 제공자가 자발적 중단을 일으키는 별도 서비스를 운영할 수 있다. 예를 들어 노드 소프트웨어 업데이트를 배포하면 자발적 중단이 일어날 수 있다. 일부 클러스터(노드) 오토스케일링 구현체는 노드 단편화를 해소하고 노드를 통합하기 위해 자발적 중단을 일으키기도 한다. 자발적 중단이 있다면 어느 수준까지 예상해야 하는지는 클러스터 관리자나 호스팅 제공자가 문서로 밝혀 두어야 한다. Pod 스펙의 [PriorityClass 사용](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/) 같은 일부 설정도 자발적 중단(그리고 비자발적 중단)을 일으킬 수 있다.

## PodDisruptionBudget {#pod-disruption-budgets}

> FEATURE STATE: `Kubernetes v1.21 [stable]`

쿠버네티스는 자발적 중단이 자주 일어나는 환경에서도 고가용성 애플리케이션을 운영할 수 있도록 돕는 기능을 제공한다.

애플리케이션 소유자는 애플리케이션마다 PodDisruptionBudget(PDB)을 만들 수 있다. PDB는 복제된 애플리케이션의 Pod 가운데 자발적 중단으로 동시에 내려가는 Pod 수를 제한한다. 예를 들어 정족수(quorum) 기반 애플리케이션은 실행 중인 레플리카(replica) 수가 정족수 아래로 떨어지지 않도록 하려 한다. 웹 프론트엔드는 요청을 처리하는 레플리카 수가 전체의 일정 비율 아래로 떨어지지 않도록 하려 한다.

> **역자 주 · 보충**
> 정족수는 분산 시스템이 쓰기를 처리하려면 정상 동작해야 하는 최소 구성원 수다. 구성원이 3개인 클러스터의 정족수는 2이며, 정상 구성원이 정족수보다 적어지면 클러스터가 쓰기를 처리하지 못한다([etcd FAQ](https://etcd.io/docs/v3.7/faq/#what-is-failure-tolerance)). etcd, ZooKeeper, Consul 같은 합의(consensus) 기반 시스템이 여기에 해당한다.

클러스터 관리자와 호스팅 제공자는 Pod이나 Deployment를 직접 삭제하지 말고, [축출 API](./api-initiated-eviction)를 호출해 PodDisruptionBudget을 지키는 도구를 사용해야 한다.

예를 들어 `kubectl drain` 서브커맨드(subcommand)는 노드를 서비스에서 제외하는 대상으로 표시한다. `kubectl drain`을 실행하면 `kubectl`은 서비스에서 제외하려는 노드의 모든 Pod을 축출하려고 시도한다. `kubectl`이 사용자 대신 보낸 축출 요청은 일시적으로 거절될 수 있다. 그래서 `kubectl`은 대상 노드의 모든 Pod이 종료되거나 설정한 타임아웃(timeout)에 도달할 때까지, 실패한 요청을 모두 주기적으로 재시도한다.

### 예산 계산 기준 {#budget-basis}

PDB는 애플리케이션이 의도한 레플리카 수에 비해 몇 개의 레플리카만 남아도 견딜 수 있는지 지정한다. 예를 들어 `.spec.replicas: 5`인 Deployment는 항상 Pod 5개를 유지해야 한다. 이 Deployment의 PDB가 Pod이 4개만 남은 상태를 허용한다면, 축출 API는 한 번에 Pod 하나의 자발적 중단은 허용하지만 두 개는 허용하지 않는다.

애플리케이션을 구성하는 Pod 집합은 레이블 셀렉터(label selector)로 지정한다. 이 셀렉터는 애플리케이션의 컨트롤러(Deployment, StatefulSet 등)가 사용하는 셀렉터와 같다.

::: warning 주의
같은 Pod이 둘 이상의 PDB에 선택되도록 PodDisruptionBudget을 구성해서는 안 된다. 축출 API는 여러 PDB가 적용된 Pod의 축출을 거절한다. 셀렉터가 겹치는 구성은 상시 보호 수단으로 지원하지 않는다. PDB를 교체하는 동안 셀렉터를 일시적으로 겹치는 방법은 [임의의 워크로드와 임의의 셀렉터](./pod-disruption-budget#arbitrary-controllers-and-selectors)를 참고한다.
:::

"의도한" Pod 수는 그 Pod을 관리하는 워크로드 리소스(workload resource)의 `.spec.replicas`로 계산한다. 컨트롤 플레인은 Pod의 `.metadata.ownerReferences`를 확인해 Pod을 소유한 워크로드 리소스를 찾는다.

> **역자 주 · 보충**
> `.metadata.ownerReferences`는 객체를 소유한 상위 객체를 가리키는 참조다. Deployment로 배포한 Pod의 `ownerReferences`는 그 Pod을 직접 만든 ReplicaSet을 가리키고, 그 ReplicaSet의 `ownerReferences`는 Deployment를 가리킨다. `kubectl get pod <이름> -o jsonpath='{.metadata.ownerReferences}'`로 확인할 수 있다. 컨트롤러가 관리하지 않아 이 참조가 없는 Pod이라면, PDB는 `.spec.replicas`로 의도한 Pod 수를 계산할 수 없다. 컨트롤러가 관리하지 않는 Pod은 4편에서 드레인이 거부되는 원인 가운데 하나로 다시 등장한다.

### 예산 차감과 제약 범위 {#counted-but-unblocked}

[비자발적 중단](#involuntary-disruptions)은 PDB로 막을 수 없지만 예산에서는 차감된다.

애플리케이션의 롤링 업데이트(rolling update)로 삭제되거나 사용할 수 없게 된 Pod도 예산에서 차감된다. 하지만 Deployment나 StatefulSet 같은 워크로드 리소스는 롤링 업데이트를 수행할 때 PDB의 제한을 받지 않는다. 애플리케이션 업데이트 중의 실패 처리 방식은 각 워크로드 리소스의 스펙에서 설정한다.

노드 드레인 중에도 오작동하는 애플리케이션을 축출할 수 있도록, PodDisruptionBudget에 `AlwaysAllow` [비정상 Pod 축출 정책](./pod-disruption-budget#unhealthy-pod-eviction-policy)을 설정하기를 권장한다. 기본 동작에서는 애플리케이션 Pod이 [정상](./pod-disruption-budget#healthiness-of-a-pod) 상태가 될 때까지 기다린 뒤에 드레인을 진행한다.

축출 API로 축출된 Pod은 [PodSpec](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.37/#podspec-v1-core)의 `terminationGracePeriodSeconds` 설정에 따라 유예 기간(grace period)을 두고 [종료](./api-initiated-eviction#pod-termination-flow)된다.

## 예산 소진과 회복 시나리오 {#walkthrough}

![노드 세 대 클러스터에서 node-1과 node-2를 차례로 드레인할 때 Pod 상태가 바뀌는 여섯 단계를 나타낸 다이어그램. PodDisruptionBudget의 minAvailable은 2다.](./_embeds/img/disruptions/pdb-walkthrough.svg)

*이 그림은 원문이 표 여섯 개로 나누어 서술한 상태 전이를 한 장으로 종합한 것이다(논리적 추론에 따른 배치). 대응하는 단일 도형은 원문에 없다.*

`node-1`부터 `node-3`까지 노드 세 대로 구성된 클러스터를 예로 든다. 이 클러스터는 여러 애플리케이션을 실행하고 있다. 그중 한 애플리케이션은 레플리카 3개로 구성되며, 처음 Pod 이름은 `pod-a`, `pod-b`, `pod-c`다. 이 애플리케이션과 무관하고 PDB도 없는 Pod `pod-x`도 함께 표시한다. 처음 배치는 다음과 같다.

| node-1 | node-2 | node-3 |
| --- | --- | --- |
| pod-a *available* | pod-b *available* | pod-c *available* |
| pod-x *available* | | |

세 Pod은 모두 하나의 Deployment에 속한다. 세 Pod을 함께 선택하는 PDB가 있으며, 이 PDB는 항상 세 Pod 가운데 최소 2개가 사용 가능(available) 상태이도록 요구한다.

예를 들어 클러스터 관리자가 커널 버그를 고치기 위해 새 커널 버전으로 재부팅하려 한다고 하자. 클러스터 관리자는 먼저 `kubectl drain` 명령으로 `node-1`을 드레인하려고 시도한다. `kubectl drain`은 `pod-a`와 `pod-x`를 축출하려고 시도하며, 축출은 즉시 성공한다. 두 Pod은 동시에 `terminating` 상태가 된다. 이때 클러스터 상태는 다음과 같다.

| node-1 *draining* | node-2 | node-3 |
| --- | --- | --- |
| pod-a *terminating* | pod-b *available* | pod-c *available* |
| pod-x *terminating* | | |

Deployment는 Pod 하나가 종료 중임을 감지하고 대체 Pod `pod-d`를 만든다. `node-1`은 cordon 상태이므로 `pod-d`는 다른 노드에 배치된다. 또한 어떤 주체가 `pod-x`를 대체할 `pod-y`를 만들었다.

(StatefulSet이라면 `pod-a`의 이름은 `pod-0` 같은 형태가 된다. 그 대체 Pod도 이름이 `pod-0`이고 UID만 다르므로, 원래 Pod이 완전히 종료된 뒤에야 대체 Pod을 만들 수 있다. 이 차이를 제외하면 이 예시는 StatefulSet에도 그대로 적용된다.)

이제 클러스터 상태는 다음과 같다.

| node-1 *draining* | node-2 | node-3 |
| --- | --- | --- |
| pod-a *terminating* | pod-b *available* | pod-c *available* |
| pod-x *terminating* | pod-d *starting* | pod-y |

얼마 뒤 Pod이 종료되면 클러스터 상태는 다음과 같다.

| node-1 *drained* | node-2 | node-3 |
| --- | --- | --- |
| | pod-b *available* | pod-c *available* |
| | pod-d *starting* | pod-y |

이 시점에 성급한 클러스터 관리자가 `node-2`나 `node-3`을 드레인하려고 하면 드레인 명령은 진행되지 못하고 대기한다. Deployment에서 사용 가능한 Pod은 2개뿐인데 PDB가 최소 2개를 요구하기 때문이다. 시간이 조금 지나면 `pod-d`가 사용 가능 상태가 된다.

이제 클러스터 상태는 다음과 같다.

| node-1 *drained* | node-2 | node-3 |
| --- | --- | --- |
| | pod-b *available* | pod-c *available* |
| | pod-d *available* | pod-y |

이번에는 클러스터 관리자가 `node-2`를 드레인하려고 한다. 드레인 명령은 두 Pod을 임의의 순서로 축출하려고 시도한다. `pod-b`를 먼저, `pod-d`를 나중에 시도한다고 하자. `pod-b`의 축출은 성공한다. 하지만 `pod-d`까지 축출하면 Deployment에 사용 가능한 Pod이 하나만 남으므로, `pod-d`의 축출 요청은 거절된다.

Deployment는 `pod-b`를 대체할 `pod-e`를 만든다. 그런데 클러스터에 `pod-e`를 스케줄링할 자원이 부족하므로 드레인은 다시 진행되지 못한다. 결국 클러스터는 다음 상태에 머물 수 있다.

| node-1 *drained* | node-2 | node-3 | *노드 없음* |
| --- | --- | --- | --- |
| | pod-b *terminating* | pod-c *available* | pod-e *pending* |
| | pod-d *available* | pod-y | |

이 상태에서 업그레이드를 계속하려면 클러스터 관리자가 클러스터에 노드를 다시 추가해야 한다.

이 예시에서 쿠버네티스가 중단이 일어나는 속도를 어떻게 조절하는지 확인할 수 있다. 중단 속도는 다음 요인에 따라 달라진다.

- 애플리케이션에 필요한 레플리카 수
- 인스턴스 하나를 유예 기간을 두고 종료하는 데 걸리는 시간
- 새 인스턴스가 시작되는 데 걸리는 시간
- 컨트롤러 종류
- 클러스터의 자원 용량

> **역자 주 · 주의**
> 마지막 단계는 실무에서 원인을 잘못 짚기 쉬운 상황이다. 드레인이 막힌 원인은 PDB 설정이 아니라 **클러스터 전체의 스케줄링 여유 자원 부족**인데, `kubectl drain` 출력에는 축출 거절 메시지만 반복된다. `kubectl get pdb`의 `ALLOWED DISRUPTIONS`가 0이면서 `kubectl get pod --field-selector status.phase=Pending`에 결과가 있다면 이 상황을 의심할 수 있다. Pending 상태인 Pod을 `kubectl describe pod`로 조회해 `FailedScheduling` 이벤트의 자원 부족 메시지를 확인하면 원인이 확정된다. 이 경우에는 PDB를 수정하지 말고 노드를 추가해야 한다.

## Pod 중단 컨디션 {#pod-disruption-conditions}

> *이 기능은 쿠버네티스 1.31 릴리스부터 stable이다. 관련 [기능 게이트(feature gate)](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates-removed/)가 제거되었으므로 더 이상 켜거나 끌 수 없다.*

Pod이 [중단](#disruption-classes)으로 곧 삭제될 예정이면, 이를 나타내는 전용 `DisruptionTarget` [컨디션(condition)](./api-initiated-eviction#pod-conditions)이 Pod에 추가된다. 이 컨디션의 `reason` 필드는 Pod 종료 사유를 다음 값 가운데 하나로 함께 나타낸다.

`PreemptionByScheduler`
: 우선순위가 더 높은 새 Pod을 수용하기 위해 스케줄러가 이 Pod을 [선점(preempt)](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#preemption)할 예정이다. 자세한 내용은 [Pod 우선순위와 선점](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)을 참고한다.

`DeletionByTaintManager`
: Pod에 대응하는 톨러레이션이 없는 `NoExecute` 테인트 때문에 Taint Manager(`kube-controller-manager` 안에 있는 노드 수명 주기 컨트롤러의 일부)가 이 Pod을 삭제할 예정이다. [taint 기반 축출](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)을 참고한다.

`EvictionByEvictionAPI`
: [쿠버네티스 API를 통한 축출](./api-initiated-eviction) 대상으로 Pod이 표시되었다.

`DeletionByPodGC`
: 이미 존재하지 않는 노드에 바인딩된 Pod을 [Pod 가비지 컬렉션](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/#pod-garbage-collection)이 삭제할 예정이다.

`TerminationByKubelet`
: [노드 자원 압박에 의한 축출](./node-pressure-eviction), [그레이스풀 노드 셧다운(graceful node shutdown)](./node-shutdown#graceful-node-shutdown), [시스템 크리티컬 Pod](https://kubernetes.io/docs/tasks/administer-cluster/guaranteed-scheduling-critical-addon-pods/)을 위한 선점 가운데 하나 때문에 kubelet이 이 Pod을 종료했다.

그 밖의 중단 상황에서는 Pod에 `DisruptionTarget` 컨디션이 추가되지 않는다. [Pod 컨테이너 제한](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)을 초과해 축출되는 경우가 그 예다. 이런 중단은 Pod 자체가 원인일 가능성이 높아서 재시도해도 다시 일어나기 때문이다.

::: info 참고
Pod 중단 처리는 도중에 멈출 수 있다. 컨트롤 플레인이 같은 Pod의 중단을 이어서 다시 시도할 수도 있지만 보장되지는 않는다. 따라서 Pod에 `DisruptionTarget` 컨디션이 추가되었는데도 실제로는 Pod이 삭제되지 않을 수 있다. 이 경우 일정 시간이 지나면 Pod 중단 컨디션이 제거된다.
:::

Pod 가비지 컬렉터(PodGC)는 Pod을 정리하면서, 종료 페이즈(terminal phase)에 이르지 않은 Pod을 `Failed`로도 표시한다([Pod 가비지 컬렉션](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/#pod-garbage-collection) 참고).

Job(또는 CronJob)을 사용한다면 Pod 중단 컨디션을 Job의 [Pod 실패 정책(Pod failure policy)](https://kubernetes.io/docs/concepts/workloads/controllers/job/#pod-failure-policy)에 활용할 수 있다.

## 클러스터 소유자와 애플리케이션 소유자의 역할 분리 {#role-separation}

클러스터 관리자와 애플리케이션 소유자를 서로의 영역을 깊이 알지 못하는 별개의 역할로 생각하면 도움이 되는 경우가 많다. 이러한 책임 분리는 다음과 같은 상황에서 유용할 수 있다.

- 여러 애플리케이션 팀이 쿠버네티스 클러스터 하나를 공유하고, 역할이 자연스럽게 나뉘는 경우
- 서드파티 도구나 서비스로 클러스터 관리를 자동화하는 경우

PodDisruptionBudget은 두 역할 사이의 인터페이스를 제공해 이러한 역할 분리를 지원한다.

조직에 이러한 책임 분리가 없다면 PodDisruptionBudget이 필요하지 않을 수도 있다.

## 클러스터 전체에 중단을 일으키는 작업의 선택지 {#cluster-wide-options}

클러스터 관리자가 노드나 시스템 소프트웨어 업그레이드처럼 클러스터의 모든 노드에 중단을 일으키는 작업을 해야 한다면, 다음과 같은 선택지가 있다.

- 업그레이드 중 다운타임(downtime) 감수
- 완전한 복제 클러스터로 페일오버(failover)
  - 다운타임은 없지만, 노드를 이중으로 운영하는 비용과 전환을 조율하는 인력의 노력이 모두 클 수 있다.
- 중단을 견디는 애플리케이션 작성과 PodDisruptionBudget 사용
  - 다운타임이 없다.
  - 자원 중복이 최소화된다.
  - 클러스터 관리를 더 많이 자동화할 수 있다.
  - 중단을 견디는 애플리케이션을 작성하기는 까다롭다. 하지만 자발적 중단을 견디게 만드는 작업은 오토스케일링을 지원하는 작업, 비자발적 중단을 견디게 만드는 작업과 상당 부분 겹친다.

## 역자 주 · 적용 {#translator-notes-application}

### 드레인 동작 실습 {#drain-practice}

이 편의 내용은 다음 순서로 실제 클러스터에서 확인할 수 있다. 워커 노드가 두 대 이상인 클러스터를 전제로 한다.

1. **PDB 없는 드레인.** 레플리카가 2개인 Deployment를 배포하고 `kubectl get pod -o wide`로 Pod이 실행 중인 노드를 확인한다. 그중 한 노드에 `kubectl drain <노드> --ignore-daemonsets`를 실행해 드레인이 아무 제약 없이 끝나는지 확인한다. 확인이 끝나면 `kubectl uncordon <노드>`로 노드를 스케줄링 가능 상태로 되돌린다.
2. **PDB 적용 후 드레인.** `minAvailable: 2`인 PDB를 만든다. 1번에서 드레인한 노드는 비어 있으므로 다시 드레인해도 축출할 Pod이 없다. `kubectl get pod -o wide`로 Pod이 실행 중인 노드를 다시 확인하고, 그 노드에 같은 드레인 명령을 실행한다. 이번에는 축출 요청이 거절되고 재시도가 반복된다. 다른 터미널에서 `kubectl get pdb -w`를 실행해 `ALLOWED DISRUPTIONS`가 0에 머물러 있는지 확인한다.
3. **우회 경로 확인.** 드레인이 막혀 있는 동안 `kubectl delete pod <이름>`으로 드레인 대상 노드의 Pod을 직접 삭제한다. PDB가 있어도 삭제는 그대로 처리된다. PDB의 제약을 받는지가 중단의 자발성이 아니라 축출 API 경유 여부로 갈린다는 결론을 이 단계에서 직접 확인할 수 있다.
4. **레플리카 증가로 예산 회복.** `kubectl scale deployment <이름> --replicas=3`으로 레플리카를 3개로 늘린다. 드레인 중인 노드는 cordon 상태이므로 새 Pod은 다른 노드에 배치된다. 새 Pod이 사용 가능 상태가 되면, 드레인 명령을 다시 실행하지 않아도 막혀 있던 드레인이 이어서 진행된다. `kubectl`이 그동안 축출 요청을 계속 재시도하고 있었기 때문이다.

2번에서 드레인이 끝나지 않는 상황이 정상 동작이라는 점이 이 편의 핵심이다. `--timeout`을 지정하지 않으면 `kubectl`은 무기한 기다린다.

### DisruptionTarget 컨디션 기반 원인 확인 {#disruption-target-reasons}

Pod 중단 컨디션의 다섯 가지 `reason` 가운데 세 가지는 이 시리즈의 다른 편과 바로 이어진다. `EvictionByEvictionAPI`는 3편, `TerminationByKubelet`은 5편과 6편, `DeletionByTaintManager`는 5편에서 다룬다. 장애를 분석할 때 Pod에 `DisruptionTarget` 컨디션이 있으면 `reason`부터 확인한다. 어떤 메커니즘이 Pod을 종료했는지 확정한 뒤 다음 단계로 넘어가면 분석이 빨라진다. `reason`은 `kubectl get pod <이름> -o yaml` 출력의 `status.conditions`에서 확인할 수 있다.

<!-- REVIEW-REQUIRED · 경험 슬롯
     직접 실습·검증한 결과가 있으면 아래 블록의 주석을 풀고 1인칭으로 채운다.
     없으면 이 주석 블록째로 삭제한다. 채우지 않은 채 draft를 해제하지 않는다.
> **역자 주 · 적용(경험)**
> <1차 경험을 1인칭으로>
-->

## 다음 편 {#whats-next}

- [2편 PodDisruptionBudget 설정](./pod-disruption-budget)에서는 `minAvailable`과 `maxUnavailable`의 선택 기준, Pod 정상 판정 기준, 비정상 Pod 축출 정책을 다룬다.
- [4편 `kubectl drain` 절차](./kubectl-drain)에서는 이 문서가 예로 든 드레인 명령의 실제 동작과 옵션을 다룬다.
- 롤아웃(rollout) 중에 가용성을 유지하는 방법은 [Deployment 업데이트](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment)를 참고한다.

## 참고 출처 {#references}

**원문이 링크한 출처**

- Kubernetes, Node-pressure Eviction: <https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/>
- Kubernetes, Safely Drain a Node: <https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/>
- Kubernetes, Node Autoscaling: <https://kubernetes.io/docs/concepts/cluster-administration/node-autoscaling/>
- Kubernetes, Assign Memory Resources to Containers and Pods: <https://kubernetes.io/docs/tasks/configure-pod-container/assign-memory-resource/>
- Kubernetes, Run a Stateless Application Using a Deployment: <https://kubernetes.io/docs/tasks/run-application/run-stateless-application-deployment/>
- Kubernetes, Run a Replicated Stateful Application: <https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/>
- Kubernetes, Assigning Pods to Nodes(어피니티와 안티어피니티): <https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity>
- Kubernetes, Running in multiple zones: <https://kubernetes.io/docs/setup/best-practices/multiple-zones/>
- Kubernetes, Pod Priority and Preemption: <https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/>
- Kubernetes, Specifying a Disruption Budget for your Application: <https://kubernetes.io/docs/tasks/run-application/configure-pdb/>
- Kubernetes, API-initiated Eviction: <https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/>
- Kubernetes, Pod Lifecycle: <https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/>
- Kubernetes, Termination of Pods: <https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/>
- Kubernetes, Taints and Tolerations: <https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/>
- Kubernetes, Node Shutdowns(그레이스풀 노드 셧다운): <https://kubernetes.io/docs/concepts/cluster-administration/node-shutdown/#graceful-node-shutdown>
- Kubernetes, Guaranteed Scheduling For Critical Add-On Pods: <https://kubernetes.io/docs/tasks/administer-cluster/guaranteed-scheduling-critical-addon-pods/>
- Kubernetes, Resource Management for Pods and Containers: <https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/>
- Kubernetes, Jobs(Pod 실패 정책): <https://kubernetes.io/docs/concepts/workloads/controllers/job/#pod-failure-policy>
- Kubernetes, Deployments(업데이트): <https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment>
- Kubernetes, Feature Gates (removed): <https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates-removed/>
- Kubernetes API Reference, PodSpec v1 core: <https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.37/#podspec-v1-core>

**역자 검증 출처**

- 원문 최종 수정 커밋: <https://github.com/kubernetes/website/commit/726a7678152a2497e8767ca9ef3539bcd123083b>
- 라이선스 근거, kubernetes/website 루트 LICENSE(CC BY 4.0): <https://github.com/kubernetes/website/blob/main/LICENSE>
- Creative Commons, CC BY 4.0 국문 요약: <https://creativecommons.org/licenses/by/4.0/deed.ko>
- etcd, FAQ(What is failure tolerance?): <https://etcd.io/docs/v3.7/faq/#what-is-failure-tolerance>
