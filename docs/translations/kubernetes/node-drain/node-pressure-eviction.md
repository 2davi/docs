---
title: "노드 자원 압박에 의한 축출 (번역)"
original_title: "Node-pressure Eviction"
date: 2026-12-07
lastmod: 2026-12-07
original_published: 2026-10-31

author: "The Kubernetes Authors"
translator: "Davi"

original_url: "https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/"
original_lang: "en"
translation_lang: "ko"
translation_fidelity: "restructured"

license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/deed.ko"

description: "kubelet이 메모리·디스크·inode·PID 고갈을 막으려고 Pod을 직접 종료하는 노드 압박 축출의 축출 신호와 소프트·하드 임계값, 노드 컨디션, 노드 수준 자원 회수와 Pod 선택 순서, OOM 동작을 정리하고 API 기반 축출·테인트 기반 축출과 나란히 비교한다."
slug: "node-pressure-eviction"

section: "translations"
category: "kubernetes/node-drain"
tags: [kubernetes, kubelet, eviction, node, oom, resource-management]

order: 6
series: "쿠버네티스 Node Drain"
series_order: 6

status: "wip"
toc: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [translation, research]
  model: ["claude-opus-5-5"]
  review: "reviewing"
---

# 노드 자원 압박에 의한 축출 {#node-pressure-eviction}

> **원문:** [Node-pressure Eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/) · The Kubernetes Authors · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)
> 이 문서는 원문을 학습 목적으로 재구성하고 역자 주와 다이어그램을 더했다. 원문에서 노드 컨디션 절 아래에 있던 노드 수준 자원 회수, Pod 선택, 최소 축출 회수량 절을 독립 절로 올려, 축출 한 번이 진행되는 순서(신호, 임계값, 컨디션, 회수, Pod 선택)가 목차에 드러나게 했다. 두괄식 종합 결론을 선두에 두고 대응 도형 없는 다이어그램 세 장을 실었다. 문서 본문과 코드 예시는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)을 따른다. 비공식 번역이며 원저작자와 프로젝트의 공인을 받지 않았다. 원문과 번역이 어긋날 경우 원문이 우선한다.
> 원문 시점 2026-10-31(4249546c9b) · 번역 2026-12-07

## 결론 {#conclusion}

노드 압박 축출(node-pressure eviction)은 노드의 메모리, 디스크 공간, inode, 프로세스 ID가 바닥나지 않도록 kubelet이 스스로 Pod을 종료해 자원을 되찾는 동작이다. 3편의 API 기반 축출과 이름만 같을 뿐 동작 방식이 다르다. kubelet은 PodDisruptionBudget을 따르지 않고 Pod의 `terminationGracePeriodSeconds`도 따르지 않는다. 소프트 축출 임계값이면 `evictionMaxPodGracePeriod`를 따르고, 하드 축출 임계값이면 유예 기간 없이 즉시 종료한다.

kubelet은 축출 신호를 주기적으로 축출 임계값과 비교한다. 임계값을 충족하면 노드 컨디션(`MemoryPressure`, `DiskPressure`, `PIDPressure`)을 보고하고, 먼저 죽은 Pod과 컨테이너를 정리하고 사용하지 않는 이미지를 지워 노드 수준 자원을 회수한다. 그래도 신호가 임계값 밖으로 돌아오지 않으면 사용량이 요청을 넘는지, Pod 우선순위, 요청 대비 사용량 순으로 Pod을 골라 축출한다. 축출된 Pod은 `Failed` 페이즈가 되고, 워크로드 컨트롤러가 그 자리에 새 Pod을 만든다.

하드 축출 임계값의 기본값은 하나라도 바꾸면 나머지가 0이 되므로, 모든 임계값을 직접 지정하거나 `MergeDefaultEvictionSettings`를 켜야 한다. kubelet이 메모리를 회수하기 전에 노드가 메모리 부족(OOM)에 빠지면 커널의 `oom_killer`가 QoS에 따라 정해진 `oom_score_adj`를 기준으로 컨테이너를 종료하며, 이 컨테이너는 `restartPolicy`에 따라 다시 시작될 수 있다.

## 개요 {#overview}

![축출 세 가지 비교 다이어그램. API 기반 축출은 API 클라이언트가 Eviction 객체를 요청해 시작하고, PodDisruptionBudget을 지키며, Pod의 terminationGracePeriodSeconds로 종료하고, 사유는 EvictionByEvictionAPI다. 노드 압박 축출은 kubelet이 축출 신호가 임계값을 충족할 때 시작하고, PDB를 따르지 않으며, 소프트 임계값이면 evictionMaxPodGracePeriod 이내, 하드 임계값이면 즉시 종료해 Pod을 Failed 페이즈로 남기고, 사유는 TerminationByKubelet이다. 테인트 기반 축출은 kube-controller-manager가 견디지 못하는 NoExecute 테인트 때문에 시작하고, PDB를 확인하지 않고 Pod을 삭제하며, 사유는 DeletionByTaintManager다.](./_embeds/img/node-pressure-eviction/eviction_kinds_comparison.svg)

*이 그림은 이 문서의 개요와 3편, 5편의 내용을 엮어 세 가지 축출을 비교한 것이다(논리적 추론에 따른 배치). 테인트 기반 축출 열과 하드 임계값의 1초는 원문이 아니라 kube-controller-manager와 kubelet 소스(v1.37.0)를 따랐다. 대응하는 단일 도형은 원문에 없다.*

