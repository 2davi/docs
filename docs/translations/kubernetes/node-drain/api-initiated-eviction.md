---
title: "축출 API와 Pod 종료 (번역)"
original_title: "API-initiated Eviction"
date: 2026-12-07
lastmod: 2026-12-07
original_published: 2026-11-02

author: "The Kubernetes Authors"
translator: "Davi"

original_url: "https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/"
original_lang: "en"
translation_lang: "ko"
translation_fidelity: "restructured"

license: "CC BY 4.0"
license_url: "https://creativecommons.org/licenses/by/4.0/deed.ko"

description: "kubectl drain이 쓰는 API 기반 축출의 요청 방법과 200·429·500 응답의 의미, 승인된 Pod이 API에서 삭제되기까지의 단계, preStop 훅과 TERM·KILL 신호로 이어지는 Pod 종료 흐름과 유예 기간, 강제 종료, 멈춘 축출을 푸는 방법을 정리한다."
slug: "api-initiated-eviction"

section: "translations"
category: "kubernetes/node-drain"
tags: [kubernetes, pod, eviction, termination, poddisruptionbudget]

order: 3
series: "쿠버네티스 Node Drain"
series_order: 3

status: "wip"
toc: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [translation, research]
  model: ["claude-opus-5-5"]
  review: "reviewing"
---

# 축출 API와 Pod 종료 {#api-initiated-eviction}

> **원문:** [API-initiated Eviction](https://kubernetes.io/docs/concepts/scheduling-eviction/api-eviction/) · [Termination of Pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/) · The Kubernetes Authors · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)
> 이 문서는 원문을 학습 목적으로 재구성하고 역자 주와 다이어그램을 더했다. 두 원문을 합본해 축출 요청 하나가 처리되는 시간 순서(요청, 판정, 삭제, 종료, 강제 종료, 문제 해결)로 절을 다시 배치했고, Termination of Pods에서는 도입부와 종료 흐름, 강제 종료 절만 옮겼다. 두괄식 종합 결론을 선두에 두고 대응 도형 없는 다이어그램 두 장을 실었다. 문서 본문과 코드 예시는 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.ko)을 따른다. 비공식 번역이며 원저작자와 프로젝트의 공인을 받지 않았다. 원문과 번역이 어긋날 경우 원문이 우선한다.
> 원문 시점 API-initiated Eviction 2026-11-02(256cae0a8f) · Termination of Pods 2026-06-06(82825da164) · 번역 2026-12-07

## 결론 {#conclusion}

API 기반 축출(API-initiated eviction)은 Pod에 `Eviction` 객체를 만드는 요청이며, 정책 검사를 거치는 `DELETE`에 해당한다. `kubectl drain`도 이 API로 Pod을 축출한다. 축출 API는 PodDisruptionBudget(PDB)과 `terminationGracePeriodSeconds`를 모두 따른다.

API 서버의 판정은 세 가지 응답으로 나뉜다. 축출이 허용되면 `200 OK`, PDB 때문에 지금은 허용할 수 없으면 `429 Too Many Requests`, 같은 Pod을 PDB 여러 개가 가리키는 것 같은 잘못된 설정이면 `500 Internal Server Error`다. Pod을 선택하는 PDB가 없으면 항상 `200 OK`다. `429`는 나중에 다시 시도하면 통과할 수 있지만, 설정 오류로 생긴 `500`은 사람이 개입하기 전까지 풀리지 않는다.

축출이 허용된 뒤의 종료는 **유예 기간 하나** 안에서 진행된다. 삭제 요청 시점에 유예 기간(기본 30초)이 기록되고, kubelet은 `preStop` 훅을 실행한 다음 TERM 신호를 보낸다. 유예 기간이 끝날 때까지 남아 있는 프로세스는 KILL 신호로 정리된다. `preStop` 실행과 TERM 이후의 정리가 같은 유예 기간을 나눠 쓰므로, `preStop`이 길면 `terminationGracePeriodSeconds`를 늘려야 한다. 종료가 시작되면 종료 중인 Pod의 엔드포인트는 일반 트래픽에서 빠진다.

