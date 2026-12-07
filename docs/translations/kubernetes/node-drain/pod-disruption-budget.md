---
title: "PodDisruptionBudget 설정 (번역)"
original_title: "Specifying a Disruption Budget for your Application"
date: 2026-12-04
lastmod: 2026-12-04
original_published: 2026-10-27

author: "The Kubernetes Authors"
translator: "Davi"

original_url: "https://kubernetes.io/docs/tasks/run-application/configure-pdb/"
original_lang: "en"
translation_lang: "ko"
translation_fidelity: "restructured"

license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/deed.ko"

description: "PodDisruptionBudget의 minAvailable과 maxUnavailable을 고르는 기준, 백분율 올림 규칙, 정상 Pod 판정과 상태 필드 계산, 비정상 Pod 축출 정책, 컨트롤러가 없는 Pod과 겹치는 셀렉터의 제약, 드레인을 막는 설정을 정리한다."
slug: "pod-disruption-budget"

section: "translations"
category: "kubernetes/node-drain"
tags: [kubernetes, pod, poddisruptionbudget, eviction, high-availability]

order: 2
series: "쿠버네티스 Node Drain"
series_order: 2

status: "wip"
toc: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [translation, research]
  model: ["claude-opus-5-5"]
  review: "reviewing"
---

# PodDisruptionBudget 설정 {#pod-disruption-budget}

> **원문:** [Specifying a Disruption Budget for your Application](https://kubernetes.io/docs/tasks/run-application/configure-pdb/) · The Kubernetes Authors · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)
> 이 문서는 원문을 학습 목적으로 재구성하고 역자 주와 다이어그램을 더했다. 두괄식 종합 결론을 선두에 두고 대응 도형 없는 다이어그램 두 장을 실었다. 문서 본문과 코드 예시는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)을 따른다. 비공식 번역이며 원저작자와 프로젝트의 공인을 받지 않았다. 원문과 번역이 어긋날 경우 원문이 우선한다.
> 원문 시점 2026-10-27(094b800617) · 번역 2026-12-04

## 결론 {#conclusion}

PodDisruptionBudget(PDB)은 레이블 셀렉터 하나와, `minAvailable` 또는 `maxUnavailable` 가운데 하나로 정의한다. 셀렉터는 보호할 애플리케이션을 관리하는 컨트롤러의 `.spec.selector`와 같게 둔다. 두 값을 한 PDB에 함께 지정할 수는 없다.

축출 허용 여부는 **정상(healthy) Pod 수**로 판정한다. 정상 Pod은 `Ready` 컨디션이 `True`인 Pod이다. PDB는 정상 Pod 수가 자신이 요구하는 수 아래로 내려가지 않는 범위에서만 축출을 허용한다. 지금 허용되는 중단 수는 `kubectl get pdb`의 `ALLOWED DISRUPTIONS` 열로 확인한다.

값은 정수나 백분율로 지정하며, 백분율은 정수로 **올림**된다. 그래서 `minAvailable` 백분율은 유지해야 하는 Pod 수를 올리고, `maxUnavailable` 백분율은 중단될 수 있는 Pod 수를 올린다. 뒤의 경우에는 실제 중단이 지정한 비율을 넘을 수 있다.

워크로드 성격에 따라 처방이 다르다. 무상태 프론트엔드에는 `minAvailable` 백분율이, 정족수 기반 애플리케이션에는 `maxUnavailable: 1`이나 정족수 크기의 `minAvailable`이 맞는다. 단일 인스턴스 애플리케이션은 PDB 없이 다운타임을 감수하거나, `maxUnavailable: 0`을 설정하고 운영자와 사전 협의 절차를 맺어 보호한다. 재시작 가능한 배치 잡에는 PDB를 만들지 않는다. 컨트롤러가 관리하는 Pod이라면 레플리카 수 변화를 자동으로 따라가는 `maxUnavailable`을 권장한다.