노드 압박 축출은 [kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet)이 노드의 [자원](https://kubernetes.io/docs/reference/glossary/?all=true#term-infrastructure-resource)을 회수하려고 Pod을 선제적으로 종료하는 과정이다.

kubelet은 클러스터 노드의 메모리, 디스크 공간, 파일시스템 inode 같은 자원을 감시한다. 이 자원 가운데 하나 이상이 특정 소비 수준에 이르면, kubelet은 자원을 회수하고 고갈을 막기 위해 노드의 Pod 하나 이상을 선제적으로 실패시킬 수 있다.

노드 압박 축출 중에 kubelet은 선택한 Pod의 [페이즈](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-phase)를 `Failed`로 설정하고 Pod을 종료한다.

노드 압박 축출은 [API 기반 축출](./api-initiated-eviction)과 같지 않다.

kubelet은 설정한 [PodDisruptionBudget](./disruptions)이나 Pod의 `terminationGracePeriodSeconds`를 따르지 않는다. [소프트 축출 임계값](#soft-eviction-thresholds)을 쓰면 kubelet은 설정한 `evictionMaxPodGracePeriod`를 따른다. [하드 축출 임계값](#hard-eviction-thresholds)을 쓰면 kubelet은 종료에 `0s` 유예 기간(즉시 종료)을 쓴다.

> **역자 주 · 보충**
> 노드 압박 축출로 종료된 Pod은 `status.reason`이 `Evicted`가 되고, 메시지는 `The node was low on resource:`로 시작하는 형식으로 기록된다([`eviction/helpers.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/kubelet/eviction/helpers.go)). 이 Pod에는 1편의 `DisruptionTarget` [컨디션](./disruptions#pod-disruption-conditions)이 `TerminationByKubelet` 사유로 붙는다([`eviction_manager.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/kubelet/eviction/eviction_manager.go)). `Failed` 페이즈가 된 Pod 객체는 곧바로 지워지지 않는다. kube-controller-manager의 종료 Pod 가비지 컬렉터는 종료된 Pod 수가 `--terminated-pod-gc-threshold`(기본값 12500)를 넘어야 지우기 시작한다([kube-controller-manager](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/)). 그래서 축출이 잦은 클러스터에는 `Evicted` Pod이 쌓인다(논리적 추론).

## 자가 회복 동작 {#self-healing-behavior}

kubelet은 최종 사용자 Pod을 종료하기 전에 [노드 수준 자원을 회수](#reclaim-node-resources)하려고 시도한다. 예를 들어 디스크 자원이 고갈되면 사용하지 않는 컨테이너 이미지를 지운다.

실패한 Pod을 대체하는 [워크로드](https://kubernetes.io/docs/concepts/workloads/) 관리 객체([StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)이나 [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) 같은)가 Pod을 관리한다면, 컨트롤 플레인(`kube-controller-manager`)이 축출된 Pod 대신 새 Pod을 만든다.

### 스태틱 Pod의 자가 회복 {#self-healing-for-static-pods}

자원 압박을 받는 노드에서 [스태틱 Pod](https://kubernetes.io/docs/concepts/workloads/pods/#static-pods)을 실행하고 있다면, kubelet은 그 스태틱 Pod을 축출할 수 있다. 스태틱 Pod은 언제나 그 노드에서 Pod을 실행하려는 의도를 나타내므로, kubelet은 그 뒤 대체 Pod을 만들려고 시도한다.

kubelet은 대체 Pod을 만들 때 스태틱 Pod의 *우선순위*를 고려한다. 스태틱 Pod 매니페스트가 낮은 우선순위를 지정했고, 클러스터 컨트롤 플레인에 그보다 높은 우선순위의 Pod이 정의되어 있으며, 노드가 자원 압박을 받고 있다면, kubelet은 그 스태틱 Pod을 위한 자리를 만들지 못할 수 있다. 노드에 자원 압박이 있어도 kubelet은 모든 스태틱 Pod을 실행하려는 시도를 계속한다.

> **역자 주 · 검증**
> v1.37.0 kubelet 소스에서는 이 절의 설명과 다른 동작이 보인다. 축출 관리자의 `evictPod`는 `IsCriticalPod`가 참인 Pod을 축출하지 않는다. 그 근거로 스태틱 Pod은 축출 뒤 다시 받아들여지지 않는다는 주석과 [이슈 #40573](https://github.com/kubernetes/kubernetes/issues/40573)을 단다([`eviction_manager.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/kubelet/eviction/eviction_manager.go)). 그리고 `IsCriticalPod`는 우선순위와 관계없이 모든 스태틱 Pod과 미러 Pod에 참을 돌려준다([`types/pod_update.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/kubelet/types/pod_update.go)). 따라서 노드 압박 축출 경로에서 스태틱 Pod은 축출되지 않는다. 원문이 말하는 스태틱 Pod의 축출과 대체 생성이 이와 다른 어느 경로를 가리키는지는 소스에서 확인하지 못했다.

## 축출 신호와 임계값 {#eviction-signals-and-thresholds}

![노드 압박 축출 흐름 다이어그램. kubelet은 모니터링 간격마다 축출 신호를 확인하고, 소프트 임계값은 유예 기간 동안 유지될 때, 하드 임계값은 즉시 충족으로 본다. 충족하면 MemoryPressure, DiskPressure, PIDPressure 노드 컨디션을 보고하고 컨트롤 플레인은 이를 NoSchedule 테인트로 바꾼다. 먼저 노드 수준 자원을 회수해 신호가 회복되면 축출 없이 끝나고, 회복되지 않으면 요청 초과 여부, 우선순위, 요청 대비 사용량 순으로 Pod을 골라 Failed로 종료하며, 워크로드 컨트롤러가 대체 Pod을 만든다. kubelet보다 OOM이 먼저 오면 커널 oom_killer가 컨테이너를 종료한다.](./_embeds/img/node-pressure-eviction/node_pressure_eviction_flow.svg)

*이 그림은 원문이 여러 절에 나눠 서술한 축출 단계를 한 장의 흐름으로 종합한 것이다(논리적 추론에 따른 배치). 한 주기에 Pod을 하나씩 축출하는 동작은 kubelet 소스(v1.37.0)로 확인했다. 대응하는 단일 도형은 원문에 없다.*

kubelet은 다음과 같은 여러 매개변수로 축출을 결정한다.

- 축출 신호
- 축출 임계값
- 모니터링 간격

### 축출 신호 {#eviction-signals}

축출 신호는 특정 시점의 특정 자원 상태다. kubelet은 축출 신호를 축출 임계값과 비교해 축출을 결정한다. 축출 임계값은 노드에 남아 있어야 하는 자원의 최소량이다.

kubelet은 다음 축출 신호를 쓴다.

| 축출 신호 | 설명 | Linux 전용 |
| --- | --- | --- |
| `memory.available` | `memory.available` := `node.status.capacity[memory]` - `node.stats.memory.workingSet` | |
| `nodefs.available` | `nodefs.available` := `node.stats.fs.available` | |
| `nodefs.inodesFree` | `nodefs.inodesFree` := `node.stats.fs.inodesFree` | • |
| `imagefs.available` | `imagefs.available` := `node.stats.runtime.imagefs.available` | |
| `imagefs.inodesFree` | `imagefs.inodesFree` := `node.stats.runtime.imagefs.inodesFree` | • |
| `containerfs.available` | `containerfs.available` := `node.stats.runtime.containerfs.available` | |
| `containerfs.inodesFree` | `containerfs.inodesFree` := `node.stats.runtime.containerfs.inodesFree` | • |
| `pid.available` | `pid.available` := `node.stats.rlimit.maxpid` - `node.stats.rlimit.curproc` | • |

이 표의 **설명** 열은 kubelet이 신호 값을 얻는 방식을 보여 준다. 각 신호는 백분율이나 리터럴 값을 지원한다. kubelet은 신호에 연결된 전체 용량을 기준으로 백분율 값을 계산한다.

#### 메모리 신호 {#memory-signals}

Linux 노드에서 `memory.available` 값은 `free -m` 같은 도구가 아니라 cgroupfs에서 구한다. `free -m`은 컨테이너 안에서 동작하지 않으며, 사용자가 [노드 할당 가능(node allocatable)](https://kubernetes.io/docs/tasks/administer-cluster/reserve-compute-resources/#node-allocatable) 기능을 쓰면 자원 부족 판단이 루트 노드뿐 아니라 cgroup 계층의 최종 사용자 Pod 부분에서도 내려지기 때문이다. 이 [스크립트](https://kubernetes.io/examples/admin/resource/memory-available.sh)나 [cgroupv2 스크립트](https://kubernetes.io/examples/admin/resource/memory-available-cgroupv2.sh)는 kubelet이 `memory.available`을 계산할 때 거치는 단계를 그대로 재현한다. kubelet은 계산에서 inactive_file(비활성 LRU 목록에 있는 파일 기반 메모리의 바이트 수)을 뺀다. 압박 상황에서 이 메모리를 회수할 수 있다고 가정하기 때문이다.

::: info 참고
FEATURE STATE: `Kubernetes v1.37 [beta]` (기능 게이트 `HugepageAwareEviction`, 기본 활성화)

[hugepages](https://kubernetes.io/docs/tasks/manage-hugepages/scheduling-hugepages/)가 설정된 노드에서 kubelet은 축출 관리자가 쓰는 `memory.available`에서 노드의 전체 hugepage 용량을 뺀다. 메모리 cgroup 컨트롤러는 hugetlb 할당을 워킹 세트(working set)에서 추적하지 않으므로, 이 보정이 없으면 hugepage로 예약된 RAM이 `AvailableBytes`를 부풀린다. 그러면 축출이 늦어져 OOM 종료로 이어질 수 있다. 이전 동작으로 되돌리려면 `HugepageAwareEviction` [기능 게이트](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/)를 끈다.
:::

Windows 노드에서 `memory.available` 값은 노드의 전역 메모리 커밋 수준에서 구한다. [`GetPerformanceInfo()`](https://learn.microsoft.com/windows/win32/api/psapi/nf-psapi-getperformanceinfo) 시스템 호출로 조회한 노드 전역 [`CommitLimit`](https://learn.microsoft.com/windows/win32/api/psapi/ns-psapi-performance_information)에서 [`CommitTotal`](https://learn.microsoft.com/windows/win32/api/psapi/ns-psapi-performance_information)을 뺀 값이다. 노드의 페이지 파일 크기가 바뀌면 `CommitLimit`도 바뀔 수 있다는 점에 유의한다.

#### 파일시스템 신호 {#filesystem-signals}

![파일시스템 배치 세 가지 다이어그램. 단일 nodefs 배치에서는 nodefs, imagefs, containerfs가 한 디스크를 가리키고, 디스크 압박 시 죽은 Pod과 컨테이너 정리, 미사용 이미지 삭제 순으로 회수하며 Pod은 전체 디스크 사용량으로 정렬한다. 분리 디스크 배치에서는 imagefs와 containerfs가 같은 전용 디스크를 가리키고, nodefs 압박에는 죽은 Pod과 컨테이너를 정리해 로컬 볼륨과 로그 사용량으로, imagefs 압박에는 미사용 이미지를 삭제해 쓰기 계층 사용량으로 정렬한다. 분리 이미지 배치에서는 containerfs가 nodefs와 같은 디스크를 가리키고 imagefs에는 이미지만 있으며, containerfs 압박에는 죽은 Pod과 컨테이너를 정리해 로컬 볼륨, 로그, 쓰기 계층 사용량으로, imagefs 압박에는 미사용 이미지를 삭제해 이미지 저장 순위로 정렬한다.](./_embeds/img/node-pressure-eviction/filesystem_layouts.svg)

*이 그림은 원문이 파일시스템 신호, 노드 수준 자원 회수, Pod 선택 절에 나눠 서술한 배치별 동작을 한 장으로 종합한 것이다. 회수와 정렬의 세 가지 경우를 세 배치에 대응시킨 것은 논리적 추론에 따른 배치다. 대응하는 단일 도형은 원문에 없다.*

kubelet은 축출 신호(`<identifier>.inodesFree` 또는 `<identifier>.available`)에 쓸 수 있는 파일시스템 식별자 세 가지를 인식한다.

1. `nodefs`: 노드의 주 파일시스템이다. 로컬 디스크 볼륨, 메모리 기반이 아닌 emptyDir 볼륨, 로그 저장, 임시 스토리지(ephemeral storage) 등에 쓰인다. 예를 들어 `nodefs`는 `/var/lib/kubelet`을 포함한다.
2. `imagefs`: 컨테이너 런타임이 컨테이너 이미지(읽기 전용 계층)를 저장하는 데 쓸 수 있는 선택적 파일시스템이다. 별도의 `containerfs`가 없으면 이미지 파일시스템에 컨테이너 쓰기 가능 계층도 저장한다.
3. `containerfs`: 컨테이너 런타임이 컨테이너 쓰기 가능 계층을 저장하는 데 쓸 수 있는 선택적 파일시스템이다. `containerfs`를 쓰면 `imagefs`를 나눠 이미지(읽기 전용 계층)만 저장하게 할 수 있다.

이 식별자들은 kubelet이 관찰하는 파일시스템을 나타낸다. 항상 서로 다른 마운트 지점 세 개를 뜻하지는 않는다. 흔한 배치에서는 식별자 두 개나 세 개가 같은 파일시스템을 가리킬 수 있다.

::: info 참고
FEATURE STATE: `Kubernetes v1.31 [beta]` (기능 게이트 `KubeletSeparateDiskGC`, 기본 활성화)

*분리 이미지 파일시스템(split image filesystem)* 기능은 `containerfs`를 위한 새 축출 신호, 임계값, 메트릭을 추가한다. `containerfs`를 쓰려면 쿠버네티스 v1.37에서 `KubeletSeparateDiskGC` [기능 게이트](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/)를 활성화해야 한다. 쿠버네티스 v1.37 기준으로 `containerfs` 파일시스템을 지원하는 런타임은 CRI-O(v1.29 이상)뿐이다.
:::

kubelet은 컨테이너 파일시스템의 일반적인 배치 세 가지를 지원한다.

- 모든 것이 단일 `nodefs`에 있는 배치다. "rootfs" 또는 간단히 "root"라고도 한다. 이 배치에서는 `nodefs`, `imagefs`, `containerfs`가 모두 같은 파일시스템을 가리킨다.
- 컨테이너 런타임 스토리지가 루트 파일시스템과 분리된 전용 디스크에 있는 배치다. 이 배치에서는 `imagefs`와 `containerfs`가 같은 파일시스템을 가리키며, 그 파일시스템에 이미지 계층과 컨테이너 쓰기 가능 계층이 함께 저장된다. 흔히 "split disk"(또는 "separate disk") 파일시스템이라고 한다.
- 컨테이너 쓰기 가능 계층은 `nodefs`에 있고, 컨테이너 이미지(읽기 전용 계층)는 별도의 `imagefs`에 저장되는 배치다. 이 배치에서는 `containerfs`와 `nodefs`가 같은 파일시스템을 가리킨다. 흔히 "split image" 파일시스템이라고 한다.

kubelet은 이 파일시스템들과 현재 구성을 컨테이너 런타임에서 직접 자동으로 찾으려고 시도하며, 노드의 다른 로컬 파일시스템은 무시한다.

kubelet은 다른 컨테이너 파일시스템이나 스토리지 구성을 지원하지 않으며, 현재 이미지와 컨테이너를 위한 여러 파일시스템도 지원하지 않는다.

### 폐기 예정인 kubelet 가비지 컬렉션 기능 {#deprecated-kubelet-garbage-collection-features}

일부 kubelet 가비지 컬렉션 기능은 축출 기능으로 대체되어 폐기 예정(deprecated)이다.

| 기존 플래그 | 근거 |
| --- | --- |
| `--maximum-dead-containers` | 오래된 로그를 컨테이너 컨텍스트 밖에 저장하게 되면 폐기 |
| `--maximum-dead-containers-per-container` | 오래된 로그를 컨테이너 컨텍스트 밖에 저장하게 되면 폐기 |
| `--minimum-container-ttl-duration` | 오래된 로그를 컨테이너 컨텍스트 밖에 저장하게 되면 폐기 |

### 축출 임계값 {#eviction-thresholds}

kubelet이 축출을 결정할 때 쓸 사용자 지정 축출 임계값을 지정할 수 있다. [소프트](#soft-eviction-thresholds) 축출 임계값과 [하드](#hard-eviction-thresholds) 축출 임계값을 설정할 수 있다.

축출 임계값은 `[eviction-signal][operator][quantity]` 형식이다.

- `eviction-signal`은 사용할 [축출 신호](#eviction-signals)다.
- `operator`는 `<`(미만) 같은 원하는 [관계 연산자](https://en.wikipedia.org/wiki/Relational_operator#Standard_relational_operators)다.
- `quantity`는 `1Gi` 같은 축출 임계량이다. `quantity` 값은 쿠버네티스가 쓰는 수량 표기와 일치해야 한다. 리터럴 값이나 백분율(`%`)을 쓸 수 있다.

예를 들어 노드의 전체 메모리가 10GiB이고 사용 가능한 메모리가 1GiB 아래로 떨어지면 축출을 일으키려 한다면, 축출 임계값을 `memory.available<10%`나 `memory.available<1Gi`로 정의할 수 있다(둘을 함께 쓸 수는 없다).

#### 소프트 축출 임계값 {#soft-eviction-thresholds}

소프트 축출 임계값은 축출 임계값에 관리자가 반드시 지정해야 하는 유예 기간을 짝지은 설정이다. kubelet은 유예 기간이 지나기 전까지 Pod을 축출하지 않는다. 유예 기간을 지정하지 않으면 kubelet은 시작할 때 오류를 반환한다.

소프트 축출 임계값의 유예 기간과 함께, kubelet이 축출할 때 쓸 Pod 종료 유예 기간의 최대 허용값도 지정할 수 있다. 최대 허용 유예 기간을 지정했고 소프트 축출 임계값을 충족하면, kubelet은 두 유예 기간 가운데 작은 값을 쓴다. 최대 허용 유예 기간을 지정하지 않으면 kubelet은 축출한 Pod을 그레이스풀 종료 없이 즉시 죽인다.

다음 kubelet 설정 파일 설정을 쓸 수 있다.

- `evictionSoft`: `memory.available<1.5Gi` 같은 축출 임계값 집합이다. 지정한 유예 기간 동안 유지되면 Pod 축출을 일으킬 수 있다.
- `evictionSoftGracePeriod`: `memory.available=1m30s` 같은 축출 유예 기간 집합이다. 소프트 축출 임계값이 얼마나 오래 유지되어야 Pod 축출을 일으키는지 정의한다.
- `evictionMaxPodGracePeriod`: 소프트 축출 임계값 충족에 대응해 Pod을 종료할 때 쓰는 최대 허용 유예 기간(초)이다.

> **역자 주 · 검증**
> 원문이 말하는 "두 유예 기간 가운데 작은 값"은 v1.37.0 구현에서 `evictionMaxPodGracePeriod`와 Pod의 `terminationGracePeriodSeconds` 가운데 작은 값이다. kubelet은 소프트 임계값으로 축출할 때 `evictionMaxPodGracePeriod`를 쓰되, Pod에 `terminationGracePeriodSeconds`가 있으면 둘 가운데 작은 쪽을 쓴다([`eviction_manager.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/kubelet/eviction/eviction_manager.go)). `evictionMaxPodGracePeriod`의 기본값은 0이므로, 따로 지정하지 않으면 소프트 축출도 즉시 종료가 된다([kubelet 설정 API 소스](https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubelet/config/v1beta1/types.go)). 하드 임계값의 유예 기간은 원문이 `0s`로 쓰지만, 구현은 자원 압박 때문에 빠르게 축출할 때 주는 시간으로 1초(`immediateEvictionGracePeriodSeconds`)를 쓴다.

#### 하드 축출 임계값 {#hard-eviction-thresholds}

하드 축출 임계값에는 유예 기간이 없다. 하드 축출 임계값을 충족하면 kubelet은 고갈된 자원을 회수하려고 Pod을 그레이스풀 종료 없이 즉시 죽인다.

`evictionHard` 필드로 `memory.available<1Gi` 같은 하드 축출 임계값 집합을 설정할 수 있다.

kubelet의 기본 하드 축출 임계값은 다음과 같다.

- `memory.available<100Mi`(Linux 노드)
- `memory.available<500Mi`(Windows 노드)
- `nodefs.available<10%`
- `imagefs.available<15%`
- `nodefs.inodesFree<5%`(Linux 노드)
- `imagefs.inodesFree<5%`(Linux 노드)

이 하드 축출 임계값 기본값은 매개변수를 하나도 바꾸지 않았을 때만 설정된다. 매개변수 하나라도 값을 바꾸면 다른 매개변수는 기본값을 물려받지 않고 0으로 설정된다. 사용자 지정 값을 주려면 모든 임계값을 각각 지정해야 한다. kubelet 설정 파일에서 `MergeDefaultEvictionSettings`를 true로 설정할 수도 있다. true로 설정하면 매개변수를 바꿨을 때 다른 매개변수가 0 대신 기본값을 물려받는다.

`containerfs.available`과 `containerfs.inodesFree`(Linux 노드)의 기본 축출 임계값은 다음과 같이 설정된다.

- `containerfs`와 `nodefs`가 같은 파일시스템을 가리키면 `containerfs` 임계값은 `nodefs`와 같게 설정된다.
- `containerfs`와 `imagefs`가 같은 파일시스템을 가리키면 `containerfs` 임계값은 `imagefs`와 같게 설정된다.

`containerfs` 관련 임계값을 사용자 지정 값으로 덮어쓰는 기능은 지원하지 않는다. 시도하면 경고가 나오고, 지정한 사용자 지정 값은 무시된다.

> **역자 주 · 보충**
> 설정 파일에 쓰는 키는 `mergeDefaultEvictionSettings`이고 기본값은 `false`다. 이 값을 켜면 `evictionHard`뿐 아니라 `evictionSoft`, `evictionSoftGracePeriod`, `evictionMinimumReclaim`의 기본값도 병합된다([kubelet 설정 API 소스 v1.37.0](https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubelet/config/v1beta1/types.go)). 노드에 실제로 적용된 축출 설정은 [kubelet 설정 확인](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/#viewing-the-kubelet-configuration) 방법으로 볼 수 있다.

## 축출 모니터링 간격 {#eviction-monitoring-interval}

kubelet은 설정된 `housekeeping-interval`을 기준으로 축출 임계값을 평가하며, 그 기본값은 `10s`다.

## 노드 컨디션 {#node-conditions}

kubelet은 설정한 유예 기간과 관계없이, 하드 또는 소프트 축출 임계값을 충족해 노드가 압박을 받고 있음을 나타내는 [노드 컨디션](https://kubernetes.io/docs/concepts/architecture/nodes/#condition)을 보고한다.

kubelet은 축출 신호를 다음과 같이 노드 컨디션에 대응시킨다.

| 노드 컨디션 | 축출 신호 | 설명 |
| --- | --- | --- |
| `MemoryPressure` | `memory.available` | 노드의 사용 가능한 메모리가 축출 임계값을 충족했다 |
| `DiskPressure` | `nodefs.available`, `nodefs.inodesFree`, `imagefs.available`, `imagefs.inodesFree`, `containerfs.available`, `containerfs.inodesFree` 가운데 하나 | 노드의 루트 파일시스템, 이미지 파일시스템, 컨테이너 파일시스템 가운데 하나에서 사용 가능한 디스크 공간과 inode가 축출 임계값을 충족했다 |
| `PIDPressure` | `pid.available` | (Linux) 노드의 사용 가능한 프로세스 식별자가 축출 임계값 아래로 떨어졌다 |

컨트롤 플레인도 이 노드 컨디션을 테인트에 [대응시킨다](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/#taint-nodes-by-condition).

kubelet은 설정된 `nodeStatusUpdateFrequency`(기본값 `10s`)에 따라 노드 컨디션을 갱신한다.

### 노드 컨디션 진동 {#node-condition-oscillation}

어떤 경우에는 노드가 정의된 유예 기간 동안 유지되지 않은 채 소프트 축출 임계값의 위아래를 오간다. 그러면 보고되는 노드 컨디션이 `true`와 `false` 사이를 계속 바뀌어, 잘못된 축출 결정으로 이어진다.

진동을 막으려면 `eviction-pressure-transition-period` 플래그를 쓸 수 있다. 이 플래그는 kubelet이 노드 컨디션을 다른 상태로 바꾸기 전에 기다려야 하는 시간을 정한다. 전환 기간의 기본값은 `5m`이다.

> **역자 주 · 보충**
> 컨트롤 플레인은 세 컨디션을 `node.kubernetes.io/memory-pressure`, `node.kubernetes.io/disk-pressure`, `node.kubernetes.io/pid-pressure` 테인트로 바꿔 `NoSchedule` 효과로 붙인다. 그래서 압박을 받는 노드에는 이 테인트를 견디지 못하는 새 Pod이 스케줄되지 않는다. DaemonSet Pod에는 세 테인트에 대한 톨러레이션이 자동으로 추가되므로, DaemonSet Pod은 압박을 받는 노드에도 배치될 수 있다([DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/#taints-and-tolerations)). 4편에서 본 스케줄링 불가 테인트와 같은 방식이다. 설정 파일에서 전환 기간은 `evictionPressureTransitionPeriod` 필드로 지정하며, `0s`를 주어도 `5m`으로 바뀐다([kubelet 설정 API 소스 v1.37.0](https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubelet/config/v1beta1/types.go)). 압박이 풀린 뒤에도 컨디션과 그 테인트는 이 기간 동안 남는다(테인트 쪽은 논리적 추론).

## 노드 수준 자원 회수 {#reclaim-node-resources}

kubelet은 최종 사용자 Pod을 축출하기 전에 노드 수준 자원을 회수하려고 시도한다.

`DiskPressure` 노드 컨디션이 보고되면 kubelet은 노드의 파일시스템 구성에 따라 노드 수준 자원을 회수한다.

### imagefs와 containerfs가 없는 경우 {#without-imagefs-or-containerfs}

노드에 축출 임계값을 충족한 `nodefs` 파일시스템만 있다면, kubelet은 다음 순서로 디스크 공간을 확보한다.

1. 죽은 Pod과 컨테이너를 가비지 컬렉션한다.
2. 사용하지 않는 이미지를 삭제한다.

### imagefs가 있는 경우 {#with-imagefs}

노드에 컨테이너 런타임이 쓰는 전용 `imagefs` 파일시스템이 있다면 kubelet은 다음과 같이 동작한다.

- `nodefs` 파일시스템이 축출 임계값을 충족하면, kubelet은 죽은 Pod과 컨테이너를 가비지 컬렉션한다.
- `imagefs` 파일시스템이 축출 임계값을 충족하면, kubelet은 사용하지 않는 이미지를 모두 삭제한다.

### imagefs와 containerfs가 있는 경우 {#with-imagefs-and-containerfs}

노드에 컨테이너 런타임이 쓰도록 `imagefs` 파일시스템과 함께 전용 `containerfs`가 설정되어 있다면, kubelet은 다음과 같이 자원 회수를 시도한다.

- `containerfs` 파일시스템이 축출 임계값을 충족하면, kubelet은 죽은 Pod과 컨테이너를 가비지 컬렉션한다.
- `imagefs` 파일시스템이 축출 임계값을 충족하면, kubelet은 사용하지 않는 이미지를 모두 삭제한다.

## kubelet 축출의 Pod 선택 {#pod-selection-for-kubelet-eviction}

노드 수준 자원을 회수하려는 kubelet의 시도로 축출 신호가 임계값 밖으로 돌아오지 않으면, kubelet은 최종 사용자 Pod을 축출하기 시작한다.

kubelet은 다음 매개변수로 Pod 축출 순서를 정한다.

1. Pod의 자원 사용량이 요청을 넘는지 여부
2. [Pod 우선순위](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)
3. 요청 대비 Pod의 자원 사용량

그 결과 kubelet은 다음 순서로 Pod의 순위를 매기고 축출한다.

1. 사용량이 요청을 넘는 `BestEffort` 또는 `Burstable` Pod. 이 Pod들은 우선순위에 따라, 그다음 사용량이 요청을 얼마나 넘는지에 따라 축출된다.
2. 사용량이 요청보다 적은 `Guaranteed` Pod과 `Burstable` Pod은 우선순위에 따라 마지막에 축출된다.

::: info 참고
kubelet은 Pod 축출 순서를 정할 때 Pod의 [QoS 클래스](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)를 쓰지 않는다. 메모리 같은 자원을 회수할 때 가장 가능성 높은 Pod 축출 순서를 추정하는 데 QoS 클래스를 쓸 수는 있다. QoS 분류는 EphemeralStorage 요청에는 적용되지 않으므로, 예를 들어 노드가 `DiskPressure` 상태일 때는 위 시나리오가 적용되지 않는다.
:::

`Guaranteed` Pod은 모든 컨테이너에 요청과 제한이 지정되어 있고 그 값이 같을 때만 보장된다. 이런 Pod은 다른 Pod의 자원 소비 때문에 축출되지 않는다. 시스템 데몬(`kubelet`, `journald` 등)이 `systemReserved`나 `kubeReserved` 할당으로 예약한 것보다 많은 자원을 쓰고, 노드에 요청보다 적게 쓰는 `Guaranteed` 또는 `Burstable` Pod만 남아 있다면, kubelet은 이 Pod 가운데 하나를 축출해야 한다. 노드 안정성을 지키고 자원 고갈이 다른 Pod에 주는 영향을 줄이기 위해서다. 이 경우 우선순위가 가장 낮은 Pod부터 축출한다.

[스태틱 Pod](https://kubernetes.io/docs/concepts/workloads/pods/#static-pods)을 실행하면서 자원 압박에 따른 축출을 피하고 싶다면, 그 Pod의 `priority` 필드를 직접 설정한다. 스태틱 Pod은 `priorityClassName` 필드를 지원하지 않는다.

kubelet은 inode나 프로세스 ID 고갈에 대응해 Pod을 축출할 때 Pod의 상대 우선순위로 축출 순서를 정한다. inode와 PID에는 요청이 없기 때문이다.

kubelet은 노드에 전용 `imagefs`나 `containerfs` 파일시스템이 있는지에 따라 Pod을 다르게 정렬한다.

### imagefs와 containerfs가 없는 경우의 정렬 {#without-imagefs}

`nodefs`와 `imagefs`가 같은 파일시스템을 쓰는 경우다.

- `nodefs`가 축출을 일으키면, kubelet은 Pod의 전체 디스크 사용량(로컬 볼륨 + 모든 컨테이너의 로그와 쓰기 가능 계층)으로 Pod을 정렬한다.

### imagefs가 분리된 경우의 정렬 {#pod-selection-with-imagefs}

`nodefs`와 `imagefs` 파일시스템이 분리된 경우다.

- `nodefs`가 축출을 일으키면, kubelet은 `nodefs` 사용량(로컬 볼륨 + 모든 컨테이너의 로그)으로 Pod을 정렬한다.
- `imagefs`가 축출을 일으키면, kubelet은 모든 컨테이너의 쓰기 가능 계층 사용량으로 Pod을 정렬한다.

### imagefs와 containerfs가 분리된 경우의 정렬 {#with-containersfs}

`imagefs`와 `containerfs`가 나뉜 경우다.

- `containerfs`가 축출을 일으키면, kubelet은 `containerfs` 사용량(로컬 볼륨 + 모든 컨테이너의 로그와 쓰기 가능 계층)으로 Pod을 정렬한다.
- `imagefs`가 축출을 일으키면, kubelet은 이미지별 디스크 사용량을 나타내는 `storage of images` 순위로 Pod을 정렬한다.

> **역자 주 · 보충**
> kubelet은 이 순위대로 Pod을 한꺼번에 축출하지 않는다. v1.37.0 축출 관리자는 임계값 축출 경로에서 한 번의 축출 주기에 Pod을 최대 하나만 축출하고, 다음 주기에 신호를 다시 확인한다. 또 중요 Pod은 축출하지 않는다. 스태틱 Pod, 미러 Pod, 우선순위가 시스템 중요 우선순위 이상인 Pod(`system-cluster-critical`, `system-node-critical`)이 여기에 속한다([`eviction_manager.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/kubelet/eviction/eviction_manager.go), [`types/pod_update.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/kubelet/types/pod_update.go)). Pod이 자기 임시 스토리지 제한을 넘어 축출되는 경로는 예외로, 한 번에 여러 Pod을 축출할 수 있다. 이 경로로 축출된 Pod에는 `DisruptionTarget` 컨디션이 붙지 않는다.

## 최소 축출 회수량 {#minimum-eviction-reclaim}

::: info 참고
쿠버네티스 v1.37 기준으로 `containerfs.available` 메트릭에는 사용자 지정 값을 설정할 수 없다. 이 메트릭의 설정은 구성에 따라 `nodefs`나 `imagefs`에 설정한 값을 반영해 자동으로 정해진다.
:::

Pod을 축출해도 고갈된 자원이 조금만 회수되는 경우가 있다. 그러면 kubelet이 설정된 축출 임계값에 거듭 닿아 축출을 여러 번 일으킬 수 있다.

[kubelet 설정 파일](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/)의 `evictionMinimumReclaim` 필드로 자원마다 최소 회수량을 설정할 수 있다. kubelet은 자원이 고갈된 것을 감지하면 지정한 양을 회수할 때까지 그 자원을 계속 회수한다.

예를 들어 다음 설정은 최소 회수량을 지정한다.

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
evictionHard:
  memory.available: "500Mi"
  nodefs.available: "1Gi"
  imagefs.available: "100Gi"
evictionMinimumReclaim:
  memory.available: "0Mi"
  nodefs.available: "500Mi"
  imagefs.available: "2Gi"
```

이 예에서 `nodefs.available` 신호가 축출 임계값을 충족하면, kubelet은 신호가 임계값 1GiB에 이를 때까지 자원을 회수한다. 이어서 최소 회수량 500MiB를 더 회수해, 사용 가능한 nodefs 스토리지가 1.5GiB가 될 때까지 계속한다.

마찬가지로 kubelet은 `imagefs.available` 값이 `102Gi`, 즉 사용 가능한 컨테이너 이미지 스토리지 102GiB가 될 때까지 `imagefs` 자원을 회수하려고 시도한다. kubelet이 회수할 수 있는 스토리지가 2GiB보다 적으면 kubelet은 아무것도 회수하지 않는다.

`evictionMinimumReclaim`의 기본값은 모든 자원에 대해 `0`이다.

## 노드 메모리 부족 시 동작 {#node-out-of-memory-behavior}

kubelet이 메모리를 회수하기 전에 노드에 *메모리 부족*(OOM, out of memory) 이벤트가 일어나면, 노드는 [oom_killer](https://lwn.net/Articles/391222/)에 대응을 맡긴다.

kubelet은 Pod의 QoS에 따라 컨테이너마다 `oom_score_adj` 값을 설정한다.

| QoS(Quality of Service) | `oom_score_adj` |
| --- | --- |
| `Guaranteed` | -997 |
| `BestEffort` | 1000 |
| `Burstable` | *min(max(2, 1000 - (1000 × memoryRequestBytes) / machineMemoryCapacityBytes), 999)* |

::: info 참고
kubelet은 `system-node-critical` [우선순위](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#pod-priority)를 가진 Pod의 컨테이너에도 `oom_score_adj` 값 `-997`을 설정한다.
:::

노드가 OOM에 빠지기 전에 kubelet이 메모리를 회수하지 못하면, `oom_killer`는 컨테이너가 노드에서 쓰는 메모리 비율을 바탕으로 `oom_score`를 계산한다. 여기에 `oom_score_adj`를 더해 컨테이너마다 유효 `oom_score`를 구하고, 점수가 가장 높은 컨테이너를 죽인다.

즉 QoS가 낮은 Pod 가운데 스케줄링 요청에 비해 메모리를 많이 쓰는 컨테이너가 먼저 죽는다.

Pod 축출과 달리 컨테이너가 OOM으로 죽으면, kubelet은 그 `restartPolicy`에 따라 컨테이너를 다시 시작할 수 있다.

## 권장 사례 {#node-pressure-eviction-good-practices}

다음 절에서는 축출 설정의 권장 사례를 설명한다.

### 스케줄 가능한 자원과 축출 정책 {#schedulable-resources-and-eviction-policies}

kubelet에 축출 정책을 설정할 때는, 즉시 메모리 압박을 일으켜 축출을 유발할 Pod을 스케줄러가 스케줄하지 않도록 해야 한다.

다음 시나리오를 생각해 본다.

- 노드 메모리 용량: 10GiB
- 운영자는 시스템 데몬(커널, `kubelet` 등)을 위해 메모리 용량의 10%를 예약하려 한다.
- 운영자는 시스템 OOM 발생을 줄이기 위해 메모리 사용률 95%에서 Pod을 축출하려 한다.

이를 위해 kubelet 설정 파일을 다음과 같이 채운다.

```yaml
apiVersion: kubelet.config.k8s.io/v1beta1
kind: KubeletConfiguration
evictionHard:
  memory.available: "500Mi"
systemReserved:
  memory: "1.5Gi"
```

이 설정에서 `systemReserved`는 시스템용으로 메모리 1.5GiB를 예약한다. 이 값은 전체 메모리의 10%에 축출 임계량을 더한 값이다.

Pod이 요청보다 많이 쓰거나 시스템이 1GiB보다 많은 메모리를 쓰면 `memory.available` 신호가 500MiB 아래로 떨어져 임계값이 발동하므로, 노드가 축출 임계값에 닿을 수 있다.

### DaemonSet과 노드 압박 축출 {#daemonset}

Pod 우선순위는 축출 결정의 주요 요소다. kubelet이 DaemonSet에 속한 Pod을 축출하지 않게 하려면, Pod 스펙에 적절한 `priorityClassName`을 지정해 그 Pod에 충분히 높은 우선순위를 준다. 더 낮은 우선순위나 기본 우선순위를 써서, 자원이 충분할 때만 그 DaemonSet의 Pod이 실행되게 할 수도 있다.

## 알려진 문제 {#known-issues}

다음 절에서는 자원 부족 처리와 관련된 알려진 문제를 설명한다.

### 메모리 압박 감지 지연 {#kubelet-may-not-observe-memory-pressure-right-away}

기본적으로 kubelet은 일정한 간격으로 cAdvisor를 폴링해 메모리 사용 통계를 수집한다. 그 간격 안에 메모리 사용량이 빠르게 늘면 kubelet이 `MemoryPressure`를 제때 관찰하지 못해, OOM killer가 여전히 호출될 수 있다.

`kernelMemcgNotification` 설정 필드로 kubelet에서 `memcg` 알림 API를 켜면, 임계값을 넘는 즉시 알림을 받을 수 있다.

극단적인 사용률이 아니라 적당한 수준의 오버커밋을 목표로 한다면, `kubeReserved`와 `systemReserved` 설정 필드로 시스템용 메모리를 할당하는 방식이 이 문제의 현실적인 우회책이다.

### 사용 가능한 메모리에서 빠지는 active_file {#active-file-memory-is-not-considered-as-available-memory}

Linux에서 커널은 활성 LRU(least recently used) 목록에 있는 파일 기반 메모리의 바이트 수를 `active_file` 통계로 추적한다. kubelet은 `active_file` 메모리 영역을 회수할 수 없는 메모리로 취급한다. 임시 로컬 스토리지를 포함해 블록 기반 로컬 스토리지를 많이 쓰는 워크로드에서는, 커널 수준의 파일·블록 데이터 캐시 때문에 최근에 접근한 캐시 페이지가 `active_file`로 집계될 가능성이 크다. 이런 커널 블록 버퍼가 활성 LRU 목록에 충분히 쌓이면, kubelet은 이를 높은 자원 사용으로 관찰하고 노드에 메모리 압박 테인트를 붙여 Pod 축출을 일으킬 수 있다.

자세한 내용은 [이슈 #43916](https://github.com/kubernetes/kubernetes/issues/43916)을 참고한다.

I/O 작업이 많을 것 같은 컨테이너의 메모리 제한과 메모리 요청을 같게 설정하면 이 동작을 피할 수 있다. 그 컨테이너에 맞는 최적의 메모리 제한 값은 추정하거나 측정해야 한다.

## 역자 주 · 적용 {#translator-notes-application}

### 디스크 압박 축출 관찰 {#disk-pressure-practice}

디스크가 작은 실습 노드에서 `nodefs` 압박을 일부러 만들어 축출 과정을 관찰한다. 노드 디스크를 거의 채우는 실습이므로 운영 노드에서는 하지 않는다.

1. **설정 확인.** 한 터미널에서 `kubectl proxy`를 실행하고, 다른 터미널에서 `curl -X GET http://127.0.0.1:8001/api/v1/nodes/<노드>/proxy/configz | jq .`로 노드의 `evictionHard`, `evictionSoft`, `evictionPressureTransitionPeriod` 값을 확인한다. 이 명령은 [kubelet 설정 확인](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/#viewing-the-kubelet-configuration) 문서의 방법이다.
2. **압박 유도.** 요청과 제한이 없는(`BestEffort`) Pod을 그 노드에서 실행하고, `sizeLimit` 없는 emptyDir를 마운트한다. `kubectl exec`로 Pod 안에서 `fallocate`로 큰 파일을 만들어 노드의 사용 가능한 디스크가 `nodefs.available` 임계값 아래로 내려가게 한다. 노드에서 `df -h /var/lib/kubelet`로 남은 공간을 확인하며 크기를 정한다.
3. **축출 관찰.** `kubectl get pod -o wide -w`로 Pod이 `Evicted`가 되는지 본다. 동시에 `kubectl describe node <노드>`로 `DiskPressure` 컨디션과 `node.kubernetes.io/disk-pressure` 테인트가 생기는지 확인한다.
4. **기록 확인.** `kubectl get pod <이름> -o yaml`에서 `status.phase`가 `Failed`, `status.reason`이 `Evicted`인지, 메시지가 `The node was low on resource:`로 시작하는지 본다. `status.conditions`의 `DisruptionTarget` 사유가 `TerminationByKubelet`인지도 확인한다.
5. **회복 관찰.** emptyDir이 지워져 공간이 돌아온 뒤에도 `DiskPressure`가 전환 기간(기본 5분) 동안 남았다가 `False`로 바뀌는지 본다. 끝나면 `kubectl delete pod --field-selector=status.phase=Failed`로 실습 네임스페이스의 `Failed` Pod을 정리한다.

### 하드 임계값 기본값 확인 {#eviction-defaults-practice}

하드 임계값 하나만 바꿨을 때 나머지 기본값이 사라지는 동작은 실습 노드 한 대의 kubelet 설정으로 확인할 수 있다.

1. **기본값 확인.** 위 1번의 `configz` 명령으로 기본 `evictionHard` 값을 기록한다.
2. **한 값만 지정.** 그 노드의 kubelet 설정 파일에 `evictionHard`로 `memory.available: "200Mi"` 하나만 넣고 kubelet을 재시작한다. `configz`에서 다른 신호의 임계값이 빠졌는지 확인한다.
3. **기본값 병합.** 같은 설정 파일에 `mergeDefaultEvictionSettings: true`를 더하고 kubelet을 재시작한다. 빠졌던 기본값이 다시 채워지는지 확인한 뒤 원래 설정으로 되돌린다.

<!-- REVIEW-REQUIRED · 경험 슬롯
     직접 실습·검증한 결과가 있으면 아래 블록의 주석을 풀고 1인칭으로 채운다.
     없으면 이 주석 블록째로 삭제한다. 채우지 않은 채 draft를 해제하지 않는다.
> **역자 주 · 적용(경험)**
> <1차 경험을 1인칭으로>
-->

## 다음 단계 {#whats-next}

- 이 편으로 시리즈를 마친다. 세 가지 축출의 차이는 이 문서 [개요](#overview)의 비교 그림에 모았다.
- [3편 축출 API와 Pod 종료](./api-initiated-eviction)에서 API 기반 축출을 다시 볼 수 있다.
- [2편 PodDisruptionBudget 설정](./pod-disruption-budget)에서 PodDisruptionBudget을 다시 볼 수 있다.
- 원문이 함께 안내하는 문서는 다음과 같다.
  - [Pod 우선순위와 선점](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)
  - [QoS(Quality of Service) 설정](https://kubernetes.io/docs/tasks/configure-pod-container/quality-service-pod/)
  - [Eviction API](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.37/#create-eviction-pod-v1-core)

## 참고 출처 {#references}

**원문이 링크한 출처**

- Kubernetes, kubelet: <https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet>
- Kubernetes Glossary, Infrastructure Resource: <https://kubernetes.io/docs/reference/glossary/?all=true#term-infrastructure-resource>
- Kubernetes, Pod Lifecycle(Pod phase): <https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-phase>
- Kubernetes, API-initiated Eviction: <https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/>
- Kubernetes, Disruptions: <https://kubernetes.io/docs/concepts/workloads/pods/disruptions/>
- Kubernetes, Workloads: <https://kubernetes.io/docs/concepts/workloads/>
- Kubernetes, StatefulSets: <https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/>
- Kubernetes, Deployments: <https://kubernetes.io/docs/concepts/workloads/controllers/deployment/>
- Kubernetes, Pods(Static Pods): <https://kubernetes.io/docs/concepts/workloads/pods/#static-pods>
- Kubernetes, Reserve Compute Resources for System Daemons(Node Allocatable): <https://kubernetes.io/docs/tasks/administer-cluster/reserve-compute-resources/#node-allocatable>
- Kubernetes, memory-available.sh: <https://kubernetes.io/examples/admin/resource/memory-available.sh>
- Kubernetes, memory-available-cgroupv2.sh: <https://kubernetes.io/examples/admin/resource/memory-available-cgroupv2.sh>
- Kubernetes, Manage HugePages: <https://kubernetes.io/docs/tasks/manage-hugepages/scheduling-hugepages/>
- Kubernetes, Feature Gates: <https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/>
- Microsoft, GetPerformanceInfo function: <https://learn.microsoft.com/windows/win32/api/psapi/nf-psapi-getperformanceinfo>
- Microsoft, PERFORMANCE_INFORMATION structure: <https://learn.microsoft.com/windows/win32/api/psapi/ns-psapi-performance_information>
- Wikipedia, Relational operator: <https://en.wikipedia.org/wiki/Relational_operator#Standard_relational_operators>
- Kubernetes, Nodes(Condition): <https://kubernetes.io/docs/concepts/architecture/nodes/#condition>
- Kubernetes, Taints and Tolerations(Taint Nodes by Condition): <https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/#taint-nodes-by-condition>
- Kubernetes, Pod Priority and Preemption: <https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/>
- Kubernetes, Pod Quality of Service Classes: <https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/>
- Kubernetes, Set Kubelet Parameters Via A Configuration File: <https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/>
- LWN.net, oom_killer: <https://lwn.net/Articles/391222/>
- kubernetes/kubernetes, issue #43916: <https://github.com/kubernetes/kubernetes/issues/43916>
- Kubernetes, Specifying a Disruption Budget for your Application: <https://kubernetes.io/docs/tasks/run-application/configure-pdb/>
- Kubernetes, Configure Quality of Service for Pods: <https://kubernetes.io/docs/tasks/configure-pod-container/quality-service-pod/>
- Kubernetes API Reference, Create Eviction(v1.37): <https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.37/#create-eviction-pod-v1-core>

**역자 검증 출처**

- 원문 최종 수정 커밋: <https://github.com/kubernetes/website/commit/4249546c9be483f39682e06b0f3e587c7210c3e8>
- 라이선스 근거, kubernetes/website 루트 LICENSE(CC BY 4.0): <https://github.com/kubernetes/website/blob/main/LICENSE>
- Creative Commons, CC BY 4.0 국문 요약: <https://creativecommons.org/licenses/by/4.0/deed.ko>
- 쿠버네티스 한국어 문서, 노드-압박 축출(용어 대조): <https://kubernetes.io/ko/docs/concepts/scheduling-eviction/node-pressure-eviction/>
- kubernetes/kubernetes v1.37.0, kubelet 축출 관리자(`eviction/eviction_manager.go`): <https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/kubelet/eviction/eviction_manager.go>
- kubernetes/kubernetes v1.37.0, kubelet 축출 도우미(`eviction/helpers.go`): <https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/kubelet/eviction/helpers.go>
- kubernetes/kubernetes v1.37.0, 중요 Pod 판정(`types/pod_update.go`): <https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/kubelet/types/pod_update.go>
- kubernetes/kubernetes v1.37.0, kubelet 설정 API(`kubelet/config/v1beta1/types.go`): <https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubelet/config/v1beta1/types.go>
- kubernetes/kubernetes v1.37.0, 테인트 축출 컨트롤러(`tainteviction/taint_eviction.go`): <https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/controller/tainteviction/taint_eviction.go>
- kubernetes/kubernetes, issue #40573: <https://github.com/kubernetes/kubernetes/issues/40573>
- Kubernetes, kube-controller-manager(--terminated-pod-gc-threshold): <https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/>
- Kubernetes, DaemonSet(테인트와 톨러레이션): <https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/#taints-and-tolerations>
- Kubernetes, Set Kubelet Parameters Via A Configuration File(설정 확인): <https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/#viewing-the-kubelet-configuration>
