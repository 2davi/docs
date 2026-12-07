---
title: "노드 정지와 복구 (번역)"
original_title: "Node Shutdowns"
date: 2026-12-07
lastmod: 2026-12-07
original_published: 2026-11-24

author: "The Kubernetes Authors"
translator: "Davi"

original_url: "https://kubernetes.io/docs/concepts/cluster-administration/node-shutdown/"
original_lang: "en"
translation_lang: "ko"
translation_fidelity: "restructured"

license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/deed.ko"

description: "kubelet이 시스템 종료를 감지해 일반 Pod과 중요 Pod을 두 단계로 종료하는 그레이스풀 노드 셧다운의 활성화와 구성, 우선순위 기반 종료, 감지하지 못한 종료에서 out-of-service 테인트로 Pod과 볼륨을 복구하는 절차와 강제 스토리지 분리를 정리한다."
slug: "node-shutdown"

section: "translations"
category: "kubernetes/node-drain"
tags: [kubernetes, node, shutdown, kubelet, taint, statefulset]

order: 5
series: "쿠버네티스 Node Drain"
series_order: 5

status: "wip"
toc: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [translation, research]
  model: ["claude-opus-5-5"]
  review: "reviewing"
---

# 노드 정지와 복구 {#node-shutdown}

> **원문:** [Node Shutdowns](https://kubernetes.io/docs/concepts/cluster-administration/node-shutdown/) · The Kubernetes Authors · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)
> 이 문서는 원문을 학습 목적으로 재구성하고 역자 주와 다이어그램을 더했다. 문서 첫머리에 있던 Debian `unattended-upgrades` 주의 상자를 그레이스풀 노드 셧다운 구성 절로 옮겼고, Linux와 Windows 탭으로 나뉜 활성화 절을 하위 절 두 개로 펼쳤다. 두괄식 종합 결론을 선두에 두고 대응 도형 없는 다이어그램 두 장을 실었다. 문서 본문과 코드 예시는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)을 따른다. 비공식 번역이며 원저작자와 프로젝트의 공인을 받지 않았다. 원문과 번역이 어긋날 경우 원문이 우선한다.
> 원문 시점 2026-11-24(5e7ccdabeb) · 번역 2026-12-07

## 결론 {#conclusion}

노드 셧다운은 kubelet이 종료를 미리 감지하느냐에 따라 두 갈래로 나뉜다.

kubelet이 시스템 종료를 감지하면 **그레이스풀 노드 셧다운**이 동작한다. kubelet은 노드 종료를 정해진 시간만큼 늦추고, 노드에 `NotReady` 컨디션을 설정해 새 Pod이 들어오지 못하게 한 뒤, 일반 Pod과 중요(critical) Pod을 두 단계로 나눠 종료한다. 이 기능은 kubelet 설정의 `shutdownGracePeriod`와 `shutdownGracePeriodCriticalPods`를 0이 아닌 값으로 지정해야 동작하며, 기본값 0에서는 꺼져 있다. Pod 우선순위 클래스에 따라 종료 단계를 더 잘게 나눌 수도 있다.

kubelet이 종료를 감지하지 못하면 **논 그레이스풀 노드 셧다운**이 된다. 이때 StatefulSet의 Pod은 꺼진 노드에서 종료 중 상태로 멈추고, 볼륨이 분리되지 않아 다른 노드로 옮겨 가지 못한다. 노드가 꺼진 것을 확인한 사용자가 `node.kubernetes.io/out-of-service` 테인트를 붙이면, 톨러레이션이 없는 Pod은 강제로 삭제되고 볼륨은 즉시 분리되어 다른 노드에서 복구된다. 노드를 되살린 뒤에는 이 테인트를 사용자가 직접 제거한다.

Pod 삭제가 6분 동안 끝나지 않으면 쿠버네티스는 비정상 노드의 볼륨을 강제로 분리한다. 이 동작은 데이터 손상을 일으킬 수 있으므로 끌 수 있고, 끈 경우에는 논 그레이스풀 노드 셧다운 절차로 복구해야 한다. 어느 갈래든 드레인하지 않은 노드가 꺼지면 워크로드가 실패할 수 있다.

## 노드 셧다운 유형 {#node-shutdown-types}