**자발적 축출을 0으로 만드는 설정**(`maxUnavailable: 0`, `minAvailable: 100%` 등)은 그 Pod이 실행 중인 노드의 드레인을 끝나지 않게 만들며, 이것은 PDB의 의도된 의미다. 기본 비정상 Pod 축출 정책인 `IfHealthyBudget`도 `CrashLoopBackOff` 같은 오작동 Pod 때문에 드레인을 막을 수 있다. `AlwaysAllow`로 바꾸면 실행 중이지만 정상이 아닌 Pod은 PDB 조건과 관계없이 축출된다.

컨트롤러가 관리하지 않는 Pod이나 임의 셀렉터에는 정수 `minAvailable`만 쓸 수 있다. 같은 Pod을 PDB 둘 이상이 선택하면 축출 API는 그 Pod의 축출을 거절한다.

## 개요 {#overview}

> FEATURE STATE: `Kubernetes v1.21 [stable]`

이 문서는 애플리케이션이 동시에 겪는 중단의 수를 제한하는 방법을 설명한다. 중단의 수를 제한하면 클러스터 관리자가 클러스터의 노드를 관리할 수 있도록 허용하면서도 애플리케이션의 가용성을 높일 수 있다.

## 사전 준비 {#before-you-begin}

쿠버네티스 서버 버전은 v1.21 이상이어야 한다. 버전을 확인하려면 `kubectl version`을 실행한다.

