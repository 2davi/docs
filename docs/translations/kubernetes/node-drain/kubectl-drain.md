---
title: "kubectl drain 절차 (번역)"
original_title: "Safely Drain a Node"
date: 2026-12-07
lastmod: 2026-12-07
original_published: 2026-06-06

author: "The Kubernetes Authors"
translator: "Davi"

original_url: "https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/"
original_lang: "en"
translation_lang: "ko"
translation_fidelity: "restructured"

license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/deed.ko"

description: "kubectl drain이 노드를 스케줄링 불가로 표시하고 Pod을 축출하는 동작, 미러 Pod·DaemonSet Pod·emptyDir Pod·컨트롤러 없는 Pod의 처리 규칙과 옵션 전체, 노드를 비우고 되돌리는 절차, 병렬 드레인에서 PDB가 지켜지는 방식을 정리한다."
slug: "kubectl-drain"

section: "translations"
category: "kubernetes/node-drain"
tags: [kubernetes, node, drain, kubectl, cordon, poddisruptionbudget]

order: 4
series: "쿠버네티스 Node Drain"
series_order: 4

status: "wip"
toc: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [translation, research]
  model: ["claude-opus-5-5"]
  review: "reviewing"
---

# `kubectl drain` 절차 {#kubectl-drain}

> **원문:** [Safely Drain a Node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/) · [kubectl drain](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_drain/) · The Kubernetes Authors · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)
> 이 문서는 원문을 학습 목적으로 재구성하고 역자 주와 다이어그램을 더했다. 두 원문을 합본해 노드 하나를 드레인하는 작업 순서(준비, 드레인 동작, 실행, 옵션, 병렬 드레인, 축출 API)로 절을 다시 배치했고, kubectl drain 레퍼런스에서는 모든 kubectl 명령이 공유하는 전역 옵션 표(Parent Options Inherited)를 옮기지 않았다. 두괄식 종합 결론을 선두에 두고, 레퍼런스의 워크플로 그림을 다시 그렸으며 대응 도형 없는 다이어그램 두 장을 실었다. 문서 본문과 코드 예시는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)을 따른다. 비공식 번역이며 원저작자와 프로젝트의 공인을 받지 않았다. 원문과 번역이 어긋날 경우 원문이 우선한다.
> 원문 시점 Safely Drain a Node 2026-06-06(e8108b1e22) · kubectl drain 2026-08-26(43d4354c0d) · 번역 2026-12-07

## 결론 {#conclusion}

`kubectl drain`은 노드를 유지보수하기 전에 그 노드의 Pod을 안전하게 내보내는 명령이다. 이 명령은 먼저 노드를 스케줄링 불가(unschedulable)로 표시해 새 Pod이 들어오지 못하게 하고, 그다음 노드의 Pod을 축출한다. 축출이므로 각 Pod은 유예 기간 안에서 그레이스풀하게 종료되고, PodDisruptionBudget(PDB)이 허용하는 만큼만 중단된다. API 서버가 축출을 지원하지 않거나 `--disable-eviction`을 주면 일반 삭제를 쓰며, 이때는 PDB를 확인하지 않는다.

노드의 모든 Pod이 축출 대상은 아니다. 미러 Pod은 API 서버로 삭제할 수 없으므로 건너뛴다. DaemonSet이 관리하는 Pod이 있으면 `--ignore-daemonsets` 없이는 진행하지 않으며, 이 옵션을 주어도 DaemonSet Pod은 삭제하지 않는다. 컨트롤러가 없는 Pod이 하나라도 있으면 `--force` 없이는 어떤 Pod도 삭제하지 않고, emptyDir을 쓰는 Pod이 있으면 `--delete-emptydir-data` 없이는 진행하지 않는다.

명령이 오류 없이 끝나면 노드의 전원을 끄거나 가상 머신을 삭제해도 안전하다. 노드를 클러스터에 남겨 두었다면 유지보수가 끝난 뒤 `kubectl uncordon`으로 스케줄링을 다시 연다. 서로 다른 노드에 대한 드레인을 병렬로 실행해도 PDB는 지켜지며, 예산을 넘는 축출은 막힌다.

## 개요 {#overview}