쿠버네티스 클러스터에서 [노드](https://kubernetes.io/docs/concepts/architecture/nodes/)는 계획에 따라 그레이스풀하게 종료될 수도 있고, 정전 같은 외부 요인 때문에 예기치 않게 종료될 수도 있다. 종료 전에 노드를 드레인하지 않으면 노드 셧다운이 워크로드 실패로 이어질 수 있다. 노드 셧다운은 **그레이스풀** 셧다운이거나 **논 그레이스풀** 셧다운이다.

## 그레이스풀 노드 셧다운 {#graceful-node-shutdown}

![그레이스풀 노드 셧다운 타임라인 다이어그램. shutdownGracePeriod가 30초, shutdownGracePeriodCriticalPods가 10초일 때 systemd inhibitor lock이 노드 종료를 최대 30초 늦춘다. 종료 통지를 받은 kubelet은 노드에 NotReady 컨디션을 설정하고 PodAdmission 단계에서 새 Pod을 거부하며, 스케줄러는 그 노드에 Pod을 배치하지 않는다. kubelet은 처음 20초 동안 일반 Pod을, 마지막 10초 동안 중요 Pod을 종료한다.](./_embeds/img/node-shutdown/graceful_shutdown_timeline.svg)

*이 그림은 원문의 구성 절이 문장과 예시로 서술한 그레이스풀 노드 셧다운 순서를 30초·10초 예시의 시간 축 위에 한 장으로 종합한 것이다(논리적 추론에 따른 배치). 대응하는 단일 도형은 원문에 없다.*

kubelet은 노드의 시스템 종료를 감지하려고 시도하고, 노드에서 실행 중인 Pod을 종료한다.

kubelet은 노드가 종료되는 동안 Pod이 일반적인 [Pod 종료 절차](./api-initiated-eviction#graceful-termination)를 따르게 한다. 노드가 종료되는 동안 kubelet은 새 Pod을 받지 않는다. 그 노드에 이미 바인딩된 Pod도 마찬가지다.

> **역자 주 · 주의**
> 그레이스풀 노드 셧다운은 kubelet이 Pod을 직접 종료하며 축출 API를 거치지 않는다. 그래서 PodDisruptionBudget은 이 종료를 막지 못하고, 종료된 Pod은 예산에서 차감되기만 한다(1편 [예산 차감과 제약 범위](./disruptions#counted-but-unblocked)에 따른 논리적 추론). 이렇게 종료된 Pod에는 1편에서 본 `DisruptionTarget` [컨디션](./disruptions#pod-disruption-conditions)이 `TerminationByKubelet` 사유로 붙는다. 계획한 유지보수라면 노드를 끄기 전에 [4편](./kubectl-drain)의 드레인으로 PDB를 지키며 Pod을 먼저 내보낸다.

### 그레이스풀 노드 셧다운 활성화 {#enabling-graceful-node-shutdown}

#### Linux {#enabling-on-linux}

> FEATURE STATE: `Kubernetes v1.21 [beta]` (기능 게이트 `GracefulNodeShutdown`, 기본 활성화)

Linux에서 그레이스풀 노드 셧다운 기능은 `GracefulNodeShutdown` [기능 게이트](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/)로 제어하며, 이 게이트는 1.21부터 기본으로 활성화되어 있다.

::: info 참고
그레이스풀 노드 셧다운 기능은 [systemd inhibitor lock](https://www.freedesktop.org/wiki/Software/systemd/inhibit/)으로 노드 종료를 주어진 시간만큼 늦추므로 systemd에 의존한다.
:::

#### Windows {#enabling-on-windows}

> FEATURE STATE: `Kubernetes v1.34 [beta]` (기능 게이트 `WindowsGracefulNodeShutdown`, 기본 활성화)

Windows에서 그레이스풀 노드 셧다운 기능은 `WindowsGracefulNodeShutdown` [기능 게이트](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/)로 제어한다. 이 게이트는 1.32에 알파 기능으로 도입되었고, 쿠버네티스 1.34에서 베타가 되어 기본으로 활성화되었다.

::: info 참고
Windows 그레이스풀 노드 셧다운 기능은 kubelet이 Windows 서비스로 실행되어야 동작한다. 그러면 kubelet에 [서비스 제어 처리기(service control handler)](https://learn.microsoft.com/en-us/windows/win32/services/service-control-handler-function)가 등록되어, 사전 종료(preshutdown) 이벤트를 주어진 시간만큼 늦춘다.
:::

Windows 그레이스풀 노드 셧다운은 취소할 수 없다.

kubelet이 Windows 서비스로 실행되지 않으면 [Preshutdown](https://learn.microsoft.com/en-us/windows/win32/api/winsvc/ns-winsvc-service_preshutdown_info) 이벤트를 설정하고 감시할 수 없다. 이 경우 노드는 아래에서 설명하는 [논 그레이스풀 노드 셧다운](#non-graceful-node-shutdown) 절차를 거쳐야 한다.

Windows 그레이스풀 노드 셧다운 기능이 활성화되어 있지만 kubelet이 Windows 서비스로 실행되지 않으면, kubelet은 실패하지 않고 계속 실행된다. 다만 Windows 서비스로 실행해야 한다는 오류를 로그에 남긴다.

### 그레이스풀 노드 셧다운 구성 {#configuring-graceful-node-shutdown}

아래에서 설명하는 두 설정 옵션 `shutdownGracePeriod`와 `shutdownGracePeriodCriticalPods`는 기본으로 모두 0이므로 그레이스풀 노드 셧다운 기능이 켜지지 않는다. 기능을 켜려면 두 옵션을 모두 적절히 설정해 0이 아닌 값으로 지정해야 한다.

kubelet은 노드 종료를 통지받으면 노드에 `NotReady` 컨디션을 설정하고 `reason`을 `"node is shutting down"`으로 지정한다. kube-scheduler는 이 컨디션을 따라 그 노드에 어떤 Pod도 스케줄하지 않으며, 다른 서드파티 스케줄러도 같은 로직을 따를 것으로 기대한다. 따라서 그 노드에는 새 Pod이 스케줄되지 않고, 시작되는 Pod도 없다.

kubelet은 진행 중인 노드 종료를 감지하면 `PodAdmission` 단계에서도 Pod을 거부한다. 그래서 `node.kubernetes.io/not-ready:NoSchedule`에 대한 [톨러레이션(toleration)](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)이 있는 Pod도 그 노드에서 시작되지 않는다.

kubelet은 API로 노드에 그 컨디션을 설정할 때, 로컬에서 실행 중인 Pod의 종료도 시작한다.

그레이스풀 셧다운 동안 kubelet은 두 단계로 Pod을 종료한다.

1. 노드에서 실행 중인 일반 Pod을 종료한다.
2. 노드에서 실행 중인 [중요 Pod](https://kubernetes.io/docs/tasks/administer-cluster/guaranteed-scheduling-critical-addon-pods/#marking-pod-as-critical)을 종료한다.

그레이스풀 노드 셧다운 기능은 두 [`KubeletConfiguration`](https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/) 옵션으로 설정한다.

- `shutdownGracePeriod`: 노드가 종료를 늦출 전체 시간을 지정한다. 일반 Pod과 [중요 Pod](https://kubernetes.io/docs/tasks/administer-cluster/guaranteed-scheduling-critical-addon-pods/#marking-pod-as-critical)의 종료에 주는 전체 유예 기간이다.
- `shutdownGracePeriodCriticalPods`: 노드 종료 중 [중요 Pod](https://kubernetes.io/docs/tasks/administer-cluster/guaranteed-scheduling-critical-addon-pods/#marking-pod-as-critical)을 종료하는 데 쓰는 시간을 지정한다. 이 값은 `shutdownGracePeriod`보다 작아야 한다.

::: warning 주의
Debian의 `unattended-upgrades` 패키지는 기본 설정에서 그레이스풀 노드 셧다운과 충돌한다. 서버 종료 유예 기간을 바꾸는 `unattended-upgrades` 기본 설정을 쓰면, kubelet이 종료 이벤트를 제대로 처리하는 데 필요한 잠금을 얻지 못한다.

이 문제는 `shutdownGracePeriod` 값이 30초보다 클 때 생긴다. 이를 피하려면 `/etc/systemd/logind.conf.d/unattended-upgrades-logind-maxdelay.conf`를 `/dev/null`에 대한 심볼릭 링크로 만들어 `unattended-upgrades` 설정의 일부를 막을 수 있다.

자세한 내용은 [`logind.conf` 문서](https://www.freedesktop.org/software/systemd/man/latest/logind.conf.html)를 참고한다.
:::

::: info 참고
시스템이(또는 관리자가 직접) 노드 종료를 취소하는 경우가 있다. 어느 경우든 노드는 `Ready` 상태로 돌아온다. 그러나 이미 종료 절차를 시작한 Pod은 kubelet이 복원하지 않으므로 다시 스케줄되어야 한다.
:::

예를 들어 `shutdownGracePeriod=30s`, `shutdownGracePeriodCriticalPods=10s`이면 kubelet은 노드 종료를 30초 늦춘다. 종료하는 동안 처음 20(30-10)초는 일반 Pod을 그레이스풀하게 종료하는 데 쓰고, 마지막 10초는 [중요 Pod](https://kubernetes.io/docs/tasks/administer-cluster/guaranteed-scheduling-critical-addon-pods/#marking-pod-as-critical)을 종료하는 데 쓴다.

::: info 참고
그레이스풀 노드 셧다운 중에 축출된 Pod에는 셧다운 표시가 붙는다. `kubectl get pods`를 실행하면 축출된 Pod의 상태가 `Terminated`로 나온다. `kubectl describe pod`를 실행하면 Pod이 노드 셧다운 때문에 축출되었다는 내용이 나온다.

```text
Reason:         Terminated
Message:        Pod was terminated in response to imminent node shutdown.
```
:::

> **역자 주 · 보충**
> 중요 Pod은 `priorityClassName`을 `system-cluster-critical` 또는 `system-node-critical`로 지정한 Pod이다. 둘 가운데 `system-node-critical`의 우선순위가 더 높다([Guaranteed Scheduling For Critical Add-On Pods](https://kubernetes.io/docs/tasks/administer-cluster/guaranteed-scheduling-critical-addon-pods/#marking-pod-as-critical)). 두 옵션은 노드마다 kubelet 설정 파일에 적으며, 기본값은 둘 다 `0s`다([kubelet 설정 API 소스 v1.37.0](https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubelet/config/v1beta1/types.go)).

### Pod 우선순위 기반 그레이스풀 노드 셧다운 {#pod-priority-graceful-node-shutdown}

> FEATURE STATE: `Kubernetes v1.24 [beta]` (기능 게이트 `GracefulNodeShutdownBasedOnPodPriority`, 기본 활성화)

클러스터에서 이 기능을 활성화했다면, 그레이스풀 노드 셧다운은 셧다운 중의 Pod 종료 순서를 더 유연하게 정할 수 있도록 Pod의 PriorityClass를 따른다. 이 기능을 쓰면 클러스터 관리자는 [우선순위 클래스](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass)를 기준으로 그레이스풀 노드 셧다운 동안의 Pod 종료 순서를 명시적으로 정의할 수 있다.

앞에서 설명한 [그레이스풀 노드 셧다운](#graceful-node-shutdown) 기능은 중요하지 않은 Pod, 그다음 중요 Pod의 두 단계로 Pod을 종료한다. 셧다운 동안의 Pod 종료 순서를 더 세밀하게 명시해야 한다면 Pod 우선순위 기반 그레이스풀 셧다운을 쓸 수 있다.

그레이스풀 노드 셧다운이 Pod 우선순위를 따르면 그레이스풀 노드 셧다운을 여러 단계로 진행할 수 있다. 각 단계는 특정 우선순위 클래스의 Pod을 종료한다. kubelet에는 정확한 단계와 단계별 종료 시간을 설정할 수 있다.

클러스터에 다음과 같은 사용자 정의 Pod [우선순위 클래스](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass)가 있다고 가정한다.

| Pod 우선순위 클래스 이름 | Pod 우선순위 클래스 값 |
| --- | --- |
| `custom-class-a` | 100000 |
| `custom-class-b` | 10000 |
| `custom-class-c` | 1000 |
| `regular/unset` | 0 |

[kubelet 설정](https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/)에서 `shutdownGracePeriodByPodPriority` 설정은 다음과 같을 수 있다.

| Pod 우선순위 클래스 값 | 종료 시간 |
| --- | --- |
| 100000 | 10초 |
| 10000 | 180초 |
| 1000 | 120초 |
| 0 | 60초 |

이에 대응하는 kubelet 설정 YAML은 다음과 같다.

```yaml
shutdownGracePeriodByPodPriority:
  - priority: 100000
    shutdownGracePeriodSeconds: 10
  - priority: 10000
    shutdownGracePeriodSeconds: 180
  - priority: 1000
    shutdownGracePeriodSeconds: 120
  - priority: 0
    shutdownGracePeriodSeconds: 60
```

위 표는 `priority` 값이 100000 이상인 Pod은 종료에 10초만 받고, 10000 이상 100000 미만인 Pod은 180초, 1000 이상 10000 미만인 Pod은 120초를 받는다는 뜻이다. 나머지 Pod은 모두 60초를 받는다.

모든 클래스에 대응하는 값을 지정할 필요는 없다. 예를 들어 다음처럼 설정할 수도 있다.

| Pod 우선순위 클래스 값 | 종료 시간 |
| --- | --- |
| 100000 | 300초 |
| 1000 | 120초 |
| 0 | 60초 |

이 경우 `custom-class-b`인 Pod은 셧다운에서 `custom-class-c`와 같은 구간으로 묶인다.

어떤 범위에 Pod이 없으면 kubelet은 그 우선순위 범위의 Pod을 기다리지 않고, 곧바로 다음 우선순위 클래스 값 범위로 넘어간다.

이 기능을 활성화했는데 설정을 제공하지 않으면 순서를 정하는 동작은 일어나지 않는다.

이 기능을 쓰려면 `GracefulNodeShutdownBasedOnPodPriority` [기능 게이트](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/)를 활성화하고, [kubelet 설정](https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/)의 `ShutdownGracePeriodByPodPriority`에 Pod 우선순위 클래스 값과 각각의 종료 시간을 담은 설정을 지정해야 한다.

::: info 참고
그레이스풀 노드 셧다운에서 Pod 우선순위를 고려하는 기능은 쿠버네티스 v1.23에 알파 기능으로 도입되었다. 쿠버네티스 1.37에서 이 기능은 베타이며 기본으로 활성화되어 있다.
:::

kubelet 서브시스템 아래에 `graceful_shutdown_start_time_seconds`와 `graceful_shutdown_end_time_seconds` 메트릭이 노출되어 노드 셧다운을 모니터링할 수 있다.

> **역자 주 · 검증**
> `shutdownGracePeriodByPodPriority`는 `shutdownGracePeriod`나 `shutdownGracePeriodCriticalPods`를 설정했으면 비워 두어야 한다([kubelet 설정 API 소스 v1.37.0](https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubelet/config/v1beta1/types.go)). v1.37.0 kubelet 구현은 단계를 우선순위가 낮은 쪽부터 차례로 진행한다. 단계마다 그 단계의 Pod이 모두 끝나거나 그 단계의 시간이 지날 때까지 기다린 뒤 다음 단계로 넘어가고, 같은 단계의 Pod은 동시에 종료한다. 그래서 필요한 종료 지연은 단계별 시간의 합이며, `periodRequested`가 이 합을 계산한다. 위 첫 번째 설정이라면 최대 370초다. kubelet 설정 API의 필드 주석은 kubelet이 가장 긴 단계 시간까지만 기다린다고 쓰지만, 구현과 원문의 단계 설명은 합에 맞는다. 기본 두 옵션도 내부에서는 일반 우선순위와 시스템 중요 우선순위의 두 단계로 바뀌어 같은 방식으로 처리된다([`nodeshutdown_manager.go`](https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/kubelet/nodeshutdown/nodeshutdown_manager.go)).

## 논 그레이스풀 노드 셧다운 처리 {#non-graceful-node-shutdown}

![논 그레이스풀 노드 셧다운과 복구 다이어그램. kubelet이 감지하지 못한 채 노드가 꺼지면 StatefulSet Pod이 종료 중 상태로 멈추고 VolumeAttachment가 남아 볼륨을 새 노드에 연결하지 못한다. 원래 노드가 다시 켜지면 kubelet이 Pod을 삭제해 다른 노드에 새 Pod이 만들어진다. 노드가 꺼진 것을 확인한 사용자가 out-of-service 테인트를 붙이면 톨러레이션 없는 Pod이 강제로 삭제되고 볼륨이 즉시 분리되어 다른 노드에서 복구되며, 노드 복구 뒤 테인트를 직접 제거한다. Pod 삭제가 6분 동안 끝나지 않고 노드가 비정상이면 볼륨이 강제로 분리되며, 이 동작은 데이터 손상 위험이 있어 끌 수 있다.](./_embeds/img/node-shutdown/non_graceful_recovery_flow.svg)

*이 그림은 원문이 문단과 목록으로 서술한 논 그레이스풀 노드 셧다운의 증상, 복구 경로 두 가지, 타임아웃 시 볼륨 강제 분리를 한 장으로 종합한 것이다(논리적 추론에 따른 배치). 대응하는 단일 도형은 원문에 없다.*

> *이 기능은 쿠버네티스 1.28 릴리스부터 stable이다. 관련 [기능 게이트(feature gate)](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates-removed/)가 제거되었으므로 더 이상 켜거나 끌 수 없다.*

> **역자 주 · 검증**
> 제거된 기능 게이트는 `NodeOutOfServiceVolumeDetach`다. 1.24에 알파, 1.26에 베타로 들어왔고, 1.28부터 1.31까지 stable 게이트로 남아 있다가 제거되었다([Feature Gates (removed)](https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates-removed/)).

kubelet의 노드 셧다운 관리자(Node Shutdown Manager)가 노드 종료 동작을 감지하지 못하는 경우가 있다. 종료 명령이 kubelet이 쓰는 inhibitor lock 메커니즘을 작동시키지 않거나, `ShutdownGracePeriod`와 `ShutdownGracePeriodCriticalPods`를 제대로 설정하지 않은 사용자 오류 때문이다. 자세한 내용은 앞의 [그레이스풀 노드 셧다운](#graceful-node-shutdown) 절을 참고한다.

노드가 종료되었는데 kubelet의 노드 셧다운 관리자가 감지하지 못하면, [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)에 속한 Pod은 종료된 노드에서 종료 중(terminating) 상태에 멈추고 실행 중인 새 노드로 옮겨 가지 못한다. 종료된 노드의 kubelet이 Pod을 삭제할 수 없어서, StatefulSet이 같은 이름의 새 Pod을 만들 수 없기 때문이다. Pod이 볼륨을 쓰고 있었다면 종료된 원래 노드의 VolumeAttachment가 삭제되지 않으므로, 그 Pod이 쓰던 볼륨을 실행 중인 새 노드에 연결할 수 없다. 그 결과 StatefulSet에서 실행되는 애플리케이션이 제대로 동작하지 못한다. 종료된 원래 노드가 다시 켜지면 kubelet이 Pod을 삭제하고, 실행 중인 다른 노드에 새 Pod이 만들어진다. 원래 노드가 다시 켜지지 않으면 이 Pod은 종료된 노드에서 계속 종료 중 상태로 남는다.

> **역자 주 · 보충**
> 꺼진 노드의 Pod이 종료 중 상태가 되는 과정은 테인트 기반 축출로 설명할 수 있다. 노드에 문제가 생기면 `node.kubernetes.io/not-ready` 또는 `node.kubernetes.io/unreachable` 테인트가 `NoExecute` 효과로 붙는다. 쿠버네티스는 Pod에 이 두 테인트에 대한 `tolerationSeconds=300` 톨러레이션을 자동으로 추가하므로, Pod은 문제가 감지된 뒤 5분 동안 노드에 바인딩된 채로 남는다([Taint based Evictions](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/#taint-based-evictions)). 5분이 지나면 테인트 기반 축출이 Pod에 삭제 표시를 하고, 이 Pod에는 1편의 `DisruptionTarget` [컨디션](./disruptions#pod-disruption-conditions)이 `DeletionByTaintManager` 사유로 붙는다. 그러나 꺼진 노드의 kubelet은 삭제를 마무리할 수 없어 Pod이 종료 중 상태에 머문다. Deployment는 종료 중인 Pod을 유효한 레플리카로 세지 않으므로 다른 노드에 새 Pod을 만들지만(3편 [Pod 종료 흐름](./api-initiated-eviction#pod-termination-flow)), StatefulSet은 같은 이름의 Pod을 새로 만들 수 없어 원문처럼 멈춘다(논리적 추론에 따른 연결).

이 상황을 완화하려면 사용자가 노드에 `node.kubernetes.io/out-of-service` 테인트를 `NoExecute` 또는 `NoSchedule` 효과로 직접 추가해, 노드를 서비스 불가(out-of-service) 상태로 표시할 수 있다. 노드가 이 테인트로 서비스 불가 상태가 되면, 일치하는 톨러레이션이 없는 노드의 Pod은 강제로 삭제되고 그 노드에서 종료 중인 Pod의 볼륨 분리 작업이 즉시 일어난다. 그래서 서비스 불가 노드의 Pod이 다른 노드에서 빠르게 복구될 수 있다.

논 그레이스풀 셧다운 동안 Pod은 두 단계로 종료된다.

1. 일치하는 `out-of-service` 톨러레이션이 없는 Pod을 강제로 삭제한다.
2. 그런 Pod의 볼륨 분리 작업을 즉시 수행한다.

::: info 참고
- `node.kubernetes.io/out-of-service` 테인트를 추가하기 전에 노드가 이미 종료되었거나 전원이 꺼진 상태인지(재시작 중이 아닌지) 확인해야 한다.
- 테인트를 처음 추가한 주체가 사용자이므로, Pod이 새 노드로 옮겨 가고 종료된 노드가 복구된 것을 확인한 뒤 사용자가 서비스 불가 테인트를 직접 제거해야 한다.
:::

### 타임아웃 시 강제 스토리지 분리 {#storage-force-detach-on-timeout}

Pod 삭제가 6분 동안 성공하지 못한 상황이면, 쿠버네티스는 그 시점에 노드가 비정상일 경우 언마운트 중인 볼륨을 강제로 분리한다. 강제 분리된 볼륨을 쓰면서 노드에서 아직 실행 중인 워크로드는 [CSI 명세](https://github.com/container-storage-interface/spec/blob/master/spec.md#controllerunpublishvolume)를 위반하게 된다. CSI 명세는 `ControllerUnpublishVolume`을 그 볼륨의 모든 `NodeUnstageVolume`과 `NodeUnpublishVolume`이 호출되어 성공한 뒤에 호출해야 **한다(must)**고 규정한다. 이런 상황에서는 그 노드의 볼륨에 데이터 손상이 생길 수 있다.

스토리지 강제 분리 동작은 선택 사항이다. 사용자는 대신 "논 그레이스풀 노드 셧다운" 기능을 쓸 수 있다.

`kube-controller-manager`의 `disable-force-detach-on-timeout` 설정 필드를 지정하면 타임아웃 시 강제 스토리지 분리를 끌 수 있다. 이 기능을 끄면, 6분 넘게 비정상인 노드에 있는 볼륨은 그 [VolumeAttachment](https://kubernetes.io/docs/reference/kubernetes-api/config-and-storage-resources/volume-attachment-v1/)가 삭제되지 않는다.

이 설정을 적용한 뒤에는 볼륨에 연결된 채 남은 비정상 Pod을 앞에서 설명한 [논 그레이스풀 노드 셧다운](#non-graceful-node-shutdown) 절차로 복구해야 한다.

::: info 참고
- [논 그레이스풀 노드 셧다운](#non-graceful-node-shutdown) 절차는 주의해서 써야 한다.
- 위에 문서화한 단계에서 벗어나면 데이터가 손상될 수 있다.
:::

> **역자 주 · 보충**
> `disable-force-detach-on-timeout`은 kube-controller-manager의 명령행 플래그 `--disable-force-detach-on-timeout`으로 지정한다. 플래그 설명도 이 값을 켜면 노드 장애에서 복구할 때 논 그레이스풀 노드 셧다운 기능을 써야 한다고 밝힌다([kube-controller-manager](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/)).

## 역자 주 · 적용 {#translator-notes-application}

### 그레이스풀 노드 셧다운 확인 {#graceful-shutdown-practice}

systemd를 쓰는 Linux 워커 노드 한 대에서 확인한다. Debian 계열 노드라면 앞의 `unattended-upgrades` 주의를 먼저 확인한다.

1. **kubelet 설정.** 노드의 kubelet 설정 파일에 `shutdownGracePeriod: 30s`와 `shutdownGracePeriodCriticalPods: 10s`를 추가하고 kubelet을 재시작한다. kubeadm으로 구성한 노드라면 설정 파일은 보통 `/var/lib/kubelet/config.yaml`이다.
2. **지연 잠금 확인.** 노드에서 `systemd-inhibit --list`를 실행해 kubelet이 잡은 `shutdown` 지연(`delay`) 잠금이 보이는지 확인한다.
3. **재부팅 관찰.** 다른 터미널에서 `kubectl get node -w`와 `kubectl get pod -o wide -w`를 띄워 두고, 노드에서 `systemctl reboot`을 실행한다. 노드가 `NotReady`로 바뀐 뒤 Pod이 종료되는 순서를 본다.
4. **종료 기록 확인.** 노드가 돌아온 뒤 종료된 Pod을 `kubectl describe pod`로 조회해 원문의 `Terminated` 사유와 메시지를 확인한다. `kubectl get pod <이름> -o yaml`의 `status.conditions`에서 `DisruptionTarget` 컨디션의 `reason`이 `TerminationByKubelet`인지도 본다.

### 서비스 불가 테인트를 이용한 복구 {#out-of-service-practice}

노드 전원을 강제로 끄는 실습이므로 운영 클러스터가 아닌 실습 클러스터에서 한다. CSI 드라이버로 프로비저닝한 볼륨을 쓰는 StatefulSet이 필요하다.

1. **준비.** PersistentVolumeClaim을 쓰는 StatefulSet을 만들고, `kubectl get pod -o wide`와 `kubectl get volumeattachment`로 Pod이 실행 중인 노드와 볼륨 연결을 확인한다.
2. **감지되지 않는 종료.** 그 노드를 하이퍼바이저나 전원 관리 기능에서 강제로 끈다. 노드가 `NotReady`가 되고, 약 5분 뒤 Pod이 `Terminating`에서 멈추는지 확인한다.
3. **테인트 추가.** 노드가 완전히 꺼졌는지 확인한 뒤 `kubectl taint nodes <노드> node.kubernetes.io/out-of-service=nodeshutdown:NoExecute`를 실행한다. 이 명령 형식은 [GA 발표 블로그](https://kubernetes.io/blog/2023/08/16/kubernetes-1-28-non-graceful-node-shutdown-ga/)의 예를 따랐다. Pod이 강제로 삭제되고 다른 노드에서 다시 실행되는지, `kubectl get volumeattachment`에서 볼륨 연결이 새 노드로 옮겨 갔는지 본다.
4. **복구와 테인트 제거.** 노드 전원을 다시 켜서 `Ready`가 된 것을 확인한 뒤, 같은 명령 끝에 `-`를 붙여 `kubectl taint nodes <노드> node.kubernetes.io/out-of-service=nodeshutdown:NoExecute-`로 테인트를 제거한다.

<!-- REVIEW-REQUIRED · 경험 슬롯
     직접 실습·검증한 결과가 있으면 아래 블록의 주석을 풀고 1인칭으로 채운다.
     없으면 이 주석 블록째로 삭제한다. 채우지 않은 채 draft를 해제하지 않는다.
> **역자 주 · 적용(경험)**
> <1차 경험을 1인칭으로>
-->

## 다음 편 {#whats-next}

- [6편 노드 자원 압박에 의한 축출](./node-pressure-eviction)에서는 kubelet이 노드 자원 부족을 막으려고 Pod을 직접 종료하는 축출을 다룬다. 이 문서의 그레이스풀 노드 셧다운처럼 `TerminationByKubelet` 사유가 붙는 kubelet 주도 종료다.
- [4편 `kubectl drain` 절차](./kubectl-drain)에서 노드를 끄기 전에 PDB를 지키며 Pod을 내보내는 드레인 절차를 다시 볼 수 있다.
- 원문이 함께 안내하는 문서는 다음과 같다.
  - 블로그: [Non-Graceful Node Shutdown](https://kubernetes.io/blog/2023/08/16/kubernetes-1-28-non-graceful-node-shutdown-ga/)
  - 클러스터 아키텍처: [노드](https://kubernetes.io/docs/concepts/architecture/nodes/)
  - 클러스터를 종료하는 방법: [Shutting Down and Restarting Clusters](https://kubernetes.io/docs/tasks/administer-cluster/cluster-shutdown-and-restart/)

## 참고 출처 {#references}

**원문이 링크한 출처**

- Kubernetes, Nodes: <https://kubernetes.io/docs/concepts/architecture/nodes/>
- freedesktop.org, logind.conf: <https://www.freedesktop.org/software/systemd/man/latest/logind.conf.html>
- Kubernetes, Termination of Pods: <https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/>
- Kubernetes, Feature Gates: <https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates/>
- freedesktop.org, systemd Inhibitor Locks: <https://www.freedesktop.org/wiki/Software/systemd/inhibit/>
- Microsoft, Service Control Handler Function: <https://learn.microsoft.com/en-us/windows/win32/services/service-control-handler-function>
- Microsoft, SERVICE_PRESHUTDOWN_INFO: <https://learn.microsoft.com/en-us/windows/win32/api/winsvc/ns-winsvc-service_preshutdown_info>
- Kubernetes, Taints and Tolerations: <https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/>
- Kubernetes, Guaranteed Scheduling For Critical Add-On Pods: <https://kubernetes.io/docs/tasks/administer-cluster/guaranteed-scheduling-critical-addon-pods/#marking-pod-as-critical>
- Kubernetes, Set Kubelet Parameters Via A Configuration File: <https://kubernetes.io/docs/tasks/administer-cluster/kubelet-config-file/>
- Kubernetes, Pod Priority and Preemption(PriorityClass): <https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/#priorityclass>
- Kubernetes, Kubelet Configuration (v1beta1): <https://kubernetes.io/docs/reference/config-api/kubelet-config.v1beta1/>
- Kubernetes, Feature Gates (removed): <https://kubernetes.io/docs/reference/command-line-tools-reference/feature-gates-removed/>
- Kubernetes, StatefulSets: <https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/>
- Container Storage Interface 명세(ControllerUnpublishVolume): <https://github.com/container-storage-interface/spec/blob/master/spec.md#controllerunpublishvolume>
- Kubernetes API Reference, VolumeAttachment: <https://kubernetes.io/docs/reference/kubernetes-api/config-and-storage-resources/volume-attachment-v1/>
- Kubernetes Blog, Kubernetes 1.28: Non-Graceful Node Shutdown Moves to GA: <https://kubernetes.io/blog/2023/08/16/kubernetes-1-28-non-graceful-node-shutdown-ga/>
- Kubernetes, Shutting Down and Restarting Clusters: <https://kubernetes.io/docs/tasks/administer-cluster/cluster-shutdown-and-restart/>

**역자 검증 출처**

- 원문 최종 수정 커밋: <https://github.com/kubernetes/website/commit/5e7ccdabeb44ad9f11b5a9ec0897b792f8484588>
- 라이선스 근거, kubernetes/website 루트 LICENSE(CC BY 4.0): <https://github.com/kubernetes/website/blob/main/LICENSE>
- Creative Commons, CC BY 4.0 국문 요약: <https://creativecommons.org/licenses/by/4.0/deed.ko>
- 쿠버네티스 한국어 문서, 노드 셧다운(용어 대조): <https://kubernetes.io/ko/docs/concepts/cluster-administration/node-shutdown/>
- kubernetes/kubernetes v1.37.0, kubelet 설정 API(`kubelet/config/v1beta1/types.go`): <https://github.com/kubernetes/kubernetes/blob/v1.37.0/staging/src/k8s.io/kubelet/config/v1beta1/types.go>
- kubernetes/kubernetes v1.37.0, 노드 셧다운 관리자(`nodeshutdown_manager.go`): <https://github.com/kubernetes/kubernetes/blob/v1.37.0/pkg/kubelet/nodeshutdown/nodeshutdown_manager.go>
- Kubernetes, Taints and Tolerations(테인트 기반 축출): <https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/#taint-based-evictions>
- Kubernetes, Well-Known Labels, Annotations and Taints(node.kubernetes.io/out-of-service): <https://kubernetes.io/docs/reference/labels-annotations-taints/#node-kubernetes-io-out-of-service>
- Kubernetes, kube-controller-manager(--disable-force-detach-on-timeout): <https://kubernetes.io/docs/reference/command-line-tools-reference/kube-controller-manager/>