- 고가용성이 필요한 애플리케이션을 쿠버네티스 클러스터에서 운영하는 애플리케이션 소유자여야 한다.
- [복제된 무상태 애플리케이션](https://kubernetes.io/docs/tasks/run-application/run-stateless-application-deployment/)이나 [복제된 상태 저장 애플리케이션](https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/)을 배포하는 방법을 알아야 한다.
- [Pod 중단](./disruptions)에 관한 문서를 읽어 두어야 한다.
- 클러스터 소유자나 서비스 제공자에게 PodDisruptionBudget을 지키는지 확인해야 한다.

## PodDisruptionBudget을 이용한 애플리케이션 보호 절차 {#protecting-an-application-with-a-poddisruptionbudget}

1. PodDisruptionBudget(PDB)으로 보호할 애플리케이션을 정한다.
2. 애플리케이션이 중단에 어떻게 반응하는지 검토한다.
3. PDB 정의를 YAML 파일로 작성한다.
4. YAML 파일로 PDB 객체를 만든다.

## 보호할 애플리케이션 식별 {#identify-an-application-to-protect}

PDB로 보호하는 가장 흔한 경우는 쿠버네티스 내장 컨트롤러 가운데 하나로 지정한 애플리케이션이다.

- Deployment
- ReplicationController
- ReplicaSet
- StatefulSet

이 경우 컨트롤러의 `.spec.selector`를 기록해 둔다. 같은 셀렉터를 PDB의 `.spec.selector`에 넣는다.

버전 1.15부터 PDB는 [scale 서브리소스(subresource)](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#scale-subresource)가 활성화된 사용자 정의 컨트롤러를 지원한다.

위 컨트롤러가 관리하지 않는 Pod이나 임의의 Pod 집합에도 PDB를 쓸 수 있다. 다만 [임의의 워크로드와 임의의 셀렉터](#arbitrary-controllers-and-selectors)에서 설명하는 제약이 있다.

## 애플리케이션의 중단 대응 검토 {#think-about-how-your-application-reacts-to-disruptions}

자발적 중단으로 짧은 시간 동안 동시에 내려가도 되는 인스턴스 수를 정한다.

- 무상태 프론트엔드
  - 우려: 서비스 처리 용량이 10%보다 많이 줄면 안 된다.
    - 해법: 예를 들어 `minAvailable`이 90%인 PDB를 쓴다.
- 단일 인스턴스 상태 저장 애플리케이션
  - 우려: 나와 협의하지 않고 이 애플리케이션을 종료하면 안 된다.
    - 가능한 해법 1: PDB를 쓰지 않고 가끔 생기는 다운타임(downtime)을 감수한다.
    - 가능한 해법 2: `maxUnavailable=0`인 PDB를 설정한다. 그리고 클러스터 운영자가 종료 전에 애플리케이션 소유자와 협의해야 한다는 합의를 쿠버네티스 바깥에서 맺어 둔다. 클러스터 운영자가 연락해 오면 다운타임에 대비한 다음, 중단을 받아들일 준비가 됐다는 표시로 PDB를 삭제한다. 작업이 끝나면 PDB를 다시 만든다.
- Consul, ZooKeeper, etcd 같은 다중 인스턴스 상태 저장 애플리케이션
  - 우려: 인스턴스 수를 정족수(quorum) 아래로 줄이면 안 된다. 그러면 쓰기가 실패한다.
    - 가능한 해법 1: `maxUnavailable`을 1로 설정한다(애플리케이션 규모가 달라져도 동작한다).
    - 가능한 해법 2: `minAvailable`을 정족수 크기로 설정한다(예: 규모가 5이면 3). 한 번에 더 많은 중단을 허용한다.
- 재시작 가능한 배치 잡
  - 우려: 자발적 중단이 일어나도 잡이 완료되어야 한다.
    - 가능한 해법: PDB를 만들지 않는다. Job 컨트롤러가 대체 Pod을 만든다.

### 백분율 지정 시 올림 규칙 {#rounding-logic-when-specifying-percentages}

`minAvailable`과 `maxUnavailable`의 값은 정수나 백분율로 지정할 수 있다.

- 정수를 지정하면 Pod 수를 뜻한다. 예를 들어 `minAvailable`을 10으로 설정하면 중단 중에도 항상 Pod 10개가 사용 가능해야 한다.
- 값을 백분율 문자열(예: `"50%"`)로 지정하면 전체 Pod에 대한 비율을 뜻한다. 예를 들어 `minAvailable`을 `"50%"`로 설정하면 중단 중에도 Pod의 50% 이상이 사용 가능 상태를 유지한다.

백분율로 지정한 값은 정확한 Pod 수로 떨어지지 않을 수 있다. 예를 들어 Pod이 7개이고 `minAvailable`을 `"50%"`로 설정하면, 사용 가능해야 하는 Pod이 3개인지 4개인지 바로 알기 어렵다. 쿠버네티스는 가장 가까운 정수로 올림하므로 이 경우에는 Pod 4개가 사용 가능해야 한다. `maxUnavailable`을 백분율로 지정하면 쿠버네티스는 중단될 수 있는 Pod 수를 올림한다. 그래서 실제 중단이 지정한 `maxUnavailable` 비율을 넘을 수 있다. 이 동작을 제어하는 [코드](https://github.com/kubernetes/kubernetes/blob/23be9587a0f8677eb8091464098881df939c44a9/pkg/controller/disruption/disruption.go#L539)를 직접 확인할 수 있다.

## PodDisruptionBudget 정의 {#specifying-a-poddisruptionbudget}

`PodDisruptionBudget`에는 필드가 세 개 있다.

- 적용 대상 Pod 집합을 지정하는 레이블 셀렉터 `.spec.selector`. 반드시 지정해야 하는 필드다.
- `.spec.minAvailable`. 축출이 일어나 축출된 Pod이 빠진 뒤에도 그 집합에서 여전히 사용 가능해야 하는 Pod 수를 나타낸다. `minAvailable`은 절댓값이나 백분율로 지정한다.
- `.spec.maxUnavailable`. 축출 뒤 그 집합에서 사용할 수 없어도 되는 Pod 수를 나타낸다. 절댓값이나 백분율로 지정한다.

::: info 참고
빈 셀렉터(`{}`)는 네임스페이스의 모든 Pod을 선택한다.
:::

::: warning 주의
같은 Pod을 선택하는 PDB 셀렉터를 겹쳐 쓰면 안 된다. Pod 하나가 PodDisruptionBudget 둘 이상에 선택되면 [축출 API](./api-initiated-eviction)는 그 Pod의 축출을 거절한다. 셀렉터 중복은 PDB 사이를 짧게, 의도적으로 옮기는 경우를 제외하면 지원하지 않는다([임의의 워크로드와 임의의 셀렉터](#arbitrary-controllers-and-selectors) 참고).
:::

한 `PodDisruptionBudget`에는 `maxUnavailable`과 `minAvailable` 가운데 하나만 지정할 수 있다. `maxUnavailable`은 선택한 Pod 모두를 같은 컨트롤러가 관리하는 경우에만 축출 제어에 쓸 수 있다. 아래 예에서 "의도한 레플리카 수(desired replicas)"는 `PodDisruptionBudget`이 선택하는 Pod을 관리하는 컨트롤러의 `scale`을 뜻한다.

예 1: `minAvailable`이 5이면, 축출 뒤에도 PodDisruptionBudget의 `selector`가 선택한 Pod 가운데 [정상](#healthiness-of-a-pod) Pod이 5개 이상 남는 한 축출을 허용한다.

예 2: `minAvailable`이 30%이면, 의도한 레플리카 수의 30% 이상이 정상인 한 축출을 허용한다.

예 3: `maxUnavailable`이 5이면, 의도한 전체 레플리카 가운데 비정상 레플리카가 5개 이하인 한 축출을 허용한다.

예 4: `maxUnavailable`이 30%이면, 비정상 레플리카 수가 의도한 전체 레플리카 수의 30%를 가장 가까운 정수로 올림한 값을 넘지 않는 한 축출을 허용한다. 의도한 레플리카가 하나뿐이어도 그 하나의 중단은 허용되므로, 실질적인 사용 불가 비율은 100%가 된다.

일반적으로는 컨트롤러 하나가 관리하는 Pod 집합 하나에 예산 하나를 쓴다. ReplicaSet 하나나 StatefulSet 하나에 속한 Pod이 그런 집합의 예다.

::: info 참고
중단 예산은 지정한 수나 비율의 Pod이 항상 실행되고 있다고 완전히 보장하지 않는다. 예를 들어 Pod 집합이 예산에 지정한 최소 크기에 있을 때, 그 집합의 Pod이 실행 중인 노드에 장애가 나면 사용 가능한 Pod 수가 지정한 크기 아래로 떨어진다. 예산은 자발적 축출만 막을 수 있으며, 사용할 수 없게 되는 모든 원인을 막지는 못한다.
:::

`maxUnavailable`을 0% 또는 0으로 설정하거나, `minAvailable`을 100% 또는 레플리카 수로 설정하면 자발적 축출을 하나도 허용하지 않는다는 뜻이 된다. ReplicaSet 같은 워크로드 객체에 자발적 축출을 0으로 설정하면, 그 Pod 가운데 하나라도 실행 중인 노드는 [드레인](./kubectl-drain)을 성공적으로 마칠 수 없다. 축출할 수 없는 Pod이 실행 중인 노드를 드레인하려고 하면 드레인은 끝나지 않는다. 이것은 `PodDisruptionBudget`의 의미상 허용되는 동작이다.

아래는 PodDisruptionBudget의 예다. 두 예 모두 레이블이 `app: zookeeper`인 Pod을 선택한다.

`minAvailable`을 사용한 PDB 예:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: zk-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: zookeeper
```

`maxUnavailable`을 사용한 PDB 예:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: zk-pdb
spec:
  maxUnavailable: 1
  selector:
    matchLabels:
      app: zookeeper
```

예를 들어 위의 `zk-pdb` 객체가 크기 3인 StatefulSet의 Pod을 선택한다면, 두 명세는 정확히 같은 의미다. 대응하는 컨트롤러의 레플리카 수 변화를 자동으로 따라가므로 `maxUnavailable` 사용을 권장한다.

## PDB 객체 생성 {#create-the-pdb-object}

kubectl로 PDB 객체를 만들거나 갱신할 수 있다.

```shell
kubectl apply -f mypdb.yaml
```

## PDB 상태 확인 {#check-the-status-of-the-pdb}

![PodDisruptionBudget 상태 계산 다이어그램. 정수 minAvailable, 백분율 minAvailable, maxUnavailable 각각에서 expectedPods와 desiredHealthy를 구하는 방식을 보인다. currentHealthy에서 desiredHealthy를 뺀 disruptionsAllowed가 0보다 크면 축출을 허용하고 0이면 거절하는 흐름과, 백분율 올림 예시 두 개를 함께 표시한다.](./_embeds/img/pod-disruption-budget/pdb_status_calculation.svg)

*이 그림은 원문이 명세, 올림 규칙, 상태 확인 절에 나누어 서술한 계산 과정을 한 장으로 종합한 것이다(논리적 추론에 따른 배치). 대응하는 단일 도형은 원문에 없다.*

kubectl로 PDB가 생성되었는지 확인한다.

네임스페이스에 레이블이 `app: zookeeper`인 Pod이 실제로 없다면 다음과 비슷한 결과가 나온다.

```shell
kubectl get poddisruptionbudgets
```

```
NAME     MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
zk-pdb   2               N/A               0                     7s
```

일치하는 Pod이 있다면(예: 3개) 다음과 비슷한 결과가 나온다.

```shell
kubectl get poddisruptionbudgets
```

```
NAME     MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
zk-pdb   2               N/A               1                     7s
```

`ALLOWED DISRUPTIONS` 값이 0이 아니라면 중단 컨트롤러(disruption controller)가 Pod을 확인하고, 일치하는 Pod 수를 세고, PDB 상태를 갱신했다는 뜻이다.

다음 명령으로 PDB 상태를 더 자세히 볼 수 있다.

```shell
kubectl get poddisruptionbudgets zk-pdb -o yaml
```

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  annotations:
…
  creationTimestamp: "2020-03-04T04:22:56Z"
  generation: 1
  name: zk-pdb
…
status:
  currentHealthy: 3
  desiredHealthy: 2
  disruptionsAllowed: 1
  expectedPods: 3
  observedGeneration: 1
```

> **역자 주 · 보충**
> `status`의 값은 kube-controller-manager 안의 중단 컨트롤러가 다음 규칙으로 계산한다([원문이 링크한 코드](https://github.com/kubernetes/kubernetes/blob/23be9587a0f8677eb8091464098881df939c44a9/pkg/controller/disruption/disruption.go#L539)).
>
> - `expectedPods`: 의도한 Pod 수. `maxUnavailable`이나 백분율 `minAvailable`을 쓰면 Pod을 관리하는 컨트롤러의 scale로 구한다. 정수 `minAvailable`을 쓰면 셀렉터에 일치하는 Pod 수를 그대로 쓴다.
> - `desiredHealthy`: 유지해야 하는 정상 Pod 수. 정수 `minAvailable`이면 그 값이다. 백분율 `minAvailable`이면 `expectedPods`에 비율을 곱해 올림한 값이다. `maxUnavailable`이면 `expectedPods`에서 `maxUnavailable`(백분율이면 올림한 값)을 뺀 값이며, 0보다 작으면 0이다.
> - `currentHealthy`: 지금 정상인 Pod 수. 판정 기준은 아래 [Pod 정상 판정](#healthiness-of-a-pod)이다.
> - `disruptionsAllowed`: `currentHealthy`에서 `desiredHealthy`를 뺀 값이다. 결과가 0 이하이거나 `expectedPods`가 0 이하면 0이 된다. `kubectl get pdb`의 `ALLOWED DISRUPTIONS` 열이 이 값이다.
>
> 원문 예시는 Pod 3개에 `minAvailable: 2`이므로 `desiredHealthy`가 2, `currentHealthy`가 3이고 `disruptionsAllowed`는 1이다. 일치하는 Pod이 없을 때 `ALLOWED DISRUPTIONS`가 0으로 나온 것도 같은 규칙 때문이다.

### Pod 정상 판정 {#healthiness-of-a-pod}

현재 구현은 `.status.conditions`에 `type="Ready"`이고 `status="True"`인 항목이 있는 Pod을 정상 Pod으로 본다. 이런 Pod은 PDB 상태의 `.status.currentHealthy` 필드로 집계한다.

## 비정상 Pod 축출 정책 {#unhealthy-pod-eviction-policy}

> *이 기능은 쿠버네티스 1.31 릴리스부터 stable이다. 관련 [기능 게이트(feature gate)](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates-removed/)가 제거되었으므로 더 이상 켜거나 끌 수 없다.*

![비정상 Pod 축출 정책 판정 다이어그램. Pending, Succeeded, Failed 페이즈의 Pod은 항상 축출 대상이다. 정상인 Running Pod은 예산 판정을 따른다. 정상이 아닌 Running Pod은 IfHealthyBudget이면 currentHealthy가 desiredHealthy 이상일 때만 축출되고, AlwaysAllow면 PDB 조건과 관계없이 축출된다.](./_embeds/img/pod-disruption-budget/unhealthy_pod_eviction_policy.svg)

*이 그림은 원문이 정책 정의와 참고 상자로 서술한 판정 순서를 한 장으로 종합한 것이다(논리적 추론에 따른 배치). 대응하는 단일 도형은 원문에 없다.*

> **역자 주 · 검증**
> 이 정책을 제어하던 기능 게이트 `PDBUnhealthyPodEvictionPolicy`는 v1.26에서 알파(기본 비활성), v1.27부터 v1.30까지 베타(기본 활성), v1.31부터 v1.32까지 stable이었다([제거된 기능 게이트 목록](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates-removed/)). 따라서 v1.26 클러스터에서는 게이트를 켜야 `.spec.unhealthyPodEvictionPolicy`를 쓸 수 있고, v1.25 이하 클러스터에는 이 정책이 없다.

애플리케이션을 보호하는 PodDisruptionBudget은 정상 Pod의 축출을 허용하지 않는 방식으로, `.status.currentHealthy` 수가 `.status.desiredHealthy`에 지정된 수 아래로 내려가지 않게 보장한다. `.spec.unhealthyPodEvictionPolicy`를 사용하면 비정상 Pod을 축출 대상으로 고려하는 기준도 정의할 수 있다. 정책을 지정하지 않았을 때의 기본 동작은 `IfHealthyBudget` 정책에 해당한다.

정책:

`IfHealthyBudget`
: 실행 중(`.status.phase="Running"`)이지만 아직 정상이 아닌 Pod은 보호 대상 애플리케이션이 중단 상태가 아닐 때(`.status.currentHealthy`가 `.status.desiredHealthy` 이상일 때)만 축출할 수 있다.
: 이 정책은 이미 중단된 애플리케이션의 실행 중인 Pod이 정상이 될 기회를 최대한 보장한다. 그 대신 노드 드레인에는 불리하다. PDB가 보호하는 오작동 애플리케이션 때문에 드레인이 막힐 수 있다. 구체적으로는 버그나 잘못된 설정으로 `CrashLoopBackOff` 상태인 Pod이 있는 애플리케이션이나, `Ready` 컨디션을 보고하지 못하는 Pod이 그런 경우다.

`AlwaysAllow`
: 실행 중(`.status.phase="Running"`)이지만 아직 정상이 아닌 Pod을 중단된 Pod으로 간주하며, PDB의 조건 충족 여부와 관계없이 축출할 수 있다.
: 이 정책에서는 중단된 애플리케이션에서 정상이 될 수도 있었던 실행 중인 Pod이 그 기회를 얻지 못할 수 있다. 이 정책을 쓰면 클러스터 관리자가 PDB가 보호하는 오작동 애플리케이션을 쉽게 축출할 수 있다. 구체적으로는 버그나 잘못된 설정으로 `CrashLoopBackOff` 상태인 Pod이 있는 애플리케이션이나, `Ready` 컨디션을 보고하지 못하는 Pod이 그런 경우다.

::: info 참고
`Pending`, `Succeeded`, `Failed` 페이즈의 Pod은 항상 축출 대상으로 고려한다.
:::

## 임의의 워크로드와 임의의 셀렉터 {#arbitrary-controllers-and-selectors}

내장 워크로드 리소스(Deployment, ReplicaSet, StatefulSet, ReplicationController)나 `scale` [서브리소스](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/#advanced-features-and-flexibility)를 구현한 [사용자 정의 리소스(custom resource)](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/)에만 PDB를 쓰고, PDB 셀렉터가 Pod을 소유한 리소스의 셀렉터와 정확히 일치한다면 이 절은 건너뛰어도 된다.

다른 리소스나 "오퍼레이터(operator)"가 관리하는 Pod, 또는 컨트롤러 없이 단독으로 만든 Pod(bare pod)에도 PDB를 쓸 수 있다. 다만 다음 제약이 있다.

- `.spec.maxUnavailable`은 쓸 수 없고 `.spec.minAvailable`만 쓸 수 있다.
- `.spec.minAvailable`에는 백분율이 아닌 정수만 쓸 수 있다.

지원되는 소유 리소스가 없으면 쿠버네티스가 전체 Pod 수를 알아낼 수 없으므로, 그 밖의 가용성 설정은 쓸 수 없다.

워크로드 리소스에 속한 Pod의 부분집합이나 상위집합을 선택하는 셀렉터를 쓸 수 있다. 같은 네임스페이스의 다른 PodDisruptionBudget과 겹치지 않는 셀렉터를 우선 사용한다.

::: warning 주의
Pod 하나가 PodDisruptionBudget 둘 이상에 선택되면 축출 API는 그 Pod의 축출을 허용하지 않는다. 쿠버네티스는 같은 Pod을 계속 보호하는 수단으로 PDB를 겹쳐 쓰는 구성을 지원하지 않는다.
:::

의도적인 예외가 하나 있다. Pod을 한 PDB에서 다른 PDB로 옮기는 동안 셀렉터가 잠깐 겹치는 짧은 이전 기간이다. 이 기간에는 그 Pod을 선택하는 PDB가 하나만 남을 때까지 축출 API로 그 Pod을 축출할 수 없다. 이때도 일치하는 PDB는 각각 Pod을 선택하고 자기 상태를 갱신한다.

## 역자 주 · 적용 {#translator-notes-application}

### 백분율 올림 확인 {#rounding-practice}

다음 순서로 백분율 올림과 PDB 상태 값을 직접 확인할 수 있다. 명령의 `pdb`는 `poddisruptionbudgets`의 [축약 이름](https://kubernetes.io/docs/reference/kubectl/overview/)이다.

1. **`minAvailable` 백분율.** 레플리카가 7개인 Deployment를 배포하고, 같은 셀렉터에 `minAvailable: "50%"`를 지정한 PDB를 만든다. 모든 Pod이 정상이 되면 `kubectl get pdb <이름> -o yaml`의 `status`에서 `desiredHealthy`가 4(3.5를 올림), `disruptionsAllowed`가 3인지 확인한다.
2. **`maxUnavailable` 백분율.** PDB의 `minAvailable`을 지우고 `maxUnavailable: "10%"`를 지정해 다시 적용한다. 7의 10%인 0.7이 1로 올림되므로 `desiredHealthy`는 6, `disruptionsAllowed`는 1이 된다. Pod 1개는 전체의 약 14%이므로 지정한 10%를 넘는다.
3. **레플리카 1개.** Deployment를 레플리카 1개로 줄인다. 1의 10%인 0.1도 1로 올림되므로 `desiredHealthy`는 0, `disruptionsAllowed`는 1이 된다. 원문 예 4가 말하는 실질 사용 불가 비율 100% 상태다.

### 비정상 Pod 축출 정책 확인 {#unhealthy-policy-practice}

워커 노드가 두 대 이상인 클러스터에서 다음 순서로 기본 정책과 `AlwaysAllow`의 차이를 확인할 수 있다.

1. **정상이 되지 않는 Pod 배포.** readinessProbe가 항상 실패하도록 설정한 Deployment를 레플리카 2개로 배포한다. 예를 들어 존재하지 않는 경로를 `httpGet`으로 검사하게 하면 Pod은 `Running`이지만 `Ready`가 되지 않는다.
2. **기본 정책에서 드레인.** `minAvailable: 1`인 PDB를 만든다. 정상 Pod이 없으므로 `currentHealthy`가 0이고, 애플리케이션은 이미 중단 상태로 판정된다. Pod이 실행 중인 노드에 `kubectl drain <노드> --ignore-daemonsets`를 실행하면 축출 요청이 거절되고 재시도가 반복된다.
3. **`AlwaysAllow`로 변경.** 다른 터미널에서 `kubectl patch pdb <이름> --type=merge -p '{"spec":{"unhealthyPodEvictionPolicy":"AlwaysAllow"}}'`를 실행한다. 정상이 아닌 `Running` Pod은 PDB 조건과 관계없이 축출되므로, 막혀 있던 드레인이 이어서 진행된다.

<!-- REVIEW-REQUIRED · 경험 슬롯
     직접 실습·검증한 결과가 있으면 아래 블록의 주석을 풀고 1인칭으로 채운다.
     없으면 이 주석 블록째로 삭제한다. 채우지 않은 채 draft를 해제하지 않는다.
> **역자 주 · 적용(경험)**
> <1차 경험을 1인칭으로>
-->

## 다음 편 {#whats-next}

- [3편 축출 API와 Pod 종료](./api-initiated-eviction)에서는 축출 요청이 이 문서의 PDB 판정을 거쳐 승인되거나 거절되는 과정과 응답 코드, 승인된 Pod이 종료되는 절차를 다룬다.
- [4편 `kubectl drain` 절차](./kubectl-drain)에서는 드레인이 축출 거절을 만났을 때의 재시도 동작과 옵션을 다룬다.

## 참고 출처 {#references}

**원문이 링크한 출처**

- Kubernetes, Run a Stateless Application Using a Deployment: <https://kubernetes.io/docs/tasks/run-application/run-stateless-application-deployment/>
- Kubernetes, Run a Replicated Stateful Application: <https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/>
- Kubernetes, Disruptions: <https://kubernetes.io/docs/concepts/workloads/pods/disruptions/>
- Kubernetes, Extend the Kubernetes API with CustomResourceDefinitions: <https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/>
- Kubernetes, Custom Resources(고급 기능과 유연성): <https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/#advanced-features-and-flexibility>
- kubernetes/kubernetes, pkg/controller/disruption/disruption.go: <https://github.com/kubernetes/kubernetes/blob/23be9587a0f8677eb8091464098881df939c44a9/pkg/controller/disruption/disruption.go#L539>
- Kubernetes, Feature Gates (removed): <https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates-removed/>

**역자 검증 출처**

- 원문 최종 수정 커밋: <https://github.com/kubernetes/website/commit/094b80061739d6510990d1c5e4eaa2cfe2558a0c>
- 라이선스 근거, kubernetes/website 루트 LICENSE(CC BY 4.0): <https://github.com/kubernetes/website/blob/main/LICENSE>
- Creative Commons, CC BY 4.0 국문 요약: <https://creativecommons.org/licenses/by/4.0/deed.ko>
- Kubernetes, kubectl 리소스 타입과 축약 이름: <https://kubernetes.io/docs/reference/kubectl/overview/>