`--grace-period=0 --force`로 하는 **강제 삭제**는 kubelet의 종료 확인을 기다리지 않고 API 객체를 즉시 지운다. 실제 프로세스는 노드에서 계속 실행될 수 있으므로 신중하게 써야 한다.

축출이 `429`나 `500`에서 멈추면 원인이 된 자동화 작업을 멈추고 애플리케이션을 조사하거나, 잠시 기다린 뒤 Pod을 직접 삭제한다. 직접 삭제는 축출 API를 거치지 않으므로 PDB를 우회한다.

## 축출 API 개요 {#overview}

API 기반 축출은 [Eviction API](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.37/#create-eviction-pod-v1-core)로 `Eviction` 객체를 만들어 Pod의 그레이스풀 종료(graceful termination)를 일으키는 과정이다.

축출은 Eviction API를 직접 호출하거나, [`kubectl drain`](./kubectl-drain) 명령 같은 [API 서버](https://kubernetes.io/docs/concepts/architecture/#kube-apiserver) 클라이언트를 이용해 프로그래밍 방식으로 요청할 수 있다. 요청하면 `Eviction` 객체가 만들어지고, API 서버는 이 객체에 따라 Pod을 종료한다.

API 기반 축출은 설정한 [`PodDisruptionBudget`](./pod-disruption-budget)과 [`terminationGracePeriodSeconds`](#graceful-termination)를 따른다.

API로 Pod의 `Eviction` 객체를 만드는 작업은 정책 검사를 거치는 Pod [`DELETE` 작업](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#delete-delete-a-pod)에 해당한다.

## 축출 API 호출 {#calling-the-eviction-api}

[쿠버네티스 언어별 클라이언트](https://kubernetes.io/docs/tasks/administer-cluster/access-cluster-api/#programmatic-access-to-the-api)로 쿠버네티스 API에 접근해 `Eviction` 객체를 만들 수 있다. 이렇게 하려면 다음 예처럼 시도할 작업을 POST로 보낸다.

```json
{
  "apiVersion": "policy/v1",
  "kind": "Eviction",
  "metadata": {
    "name": "quux",
    "namespace": "default"
  }
}
```

또는 다음 예처럼 `curl`이나 `wget`으로 API에 접근해 축출 작업을 시도할 수도 있다.

```bash
curl -v -H 'Content-type: application/json' https://your-cluster-api-endpoint.example/api/v1/namespaces/default/pods/quux/eviction -d @eviction.json
```

## 축출 판정과 Pod 삭제 {#how-api-initiated-eviction-works}

![축출 요청 판정 다이어그램. Eviction 객체를 POST하면 API 서버가 승인 검사를 거친다. Pod을 선택하는 PDB가 없거나 PDB 하나의 허용 중단 수가 1 이상이면 200 OK로 Pod 삭제가 시작되고, 허용 중단 수가 0이면 429 Too Many Requests, PDB 둘 이상이 같은 Pod을 선택하면 500 Internal Server Error가 돌아온다.](./_embeds/img/api-initiated-eviction/eviction_response_flow.svg)

*이 그림은 원문이 응답 목록과 문장으로 서술한 판정을 2편의 PDB 상태 필드와 엮어 한 장으로 종합한 것이다(논리적 추론에 따른 배치). 대응하는 단일 도형은 원문에 없다.*

### 응답 코드 {#eviction-responses}

API로 축출을 요청하면 API 서버는 승인 검사(admission check)를 수행하고 다음 가운데 하나로 응답한다.

- `200 OK`: 축출이 허용된다. `Eviction` 서브리소스가 만들어지고, Pod URL에 `DELETE` 요청을 보낸 것처럼 Pod이 삭제된다.
- `429 Too Many Requests`: 설정된 [PodDisruptionBudget](./disruptions) 때문에 지금은 축출이 허용되지 않는다. 나중에 다시 시도하면 축출될 수 있다. API 속도 제한(rate limiting) 때문에 이 응답이 올 수도 있다.
- `500 Internal Server Error`: 잘못된 설정 때문에 축출이 허용되지 않는다. 같은 Pod을 PodDisruptionBudget 여러 개가 가리키는 경우가 그 예다.

축출하려는 Pod이 PodDisruptionBudget이 있는 워크로드에 속하지 않으면, API 서버는 항상 `200 OK`를 반환하고 축출을 허용한다.

> **역자 주 · 보충**
> `429`는 2편에서 본 PDB 상태의 `disruptionsAllowed`가 0인 상태에서 돌아오는 응답으로 읽으면 된다(논리적 추론에 따른 연결). 축출을 처리한 API 서버는 그 Pod을 PDB 상태의 [`disruptedPods`](https://kubernetes.io/docs/reference/kubernetes-api/policy-resources/pod-disruption-budget-v1/)에 기록한다. 이 기록은 중단 컨트롤러가 그 Pod의 삭제 표시를 확인할 때까지 남고, 삭제가 일어나지 않으면 일정 시간 뒤 컨트롤러가 지운다. `500`이 가리키는 설정 오류는 [1편](./disruptions#budget-basis)과 [2편](./pod-disruption-budget#specifying-a-poddisruptionbudget)의 셀렉터 중복 경고와 같은 상황이다. 축출이 승인된 Pod에는 1편에서 본 `DisruptionTarget` [컨디션](./disruptions#pod-disruption-conditions)이 `EvictionByEvictionAPI` 사유로 붙는다.

### 승인 뒤 삭제 단계 {#eviction-deletion-steps}

API 서버가 축출을 허용하면 Pod은 다음 순서로 삭제된다.

1. API 서버의 `Pod` 리소스에 삭제 타임스탬프(deletion timestamp)가 기록된다. 이후 API 서버는 이 `Pod` 리소스를 종료 상태로 간주한다. `Pod` 리소스에는 설정된 유예 기간도 함께 기록된다.
2. 로컬 Pod이 실행 중인 노드의 [kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet)이 `Pod` 리소스에 종료 표시가 된 것을 감지하고, 로컬 Pod의 그레이스풀 종료를 시작한다.
3. kubelet이 Pod을 종료하는 동안 컨트롤 플레인은 [EndpointSlice](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/) 객체에서 그 Pod을 제거한다. 그 결과 컨트롤러는 더 이상 그 Pod을 유효한 객체로 보지 않는다.
4. Pod의 유예 기간이 끝나면 kubelet은 로컬 Pod을 강제로 종료한다.
5. kubelet은 API 서버에 `Pod` 리소스를 제거하라고 알린다.
6. API 서버가 `Pod` 리소스를 삭제한다.

> **역자 주 · 검증**
> 3단계는 EndpointSlice에서 Pod을 제거한다고 쓰지만, 아래 [Pod 종료 흐름](#pod-termination-flow)의 원문은 종료 중인 Pod의 엔드포인트가 즉시 제거되지 않고 종료 중 상태로 노출된다고 더 자세히 설명한다. 두 원문의 차이는 모순이 아니라 상세도의 차이다. 종료 중인 엔드포인트는 `ready`가 `false`라 로드 밸런서의 일반 트래픽에서 빠지므로, 트래픽 관점에서는 제거한 것과 같은 효과를 낸다(논리적 추론에 따른 해석).

## 그레이스풀 종료 원리 {#graceful-termination}

Pod은 클러스터 노드에서 실행되는 프로세스를 나타낸다. 그래서 프로세스가 더 이상 필요 없을 때는 `KILL` 신호로 갑자기 멈춰 정리할 기회를 잃게 하지 말고, 그레이스풀 종료를 거치게 하는 것이 중요하다.

설계 목표는 사용자가 삭제를 요청하고 프로세스가 언제 종료되는지 알 수 있게 하면서도, 삭제가 결국 완료되도록 보장하는 것이다. Pod 삭제를 요청하면 클러스터는 Pod을 강제로 종료하기 전까지 주어진 유예 기간을 기록하고 추적한다. 이렇게 강제 종료 시점을 추적하는 상태에서 [kubelet](https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet)이 그레이스풀 종료를 시도한다.

일반적인 그레이스풀 종료에서 kubelet은 컨테이너 런타임에 요청해 Pod의 컨테이너를 멈추려고 시도한다. 이때 각 컨테이너의 메인 프로세스에 먼저 유예 기간 타임아웃과 함께 TERM(SIGTERM) 신호를 보낸다. 컨테이너를 멈추는 요청은 컨테이너 런타임이 비동기로 처리하며, 처리 순서는 보장되지 않는다. 많은 컨테이너 런타임은 컨테이너 이미지에 정의된 `STOPSIGNAL` 값을 따르며, 그 값이 TERM과 다르면 TERM 대신 이미지에 설정된 STOPSIGNAL을 보낸다. 유예 기간이 끝나면 남은 프로세스에 KILL 신호를 보내고, 그다음 [API 서버](https://kubernetes.io/docs/concepts/architecture/#kube-apiserver)에서 Pod을 삭제한다. 프로세스 종료를 기다리는 동안 kubelet이나 컨테이너 런타임의 관리 서비스가 재시작되면, 클러스터는 원래 유예 기간 전체를 포함해 처음부터 다시 시도한다.

> **역자 주 · 보충**
> 이 합본은 Termination of Pods의 Stop Signals 절을 옮기지 않았다. 이미지에 정지 신호가 없을 때 쓰는 런타임 기본값과, 컨테이너마다 정지 신호를 지정하는 알파 기능은 [원문 Stop Signals 절](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/#pod-termination-stop-signals)에서 볼 수 있다.

## Pod 종료 흐름 {#pod-termination-flow}

![Pod 종료 타임라인 다이어그램. 삭제 요청 시점부터 유예 기간이 시작되고, kubelet은 preStop 훅을 실행한 뒤 TERM 신호를 보낸다. 유예 기간이 끝나면 preStop이 아직 실행 중일 때만 2초를 한 번 연장하고, 남은 프로세스에 SIGKILL을 보낸 뒤 Pod을 종료 페이즈로 바꾸고 API 객체를 삭제한다. 같은 시각 컨트롤 플레인은 엔드포인트를 종료 중으로 표시해 일반 트래픽에서 뺀다.](./_embeds/img/api-initiated-eviction/pod_termination_timeline.svg)

*이 그림은 원문이 번호 목록으로 서술한 종료 단계를 유예 기간 기준의 시간 축 위에 한 장으로 종합한 것이다(논리적 추론에 따른 배치). 대응하는 단일 도형은 원문에 없다.*

Pod 종료 흐름을 예와 함께 살펴본다.

1. `kubectl` 도구로 특정 Pod을 기본 유예 기간(30초)으로 직접 삭제한다.

2. API 서버의 Pod에 유예 기간과 함께, 그 시각이 지나면 Pod을 "죽은" 것으로 간주하는 시각이 기록된다. 삭제 중인 Pod을 `kubectl describe`로 확인하면 "Terminating"으로 표시된다. Pod이 실행 중인 노드에서는, Pod에 종료 표시가 된 것(그레이스풀 셧다운 기간이 설정된 것)을 kubelet이 확인하는 즉시 로컬 Pod 종료 절차를 시작한다.

   1. Pod의 컨테이너 가운데 하나라도 `preStop` [훅(hook)](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)을 정의했고 Pod 스펙의 `terminationGracePeriodSeconds`가 0이 아니면, kubelet은 컨테이너 안에서 그 훅을 실행한다. `terminationGracePeriodSeconds`의 기본값은 30초다.

      유예 기간이 끝난 뒤에도 `preStop` 훅이 계속 실행 중이면, kubelet은 유예 기간을 한 번만 2초 연장해 달라고 요청한다.

   ::: info 참고
   `preStop` 훅이 기본 유예 기간보다 오래 걸린다면 그에 맞게 `terminationGracePeriodSeconds`를 수정해야 한다.
   :::

   2. kubelet은 컨테이너 런타임이 각 컨테이너의 1번 프로세스에 TERM 신호를 보내게 한다.

      Pod에 [사이드카 컨테이너](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)가 정의되어 있으면 [별도의 종료 순서](https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/#termination-with-sidecars)가 적용된다. 그렇지 않으면 Pod의 컨테이너는 서로 다른 시각에 임의의 순서로 TERM 신호를 받는다. 종료 순서가 중요하다면 `preStop` 훅으로 동기화하거나 사이드카 컨테이너로 바꾸는 방안을 검토한다.

3. kubelet이 Pod의 그레이스풀 종료를 시작하는 것과 동시에, 컨트롤 플레인은 종료 중인 그 Pod을 EndpointSlice 객체에서 제거할지 평가한다. 이 EndpointSlice 객체는 [셀렉터](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)가 설정된 [서비스(Service)](https://kubernetes.io/docs/concepts/services-networking/service/)를 나타낸다. [ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)과 다른 워크로드 리소스는 종료 중인 Pod을 더 이상 서비스 중인 유효한 레플리카로 취급하지 않는다.

   천천히 종료되는 Pod은 일반 트래픽을 계속 처리하지 말고, 종료를 시작해 열린 연결의 처리를 마쳐야 한다. 어떤 애플리케이션은 열린 연결을 마무리하는 데서 그치지 않고, 세션 드레이닝(session draining)과 완료처럼 더 세심한 종료가 필요하다.

   종료 중인 Pod을 나타내는 엔드포인트는 EndpointSlice에서 즉시 제거되지 않는다. 대신 EndpointSlice API가 [종료 중 상태](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/#conditions)를 나타내는 상태 값을 노출한다. 종료 중인 엔드포인트의 `ready` 상태는 1.26 이전 버전과의 하위 호환을 위해 항상 `false`이므로, 로드 밸런서는 이 엔드포인트를 일반 트래픽에 쓰지 않는다.

   종료 중인 Pod에서 트래픽 드레이닝이 필요하면, 실제 준비 상태는 `serving` 컨디션으로 확인할 수 있다. 연결 드레이닝을 구현하는 방법은 튜토리얼 [Pods And Endpoints Termination Flow](https://kubernetes.io/docs/tutorials/services/pods-and-endpoint-termination-flow/)에서 자세히 볼 수 있다.

4. kubelet은 Pod이 확실히 종료되도록 마무리한다.

   1. 유예 기간이 끝났는데 Pod에 아직 실행 중인 컨테이너가 있으면 kubelet이 강제 종료를 시작한다. 컨테이너 런타임은 Pod의 모든 컨테이너에서 아직 실행 중인 프로세스에 `SIGKILL`을 보낸다. 컨테이너 런타임이 숨겨진 `pause` 컨테이너를 쓴다면 kubelet은 그 컨테이너도 정리한다.
   2. kubelet은 컨테이너의 최종 상태에 따라 Pod을 종료 페이즈(`Failed` 또는 `Succeeded`)로 전환한다.
   3. kubelet은 유예 기간을 0(즉시 삭제)으로 설정해 API 서버에서 Pod 객체를 강제로 제거하게 한다.
   4. API 서버가 Pod의 API 객체를 삭제한다. 이후 어떤 클라이언트에서도 그 객체가 보이지 않는다.

> **역자 주 · 보충**
> 유예 기간은 `preStop` 훅 실행과 그 뒤 컨테이너의 정상 종료를 합친 전체 시간에 적용된다. `preStop` 훅은 TERM 신호와 비동기로 실행되지 않으며, 훅이 끝나야 TERM을 보낼 수 있다([Container Lifecycle Hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)). 예를 들어 기본 유예 기간 30초 가운데 `preStop`이 20초를 쓰면, 애플리케이션이 TERM을 받고 정리할 시간은 10초가 남는다.

## 강제 종료 {#pod-termination-forced}

::: warning 주의
강제 삭제는 일부 워크로드와 그 Pod에 지장을 줄 수 있다.
:::

기본적으로 모든 삭제는 30초의 유예 기간을 둔 그레이스풀 종료로 진행된다. `kubectl delete` 명령은 `--grace-period=<seconds>` 옵션으로 기본값 대신 원하는 값을 지정할 수 있게 한다.

유예 기간을 `0`으로 설정하면 API 서버에서 Pod을 즉시 강제로 삭제한다. Pod이 아직 노드에서 실행 중이었다면, 이 강제 삭제를 계기로 kubelet이 즉시 정리를 시작한다.

kubectl로 강제 삭제를 하려면 `--grace-period=0`과 함께 `--force` 플래그를 추가로 지정해야 한다.

강제 삭제를 수행하면 API 서버는 Pod이 실행되던 노드에서 종료되었다는 kubelet의 확인을 기다리지 않는다. API에서 Pod을 즉시 제거하므로 같은 이름으로 새 Pod을 만들 수 있다. 노드에서는 즉시 종료하도록 설정된 Pod도 강제로 종료되기 전에 짧은 유예 기간을 받는다.

::: warning 주의
즉시 삭제는 실행 중인 리소스가 종료되었다는 확인을 기다리지 않는다. 그 리소스는 클러스터에서 무기한 계속 실행될 수 있다.
:::

StatefulSet에 속한 Pod을 강제로 삭제해야 한다면 [StatefulSet Pod 강제 삭제](https://kubernetes.io/docs/tasks/run-application/force-delete-stateful-set-pod/) 작업 문서를 참고한다.

> **역자 주 · 주의**
> `kubectl drain`에도 `--force` 플래그가 있지만 뜻이 다르다. 드레인의 `--force`는 컨트롤러를 선언하지 않은 Pod이 있어도 드레인을 계속하라는 뜻이며([kubectl drain 레퍼런스](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_drain/)), 유예 기간 없는 강제 삭제가 아니다. 드레인에서 PDB를 건너뛰는 옵션은 축출 대신 삭제를 쓰게 하는 `--disable-eviction`이다. 두 옵션은 [4편](./kubectl-drain)에서 다룬다.

## 멈춘 축출 문제 해결 {#troubleshooting-stuck-evictions}

애플리케이션이 고장 상태에 빠져, 사람이 개입할 때까지 Eviction API가 `429`나 `500` 응답만 반환하는 경우가 있다. 예를 들어 ReplicaSet이 애플리케이션의 Pod을 만들었는데 새 Pod이 `Ready` 상태가 되지 않으면 이런 일이 생긴다. 마지막으로 축출된 Pod의 종료 유예 기간이 긴 경우에도 이런 동작을 볼 수 있다.

축출이 멈춘 것을 발견하면 다음 해결책 가운데 하나를 시도한다.

- 문제를 일으키는 자동화 작업을 중단하거나 일시 정지한다. 작업을 다시 시작하기 전에 멈춘 애플리케이션을 조사한다.
- 잠시 기다린 다음, Eviction API를 쓰는 대신 클러스터 컨트롤 플레인에서 Pod을 직접 삭제한다.

> **역자 주 · 주의**
> 두 번째 해결책인 직접 삭제는 축출 API를 거치지 않으므로 PDB를 우회한다([1편 주의 상자](./disruptions#voluntary-disruptions)). 멈춘 축출의 대상 Pod 자체가 `Running`이지만 정상이 아닌 Pod이라면, 직접 삭제하기 전에 2편의 [비정상 Pod 축출 정책](./pod-disruption-budget#unhealthy-pod-eviction-policy)을 `AlwaysAllow`로 바꿔 축출되게 하는 방법이 있다. 대상 Pod은 정상인데 예산이 바닥난 경우에는 이 정책으로 풀리지 않는다.

## 역자 주 · 적용 {#translator-notes-application}

### 축출 API 직접 호출 {#eviction-api-practice}

원문의 `curl` 예시에는 인증 정보가 없어 실제 클러스터에 그대로 보낼 수 없다. `kubectl proxy`를 쓰면 인증을 kubectl에 맡기고 로컬 주소로 API를 호출할 수 있다.

1. **로컬 프록시 실행.** 한 터미널에서 `kubectl proxy`를 실행하고, 출력에 나온 로컬 주소(`Starting to serve on ...`)를 확인한다.
2. **축출 요청.** 원문의 JSON에서 `name`과 `namespace`를 실습용 Pod으로 바꿔 `eviction.json`으로 저장한다. 다른 터미널에서 `curl -v -H 'Content-type: application/json' http://<로컬 주소>/api/v1/namespaces/<네임스페이스>/pods/<이름>/eviction -d @eviction.json`을 실행한다. 응답 코드를 확인하고, `kubectl get pod -w`로 Pod이 `Terminating`을 거쳐 사라지는지 본다.
3. **`429` 재현.** 레플리카 2개인 Deployment에 `minAvailable: 2`인 PDB를 만들고, 그 Deployment의 Pod 하나에 같은 요청을 보낸다. `429` 응답과 함께 PDB 때문에 축출할 수 없다는 메시지가 오는지 확인한다.
4. **`500` 재현.** 같은 Pod을 선택하는 PDB를 하나 더 만들고 다시 요청한다. `500` 응답을 확인한 뒤, 실습에 쓴 PDB를 모두 지운다.

### preStop과 유예 기간 확인 {#grace-period-practice}

`preStop`이 유예 기간을 나눠 쓰는 모습은 삭제에 걸리는 시간으로 확인할 수 있다. TERM을 받으면 바로 종료하는 nginx 이미지처럼, 메인 프로세스가 TERM을 처리하는 이미지를 쓴다.

1. **유예 기간보다 긴 `preStop`.** `preStop`에서 `sleep 20`을 실행하고 `terminationGracePeriodSeconds`를 10으로 둔 Pod을 만든다. `time kubectl delete pod <이름>`으로 삭제 시간을 잰다. 유예 기간 10초에 2초 연장이 더해져 약 12초 뒤 KILL로 끝나는지 확인한다.
2. **유예 기간 안에 끝나는 `preStop`.** 같은 Pod을 `terminationGracePeriodSeconds: 30`으로 다시 만들고 삭제 시간을 잰다. `preStop`이 20초 만에 끝난 뒤 TERM을 받은 nginx가 바로 종료하므로 약 20초가 걸리는지 확인한다.

<!-- REVIEW-REQUIRED · 경험 슬롯
     직접 실습·검증한 결과가 있으면 아래 블록의 주석을 풀고 1인칭으로 채운다.
     없으면 이 주석 블록째로 삭제한다. 채우지 않은 채 draft를 해제하지 않는다.
> **역자 주 · 적용(경험)**
> <1차 경험을 1인칭으로>
-->

## 다음 편 {#whats-next}

- [4편 `kubectl drain` 절차](./kubectl-drain)에서는 이 문서의 축출 API를 노드 단위로 호출해 노드를 안전하게 드레인하는 절차와 옵션을 다룬다.
- [5편 노드 정지와 복구](./node-shutdown)에서는 kubelet이 감지한 노드 종료와 감지하지 못한 노드 종료, 그 뒤의 복구를 다룬다.
- [6편 노드 자원 압박에 의한 축출](./node-pressure-eviction)에서는 API 기반 축출과 다른, kubelet이 직접 수행하는 축출을 다룬다.
- [2편 PodDisruptionBudget 설정](./pod-disruption-budget)에서 이 문서의 `429` 판정을 결정하는 예산 설정을 다시 볼 수 있다.
- 원문이 함께 안내하는 문서는 다음과 같다.
  - [Pod 우선순위와 선점](https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/)
  - [Pod 라이프사이클](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
  - 종료 중에 쓰는 `preStop` 훅을 포함한 [컨테이너 라이프사이클 훅](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)
  - [사이드카 컨테이너](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
  - 종료 중 연결 드레이닝을 다루는 튜토리얼 [Pods And Endpoints Termination Flow](https://kubernetes.io/docs/tutorials/services/pods-and-endpoint-termination-flow/)
  - [StatefulSet Pod 강제 삭제](https://kubernetes.io/docs/tasks/run-application/force-delete-stateful-set-pod/)

## 참고 출처 {#references}

**원문이 링크한 출처**

- Kubernetes API Reference, Create Eviction(v1.37): <https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.37/#create-eviction-pod-v1-core>
- Kubernetes, Cluster Architecture(kube-apiserver): <https://kubernetes.io/docs/concepts/architecture/#kube-apiserver>
- Kubernetes, Specifying a Disruption Budget for your Application: <https://kubernetes.io/docs/tasks/run-application/configure-pdb/>
- Kubernetes, Termination of Pods: <https://kubernetes.io/docs/concepts/workloads/pods/pod-termination/>
- Kubernetes API Reference, Pod(delete): <https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/#delete-delete-a-pod>
- Kubernetes, Access Clusters Using the Kubernetes API(프로그래밍 방식 접근): <https://kubernetes.io/docs/tasks/administer-cluster/access-cluster-api/#programmatic-access-to-the-api>
- Kubernetes, Disruptions: <https://kubernetes.io/docs/concepts/workloads/pods/disruptions/>
- Kubernetes, kubelet: <https://kubernetes.io/docs/reference/command-line-tools-reference/kubelet>
- Kubernetes, EndpointSlices: <https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/>
- Kubernetes, Container Lifecycle Hooks: <https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/>
- Kubernetes, Sidecar Containers: <https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/>
- Kubernetes, Labels and Selectors: <https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/>
- Kubernetes, Service: <https://kubernetes.io/docs/concepts/services-networking/service/>
- Kubernetes, ReplicaSet: <https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/>
- Kubernetes, Pods And Endpoints Termination Flow: <https://kubernetes.io/docs/tutorials/services/pods-and-endpoint-termination-flow/>
- Kubernetes, Force Delete StatefulSet Pods: <https://kubernetes.io/docs/tasks/run-application/force-delete-stateful-set-pod/>
- Kubernetes, Node-pressure Eviction: <https://kubernetes.io/docs/concepts/scheduling-eviction/node-pressure-eviction/>
- Kubernetes, Pod Priority and Preemption: <https://kubernetes.io/docs/concepts/scheduling-eviction/pod-priority-preemption/>
- Kubernetes, Pod Lifecycle: <https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/>
- Kubernetes, Safely Drain a Node: <https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/>

**역자 검증 출처**

- API-initiated Eviction 최종 수정 커밋: <https://github.com/kubernetes/website/commit/256cae0a8fe6f9b33dfbd047b2e52e142fec662a>
- Termination of Pods 최종 수정 커밋: <https://github.com/kubernetes/website/commit/82825da164d64f6b16c3348c62ba6c30ba34548a>
- 라이선스 근거, kubernetes/website 루트 LICENSE(CC BY 4.0): <https://github.com/kubernetes/website/blob/main/LICENSE>
- Creative Commons, CC BY 4.0 국문 요약: <https://creativecommons.org/licenses/by/4.0/deed.ko>
- Kubernetes API Reference, PodDisruptionBudget(status.disruptedPods): <https://kubernetes.io/docs/reference/kubernetes-api/policy-resources/pod-disruption-budget-v1/>
- Kubernetes, kubectl drain 레퍼런스: <https://kubernetes.io/docs/reference/kubectl/generated/kubectl_drain/>