이 문서는 [노드](https://kubernetes.io/docs/concepts/architecture/nodes/)를 안전하게 드레인하는 방법을 보여 준다. 필요하면 정의해 둔 PodDisruptionBudget을 지키면서 드레인할 수 있다.

## 사전 준비 {#before-you-begin}

이 작업은 다음 두 전제 조건 가운데 하나를 충족했다고 가정한다.

1. 노드를 드레인하는 동안 애플리케이션의 고가용성이 필요하지 않다.
2. [PodDisruptionBudget](./disruptions) 개념을 읽었고, PodDisruptionBudget이 필요한 애플리케이션에 [PodDisruptionBudget을 설정](./pod-disruption-budget)했다.

## 중단 예산 설정(선택 사항) {#configure-poddisruptionbudget}

유지보수 중에도 워크로드의 가용성을 유지하려면 [PodDisruptionBudget](./disruptions)을 설정할 수 있다.

드레인할 노드에서 실행 중이거나 실행될 수 있는 애플리케이션 가운데 가용성이 중요한 것이 있다면, 먼저 [PodDisruptionBudget을 설정](./pod-disruption-budget)한 다음 이 문서의 절차를 이어서 따른다.

노드를 드레인하는 동안 오작동하는 애플리케이션도 축출할 수 있도록 PodDisruptionBudget의 [비정상 Pod 축출 정책](./pod-disruption-budget#unhealthy-pod-eviction-policy)을 `AlwaysAllow`로 설정하는 방식을 권장한다. 기본 동작에서는 애플리케이션 Pod이 [정상](./pod-disruption-budget#healthiness-of-a-pod) 상태가 될 때까지 기다린 뒤에야 드레인이 진행된다.

## `kubectl drain` 동작 {#synopsis}

![드레인의 Pod 처리 판정 다이어그램. kubectl drain은 노드를 스케줄링 불가로 표시한 뒤 노드의 Pod을 분류한다. DaemonSet이 관리하는 Pod은 --ignore-daemonsets가 없으면 드레인을 거부하고, 있으면 건너뛰어 노드에 남긴다. 미러 Pod은 항상 건너뛴다. emptyDir을 쓰는 Pod은 --delete-emptydir-data가, 컨트롤러가 없는 Pod은 --force가 없으면 드레인을 거부한다. 처리 대상이 된 Pod은 축출 API로 PDB를 지키며 축출하고, --disable-eviction을 주거나 API 서버가 축출을 지원하지 않으면 PDB를 확인하지 않는 삭제를 쓴다.](./_embeds/img/kubectl-drain/drain_pod_handling.svg)

*이 그림은 원문이 개요 문단과 옵션 표에 나눠 서술한 Pod 처리 규칙을 한 장으로 종합한 것이다(논리적 추론에 따른 배치). 네 판정의 순서와 거부 뒤의 노드 상태는 kubectl v1.37 소스로 확인했다. 원문의 워크플로 그림은 이 판정을 한 단계로만 나타내며, 대응하는 단일 도형은 원문에 없다.*

`kubectl drain`은 유지보수에 대비해 노드를 드레인하는 명령이다.

지정한 노드는 새 Pod이 들어오지 않도록 스케줄링 불가로 표시된다. API 서버가 [축출](./disruptions)을 지원하면 `drain`은 Pod을 축출하고, 지원하지 않으면 일반 `DELETE`로 Pod을 삭제한다. `drain`은 미러 Pod(mirror Pod)을 뺀 모든 Pod을 축출하거나 삭제한다. 미러 Pod은 API 서버를 통해 삭제할 수 없기 때문이다. DaemonSet이 관리하는 Pod이 있으면 `drain`은 `--ignore-daemonsets` 없이는 진행하지 않으며, 어느 경우든 DaemonSet이 관리하는 Pod은 삭제하지 않는다. 그런 Pod은 DaemonSet 컨트롤러가 즉시 대체하며, DaemonSet 컨트롤러는 스케줄링 불가 표시를 무시하기 때문이다. 미러 Pod을 제외하고, ReplicationController, ReplicaSet, DaemonSet, StatefulSet, Job 가운데 어느 것도 관리하지 않는 Pod이 하나라도 있으면 `--force`를 쓰지 않는 한 `drain`은 어떤 Pod도 삭제하지 않는다. Pod 하나 이상을 관리하는 리소스가 없어진 경우에도 `--force`를 쓰면 삭제를 진행한다.

`drain`은 그레이스풀 종료를 기다린다. 명령이 끝나기 전에는 그 머신에서 작업하지 않아야 한다.

노드를 다시 서비스에 투입할 준비가 되면 `kubectl uncordon`을 쓴다. 이 명령은 노드를 다시 스케줄링 가능 상태로 만든다.

<!-- IMG-SLOT 1 | 원문: https://kubernetes.io/images/docs/kubectl_drain.svg | 내용: kubectl drain의 호출 순서를 그린 시퀀스 그림(cordon, Pod 목록 조회와 거르기, Pod마다 삭제 호출)
     처리: redraw-svg. 라벨을 모두 옮기고 장식 이미지(터미널 아이콘, 쿠버네티스 로고)는 뺐다
     redraw 시: ./_embeds/img/kubectl-drain/kubectl_drain_workflow.svg (svg-doc-diagrams 스킬) -->

![kubectl drain 워크플로 시퀀스 다이어그램. kubectl drain NODE를 실행하면 RunCordonOrUncordon 단계에서 API 서버에 cordon NODE를 보내 노드를 스케줄링 불가로 표시한다. GetPodsForDeletion 단계에서 노드의 Pod 전체를 조회해 podList를 받고, 미러 Pod과 DaemonSet이 관리하는 Pod을 거른다. deletePods 단계에서는 Pod마다 API를 한 번씩 호출해 첫 번째 Pod부터 N번째 Pod까지 삭제를 요청하고, 그 요청이 kubelet까지 이어진다.](./_embeds/img/kubectl-drain/kubectl_drain_workflow.svg)

*원문 레퍼런스의 워크플로 그림([kubectl_drain.svg](https://kubernetes.io/images/docs/kubectl_drain.svg))을 다시 그리고 라벨을 옮긴 것이다. 원문 그림의 터미널 아이콘과 쿠버네티스 로고는 옮기지 않았다.*

> **역자 주 · 검증**
> 원문 그림을 현재 kubectl 소스(v1.37.0)와 비교하면 세 가지가 다르다. 첫째, Pod을 거르는 단계는 미러 Pod과 DaemonSet Pod 외에 emptyDir을 쓰는 Pod과 컨트롤러가 없는 Pod도 판정한다(이 절 첫머리의 Pod 처리 판정 그림). 둘째, Pod을 내보내는 단계는 API 서버가 축출을 지원하면 `evictPods`로 축출을 요청하며, `deletePods`의 삭제는 `--disable-eviction`을 주거나 축출을 지원하지 않을 때만 쓴다([`drain/drain.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubectl/pkg/drain/drain.go)). 셋째, API 서버에서 kubelet으로 가는 화살표는 API 서버가 kubelet을 직접 호출한다는 뜻이 아니다. kubelet이 API 서버에서 Pod의 삭제 표시를 감지해 종료를 시작한다([3편 승인 뒤 삭제 단계](./api-initiated-eviction#eviction-deletion-steps)).

명령 형식은 다음과 같다.

```shell
kubectl drain NODE
```

> **역자 주 · 보충**
> 미러 Pod은 kubelet이 스태틱 Pod(static Pod)마다 API 서버에 자동으로 만드는 Pod 객체다. 노드에서 실행 중인 스태틱 Pod을 API 서버에서 볼 수 있게 하지만, API 서버에서 제어할 수는 없다. `kubectl`로 미러 Pod을 삭제해도 kubelet은 스태틱 Pod을 지우지 않고 미러 Pod을 다시 만든다([Static Pods](https://kubernetes.io/docs/concepts/workloads/pods/static-pods/#mirror-pods)). 원문에 없는 예외도 하나 있다. 실행을 마친(`Succeeded` 또는 `Failed`) Pod은 DaemonSet 관리 여부, emptyDir 사용 여부, 컨트롤러 유무와 관계없이 처리 대상이 된다([kubectl v1.37.0 `drain/filters.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubectl/pkg/drain/filters.go)).

> **역자 주 · 주의**
> kubectl은 노드를 먼저 스케줄링 불가로 표시한 뒤에 Pod을 분류한다. 그래서 이 절의 거부 조건 때문에 드레인이 중단되면, Pod은 하나도 처리되지 않았는데 노드는 스케줄링 불가 상태로 남는다. 드레인을 포기할 때는 `kubectl uncordon`으로 노드를 되돌려야 한다([kubectl v1.37.0 `cmd/drain/drain.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubectl/pkg/cmd/drain/drain.go)의 `RunDrain`).

## 노드 드레인 절차 {#use-kubectl-drain-to-remove-a-node-from-service}

노드에서 유지보수(예: 커널 업그레이드, 하드웨어 유지보수)를 하기 전에 `kubectl drain`으로 노드의 모든 Pod을 안전하게 축출할 수 있다. 안전한 축출은 Pod의 컨테이너가 [그레이스풀하게 종료](./api-initiated-eviction#graceful-termination)되게 하고, 지정한 PodDisruptionBudget을 지킨다.

::: info 참고
기본적으로 `kubectl drain`은 노드에서 종료할 수 없는 일부 시스템 Pod을 무시한다. 자세한 내용은 [`kubectl drain` 동작](#synopsis)을 참고한다.
:::

`kubectl drain`이 성공적으로 반환되면, 앞의 참고에서 설명한 제외 대상을 뺀 모든 Pod이 안전하게 축출되었다는 뜻이다. 이 축출은 원하는 그레이스풀 종료 기간과 정의해 둔 PodDisruptionBudget을 지킨 결과다. 이제 물리 머신의 전원을 끄거나, 클라우드 플랫폼이라면 가상 머신을 삭제해 노드를 내려도 안전하다.

::: info 참고
새 Pod 가운데 `node.kubernetes.io/unschedulable` 테인트(taint)에 대한 톨러레이션(toleration)이 있는 Pod은 드레인한 노드에 스케줄될 수 있다. DaemonSet이 아니라면 이 테인트에 대한 톨러레이션을 두지 않는다.

사용자나 다른 API 사용자가 Pod의 [`nodeName`](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#nodename) 필드를 직접 설정해 스케줄러를 우회하면, 그 Pod은 지정한 노드에 바인딩되어 실행된다. 그 노드를 드레인해 스케줄링 불가로 표시했더라도 마찬가지다.
:::

> **역자 주 · 보충**
> 노드를 스케줄링 불가로 표시하면(`kubectl cordon`) 스케줄러는 그 노드에 새 Pod을 배치하지 않지만, 노드에서 이미 실행 중인 Pod에는 영향을 주지 않는다([Nodes](https://kubernetes.io/docs/concepts/architecture/nodes/#manual-node-administration)). 컨트롤 플레인은 노드 컨트롤러로 노드 상태에 맞는 `NoSchedule` 테인트를 자동으로 붙이며, 노드가 스케줄링 불가일 때 붙는 테인트가 `node.kubernetes.io/unschedulable`이다([Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/#taint-nodes-by-condition)). DaemonSet 컨트롤러는 모든 DaemonSet Pod에 이 테인트에 대한 `NoSchedule` 톨러레이션을 자동으로 추가한다. 아래 절차에서 DaemonSet 컨트롤러가 스케줄링 불가 테인트를 무시한다고 설명하는 동작의 근거가 이 톨러레이션이다([DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/#taints-and-tolerations)).

먼저 드레인할 노드의 이름을 확인한다. 클러스터의 모든 노드는 다음 명령으로 나열할 수 있다.

```shell
kubectl get nodes
```

다음으로 쿠버네티스에 노드 드레인을 지시한다.

```shell
kubectl drain --ignore-daemonsets <node name>
```

DaemonSet이 관리하는 Pod이 있으면 노드를 성공적으로 드레인하기 위해 `kubectl`에 `--ignore-daemonsets`를 지정해야 한다. `kubectl drain` 하위 명령 자체는 노드에서 DaemonSet Pod을 실제로 비우지 않는다. 컨트롤 플레인의 일부인 DaemonSet 컨트롤러가 사라진 Pod을 같은 구성의 새 Pod으로 즉시 대체하기 때문이다. DaemonSet 컨트롤러는 스케줄링 불가 테인트를 무시하는 Pod을 만들기도 하므로, 새 Pod이 드레인 중인 노드에서 시작될 수 있다.

DaemonSet Pod은 대개 네트워킹, 스토리지, 로그 수집처럼 노드가 실행되는 동안 계속 그 노드에 있어야 하는 노드 로컬 서비스다. DaemonSet 컨트롤러는 각 Pod을 특정 노드에 고정하고 스케줄링 불가 테인트를 무시한다. 그래서 이 Pod을 축출해도 같은 노드에 다시 만들어질 뿐이다. `--ignore-daemonsets`는 이 Pod을 건너뛰어 드레인이 끝날 수 있게 한다. 이 Pod은 유지보수하는 동안 계속 실행되며, 노드가 클러스터에서 제거될 때 함께 제거된다.

명령이 오류 없이 반환되면 노드의 전원을 끌 수 있다. 클라우드 플랫폼이라면 노드로 쓰는 가상 머신을 삭제하는 것과 같다. 유지보수하는 동안 노드를 클러스터에 남겨 둔다면, 작업이 끝난 뒤 다음 명령을 실행해야 한다.

```shell
kubectl uncordon <node name>
```

이 명령은 그 노드에 새 Pod을 다시 스케줄해도 된다고 쿠버네티스에 알린다.

## `kubectl drain` 옵션 {#options}

`kubectl drain`의 옵션은 다음과 같다.

| 옵션 | 기본값 | 설명 |
| --- | --- | --- |
| `--chunk-size int` | `500` | 큰 목록을 한 번에 반환하지 않고 청크(chunk)로 나눠 반환한다. 0을 주면 이 동작을 끈다. |
| `--delete-emptydir-data` | | emptyDir을 쓰는 Pod이 있어도 계속 진행한다. emptyDir의 로컬 데이터는 노드를 드레인할 때 삭제된다. |
| `--disable-eviction` | | 축출을 지원하더라도 드레인이 삭제를 쓰도록 강제한다. PodDisruptionBudget 검사를 건너뛰므로 주의해서 써야 한다. |
| `--dry-run string[="unchanged"]` | `"none"` | `"none"`, `"server"`, `"client"` 가운데 하나여야 한다. client 전략이면 보낼 객체를 출력만 하고 실제로 보내지 않는다. server 전략이면 서버 측 요청을 보내되 리소스를 저장하지 않는다. |
| `--force` | | 컨트롤러를 선언하지 않은 Pod이 있어도 계속 진행한다. |
| `--grace-period int` | `-1` | 각 Pod이 그레이스풀하게 종료하도록 주는 시간(초)이다. 음수이면 Pod에 지정된 기본값을 쓴다. |
| `-h, --help` | | drain 명령의 도움말을 출력한다. |
| `--ignore-daemonsets` | | DaemonSet이 관리하는 Pod을 무시한다. |
| `--pod-selector string` | | 노드의 Pod을 거르는 레이블 셀렉터다. |
| `-l, --selector string` | | 거르는 데 쓰는 셀렉터(레이블 쿼리)다. `=`, `==`, `!=`, `in`, `notin`을 지원한다(예: `-l key1=value1,key2=value2,key3 in (value3)`). 일치하는 객체는 지정한 레이블 제약을 모두 충족해야 한다. |
| `--skip-wait-for-delete-timeout int` | | Pod의 `DeletionTimestamp`가 N초보다 오래되었으면 그 Pod을 기다리지 않는다. 건너뛰려면 초 값이 0보다 커야 한다. |
| `--timeout duration` | | 포기하기 전까지 기다리는 시간이다. 0은 무한을 뜻한다. |

> **역자 주 · 주의**
> `--force`는 유예 기간 없는 강제 삭제가 아니므로 3편의 [강제 종료](./api-initiated-eviction#pod-termination-forced)와 혼동하지 않는다. 컨트롤러가 없는 Pod도 처리 대상에 넣으라는 옵션이며, 처리 대상에 들어간 Pod은 다른 Pod과 같이 축출 API로 처리된다. 그렇게 내보낸 Pod은 다시 만들어 줄 컨트롤러가 없으므로 다른 노드에서 되살아나지 않는다(논리적 추론). PodDisruptionBudget 검사를 건너뛰는 옵션은 `--disable-eviction`이다. kubectl은 API 서버가 `pods/eviction` 서브리소스를 제공하면 축출을 쓰고, 제공하지 않거나 `--disable-eviction`을 받으면 삭제를 쓴다([kubectl v1.37.0 `drain/drain.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubectl/pkg/drain/drain.go)의 `CheckEvictionSupport`, `DeleteOrEvictPods`).

> **역자 주 · 보충**
> `-l, --selector`는 드레인할 노드를 레이블로 고르고, `--pod-selector`는 그 노드의 Pod 가운데 처리할 Pod을 고른다. 노드 이름과 `--selector`는 함께 쓸 수 없다. 셀렉터로 여러 노드를 고르면 kubectl은 고른 노드를 모두 먼저 스케줄링 불가로 표시한 다음 한 대씩 차례로 드레인한다. 한 노드의 드레인이 실패해도 다음 노드로 넘어가고, 마지막에 드레인하지 못한 노드 목록을 출력한다([kubectl v1.37.0 `cmd/drain/drain.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubectl/pkg/cmd/drain/drain.go)). `--grace-period`가 음수일 때 쓰는 Pod의 기본값은 3편에서 본 [`terminationGracePeriodSeconds`](./api-initiated-eviction#graceful-termination)다. 이 합본은 레퍼런스의 Parent Options Inherited 표를 옮기지 않았다. 그 표는 모든 kubectl 명령이 공유하는 전역 옵션이며, [kubectl 레퍼런스](https://kubernetes.io/docs/reference/kubectl/generated/kubectl/)의 옵션 표에서 볼 수 있다.

### 사용 예 {#examples}

다음 예에서 첫 번째 명령은 ReplicationController, ReplicaSet, Job, DaemonSet, StatefulSet이 관리하지 않는 Pod이 있더라도 노드 `foo`를 드레인한다. 두 번째 명령은 첫 번째와 같은 노드를 드레인하되, 그런 Pod이 있으면 중단하고 유예 기간으로 15분을 쓴다.

```shell
  # Drain node "foo", even if there are pods not managed by a replication controller, replica set, job, daemon set, or stateful set on it
  kubectl drain foo --force
  
  # As above, but abort if there are pods not managed by a replication controller, replica set, job, daemon set, or stateful set, and use a grace period of 15 minutes
  kubectl drain foo --grace-period=900
```

## 여러 노드 병렬 드레인 {#draining-multiple-nodes-in-parallel}

![병렬 드레인 진행 다이어그램. 레플리카 3개에 minAvailable: 2인 PodDisruptionBudget을 둔 StatefulSet에서 두 터미널이 서로 다른 노드를 동시에 드레인한다. 먼저 요청한 쪽의 축출은 200 OK로 승인되어 허용 중단 수가 0이 되고, 다른 쪽은 429를 받아 5초마다 재시도한다. 축출된 레플리카를 대신할 Pod이 정상이 되어 허용 중단 수가 1로 돌아오면 재시도가 승인된다.](./_embeds/img/kubectl-drain/parallel_drain_pdb.svg)

*이 그림은 원문의 StatefulSet 예를 2편의 허용 중단 수, 3편의 `429` 응답, kubectl의 재시도 동작과 엮어 시간 순서로 풀어 그린 것이다(논리적 추론에 따른 배치). 두 드레인 가운데 어느 쪽이 먼저 승인되는지는 요청 순서에 따라 바뀐다. 대응하는 단일 도형은 원문에 없다.*

`kubectl drain` 명령은 한 번에 노드 하나에만 내려야 한다. 그러나 서로 다른 노드에 대한 `kubectl drain` 명령 여러 개를 다른 터미널이나 백그라운드에서 병렬로 실행할 수는 있다. 동시에 실행되는 여러 드레인 명령도 지정한 PodDisruptionBudget을 지킨다.

예를 들어 레플리카가 3개인 StatefulSet에 `minAvailable: 2`를 지정한 PodDisruptionBudget을 설정했다면, `kubectl drain`은 레플리카 Pod 3개가 모두 [정상](./pod-disruption-budget#healthiness-of-a-pod)일 때만 그 StatefulSet의 Pod을 축출한다. 이때 드레인 명령 여러 개를 병렬로 실행하면, 쿠버네티스는 PodDisruptionBudget을 지켜 어느 시점에든 사용할 수 없는 Pod이 1개(`replicas - minAvailable`로 계산)만 되도록 보장한다. 정상 레플리카 수를 지정한 예산 아래로 떨어뜨리는 드레인은 막힌다.

> **역자 주 · 보충**
> 막힌 쪽 kubectl은 축출 요청을 되풀이한다. 축출 요청이 3편의 [`429`](./api-initiated-eviction#eviction-responses)로 거절되면 kubectl은 오류 메시지를 출력하고 5초 뒤 같은 요청을 다시 보낸다. 5초는 v1.37 kubectl의 기본값이다. 재시도는 `--timeout`이 끝날 때까지 이어지며, 기본값 `0`이면 끝없이 이어진다. `429`가 아닌 오류는 재시도하지 않는다. 같은 Pod을 PDB 여러 개가 선택해 생기는 `500`이 그 예이며, 이 경우 그 노드의 드레인은 실패로 끝난다([kubectl v1.37.0 `drain/drain.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubectl/pkg/drain/drain.go)의 `evictPods`). 위 StatefulSet 예에서는 축출된 레플리카를 대신할 Pod이 정상 상태가 되어 2편의 [`disruptionsAllowed`](./pod-disruption-budget#check-the-status-of-the-pdb)가 다시 1이 될 때 다음 축출이 통과한다(논리적 추론).

## 축출 API {#eviction-api}

외부 명령을 호출하지 않으려거나 Pod 축출 과정을 더 세밀하게 제어하려는 등의 이유로 [`kubectl drain`](#synopsis)을 쓰고 싶지 않다면, 축출 API로 프로그래밍 방식의 축출을 일으킬 수도 있다.

자세한 내용은 [API 기반 축출](./api-initiated-eviction)을 참고한다.

## 역자 주 · 적용 {#translator-notes-application}

### 드레인 미리 보기와 거부 확인 {#drain-preview-practice}

`--dry-run=client`로 드레인을 미리 보면 노드를 스케줄링 불가로 바꾸지 않고 처리 대상과 거부 조건을 확인할 수 있다. 미리 보기에서도 kubectl은 Pod 분류를 먼저 수행하고, 거부가 나오면 축출 대상 목록을 출력하기 전에 오류로 멈춘다(소스의 `deleteOrEvictPodsSimple` 처리 순서에 따른 논리적 추론). 워커 노드가 두 대 이상인 클러스터를 전제로 한다.

1. **미리 보기.** `kubectl drain <노드> --ignore-daemonsets --dry-run=client`를 실행한다. 출력에 노드의 cordon 결과와 축출할 Pod 목록이 `(dry run)` 표시와 함께 나오는지 확인한다. 그다음 `kubectl get nodes`로 노드가 실제로는 스케줄링 불가로 바뀌지 않았는지 본다.
2. **거부 미리 보기.** `kubectl run`으로 컨트롤러 없는 Pod을 하나 만들고 `kubectl get pod -o wide`로 그 Pod이 실행 중인 노드를 확인한다. 그 노드에 1번과 같은 미리 보기 명령을 실행해 `--force`를 요구하는 오류가 나오는지 확인한다.
3. **실제 거부와 남은 cordon.** 같은 노드에 `kubectl drain <노드> --ignore-daemonsets`를 실행한다. 같은 오류로 끝난 뒤 `kubectl get nodes`의 `STATUS`에 `SchedulingDisabled`가 남아 있는지 확인한다. Pod은 하나도 축출되지 않았지만 노드는 스케줄링 불가 상태다. `kubectl uncordon <노드>`로 되돌린다.
4. **`--force` 적용.** 3번 명령에 `--force`를 더해 다시 실행한다. 컨트롤러 없는 Pod이 삭제된 뒤 다른 노드에서 다시 만들어지지 않는지 확인하고, 노드를 uncordon한다.

### 병렬 드레인과 재시도 간격 {#parallel-drain-practice}

원문의 StatefulSet 예는 워커 노드가 세 대 이상인 클러스터에서 재현할 수 있다.

1. **준비.** 레플리카가 3개인 StatefulSet과 `minAvailable: 2`인 PDB를 만든다. `kubectl get pod -o wide`로 레플리카가 서로 다른 노드에서 실행 중인지 확인하고, 레플리카가 있는 노드 두 대를 고른다.
2. **병렬 드레인.** 터미널 두 개에서 고른 노드에 `kubectl drain <노드> --ignore-daemonsets`를 거의 동시에 실행한다. 세 번째 터미널에서 `kubectl get pdb -w`를 실행해 `ALLOWED DISRUPTIONS`의 변화를 지켜본다.
3. **재시도 관찰.** 한쪽 드레인이 축출을 진행하는 동안, 다른 쪽에는 `will retry after 5s`가 들어간 축출 오류가 5초 간격으로 반복되는지 확인한다. 축출된 레플리카가 다시 만들어져 정상 상태가 되면 막혀 있던 드레인이 이어서 진행되는지 본다. 두 드레인이 끝나면 두 노드를 모두 uncordon한다.
4. **시간 제한.** [1편 실습](./disruptions#drain-practice) 2번처럼 PDB가 축출을 계속 막는 상태를 만들고, 드레인에 `--timeout=30s`를 준다. 30초 뒤 드레인이 실패로 끝나고 노드가 스케줄링 불가 상태로 남는지 확인한 뒤 노드를 uncordon한다.

<!-- REVIEW-REQUIRED · 경험 슬롯
     직접 실습·검증한 결과가 있으면 아래 블록의 주석을 풀고 1인칭으로 채운다.
     없으면 이 주석 블록째로 삭제한다. 채우지 않은 채 draft를 해제하지 않는다.
> **역자 주 · 적용(경험)**
> <1차 경험을 1인칭으로>
-->

## 다음 편 {#whats-next}

- [5편 노드 정지와 복구](./node-shutdown)에서는 kubelet이 감지한 노드 종료와 감지하지 못한 노드 종료, 그 뒤의 복구를 다룬다. 드레인 뒤에도 노드에 남은 Pod은 노드를 끌 때 함께 종료되며, kubelet이 노드 종료를 감지했을 때의 절차는 [그레이스풀 노드 셧다운](./node-shutdown#graceful-node-shutdown)에서 다룬다.
- [6편 노드 자원 압박에 의한 축출](./node-pressure-eviction)에서는 이 문서의 API 기반 축출과 달리 kubelet이 직접 수행하는 축출을 다룬다.
- [3편 축출 API와 Pod 종료](./api-initiated-eviction)에서 드레인이 보내는 축출 요청의 판정과 Pod 종료 절차를 다시 볼 수 있다.
- 원문이 함께 안내하는 문서는 다음과 같다.
  - PodDisruptionBudget을 설정해 애플리케이션을 보호하는 절차: [2편 PodDisruptionBudget 설정](./pod-disruption-budget)
  - 쿠버네티스 클러스터 관리자를 제어하는 kubectl 명령: [kubectl 레퍼런스](https://kubernetes.io/docs/reference/kubectl/generated/kubectl/)

## 참고 출처 {#references}

**원문이 링크한 출처**

- Kubernetes, Nodes: <https://kubernetes.io/docs/concepts/architecture/nodes/>
- Kubernetes, Disruptions: <https://kubernetes.io/docs/concepts/workloads/pods/disruptions/>
- Kubernetes, Specifying a Disruption Budget for your Application: <https://kubernetes.io/docs/tasks/run-application/configure-pdb/>
- Kubernetes, Termination of Pods: <https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/>
- Kubernetes, kubectl Commands Reference(drain): <https://kubernetes.io/docs/reference/generated/kubectl/kubectl-commands/#drain>
- Kubernetes, Assigning Pods to Nodes(nodeName): <https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#nodename>
- Kubernetes, API-initiated Eviction: <https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/>
- Kubernetes, kubectl drain 워크플로 그림: <https://kubernetes.io/images/docs/kubectl_drain.svg>
- Kubernetes, kubectl 레퍼런스: <https://kubernetes.io/docs/reference/kubectl/generated/kubectl/>

**역자 검증 출처**

- Safely Drain a Node 최종 수정 커밋: <https://github.com/kubernetes/website/commit/e8108b1e22492c1951dec9d4c8195b17dfb29955>
- kubectl drain 레퍼런스 최종 수정 커밋: <https://github.com/kubernetes/website/commit/43d4354c0db7f6e3ad991ae368bc016b9a3b837d>
- 라이선스 근거, kubernetes/website 루트 LICENSE(CC BY 4.0): <https://github.com/kubernetes/website/blob/main/LICENSE>
- Creative Commons, CC BY 4.0 국문 요약: <https://creativecommons.org/licenses/by/4.0/deed.ko>
- kubernetes/kubernetes v1.37.0, kubectl drain 명령(`cmd/drain/drain.go`): <https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubectl/pkg/cmd/drain/drain.go>
- kubernetes/kubernetes v1.37.0, 드레인 헬퍼(`drain/drain.go`): <https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubectl/pkg/drain/drain.go>
- kubernetes/kubernetes v1.37.0, Pod 필터(`drain/filters.go`): <https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubectl/pkg/drain/filters.go>
- Kubernetes, Static Pods(미러 Pod): <https://kubernetes.io/docs/concepts/workloads/pods/static-pods/#mirror-pods>
- Kubernetes, Nodes(수동 노드 관리): <https://kubernetes.io/docs/concepts/architecture/nodes/#manual-node-administration>
- Kubernetes, Taints and Tolerations(노드 상태 기반 테인트): <https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/#taint-nodes-by-condition>
- Kubernetes, DaemonSet(테인트와 톨러레이션): <https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/#taints-and-tolerations>
