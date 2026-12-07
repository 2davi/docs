---
title: "Proxmox VE 클러스터 해체"
date: 2026-12-04
lastmod: 2026-12-04
author: "Davi"
description: "Cluster Join한 3노드 Proxmox VE 클러스터를 재설치 없이 해체해 세 노드를 단독 노드로 되돌리는 실행 절차. 사전 점검, 쿼럼 변화에 맞춘 분리 순서, 잔여 설정 정리, 결과 검증을 순서대로 정리했다."
slug: "cluster-dissolution"
section: "notes"
category: "linux/proxmox"
tags: [proxmox, cluster, pvecm, corosync, pmxcfs, quorum, fencing]
order: 1
series: ~
series_order: ~
status: "active"
draft: false
search: true
toc: true
difficulty: intermediate
version: "Proxmox VE 9.2"
ai_assistance:
  authorship: "ai-drafted"
  role: [drafting, research]
  model: ["claude-opus-5.5"]
  review: "reviewed"
---

# Proxmox VE 클러스터 해체

## 개요 {#overview}

노드 3개로 구성한 Proxmox VE 클러스터를 해체하는 절차를 정리한다. 목표는 세 노드를 재설치하지 않고 각각 단독 노드(standalone node)로 되돌리는 것이다. 클러스터를 다시 해체해야 할 때 이 문서를 위에서부터 읽으며 그대로 실행할 수 있도록, 각 단계의 주의 사항을 그 단계 앞에 적었다.

절차의 뼈대는 공식 문서의 [Separate a Node Without Reinstalling](https://pve.proxmox.com/pve-docs/chapter-pvecm.html#pvecm_separate_node_without_reinstall)이다. 이 절차를 노드마다 한 번씩 반복하고, 마지막으로 남은 노드에는 같은 절차 중 노드 자신에게 실행하는 부분만 적용한다.

공식 문서는 이 방식을 권장 방식으로 보지 않는다. 확신이 없으면 노드를 끄고 `pvecm delnode`로 제거한 뒤 재설치하는 [Remove a Cluster Node](https://pve.proxmox.com/pve-docs/chapter-pvecm.html#_remove_a_cluster_node) 절차를 쓰라고 안내한다. 재설치 경로는 [§9](#reinstall-path)에 따로 정리했다.

## 환경 정보 {#environment}

| 항목      | 내용                                                                   |
| --------- | ---------------------------------------------------------------------- |
| 대상 버전 | Proxmox VE 9.2                                                         |
| 노드 수   | 3                                                                      |
| 노드 이름 | `pve1`, `pve2`, `pve3` (본문 표기용. 실제 노드 이름으로 바꿔 실행한다) |
| 전제      | 공유 스토리지(shared storage)와 PVE 내장 Ceph를 쓰지 않는 구성         |

---

## 0. 노드 역할 지정 {#node-roles}

시작 전에 실제 노드 이름을 본문의 `pve1`, `pve2`, `pve3`에 대응시킨다.

```bash
pvecm nodes
```

`pve1`은 마지막까지 클러스터에 남아 delnode를 실행하는 노드다. 웹 GUI에 주로 접속하던 노드나, 해체 뒤에도 계속 쓸 노드를 `pve1`로 정하면 작업 중 접속 경로가 끊기지 않는다. 나머지 두 노드는 순서와 상관없이 `pve2`, `pve3`으로 정한다.

---

## 1. 사전 점검 {#pre-checks}

아래 항목은 분리 작업을 시작하기 전에 모두 끝낸다. 분리 절차는 설정 파일을 직접 지우므로, 중간에 문제가 생기면 이전 상태로 되돌리기 어렵다.

### 1.1 백업 {#backup}

모든 노드의 VM과 컨테이너를 `vzdump` 또는 Proxmox Backup Server로 백업한다([Backup and Restore](https://pve.proxmox.com/pve-docs/chapter-vzdump.html)).

### 1.2 HA 리소스 제거 {#ha-removal}

HA 리소스가 활성 상태인 노드가 쿼럼(quorum)을 잃으면, 그 노드는 watchdog 갱신을 멈추고 자체 펜싱(self-fencing)으로 재시작된다([High Availability: Fencing](https://pve.proxmox.com/pve-docs/chapter-ha-manager.html#ha_manager_fencing)). 이 절차의 [§6.2](#delnode-pve2)에서 `pve1`은 일시적으로 혼자 남아 쿼럼을 잃는다. 그 시점에 HA 리소스가 남아 있으면 `pve1`이 재부팅된다.

```bash
# HA 리소스 목록 확인
ha-manager status

# 리소스마다 실행 (예: vm:101)
ha-manager remove <sid>
```

HA 규칙(rule)과 그룹도 함께 삭제한다. GUI에서는 **Datacenter → HA**에서 처리한다. `ha-manager status`에 리소스가 하나도 남지 않은 것을 확인한 뒤 다음 단계로 넘어간다.

### 1.3 스토리지 복제 작업 제거 {#replication-removal}

공식 문서는 노드 제거 전에 그 노드가 관련된 복제 작업(replication job)을 모두 지우라고 한다. 복제 대상 VM을 마이그레이션하면 복제 방향이 바뀌므로, VM을 옮기는 과정에서 그 노드를 향하는 새 작업이 생길 수 있다.

```bash
pvesr list
pvesr delete <job-id>
```

GUI에서는 **Datacenter → Replication**에서 처리한다.

### 1.4 공유 스토리지 분리 {#shared-storage}

NFS나 iSCSI 같은 스토리지를 여러 노드가 함께 쓰고 있다면 분리 전에 정리한다. 분리된 노드도 공유 스토리지에 계속 접근할 수 있지만, 스토리지 잠금(locking)은 클러스터 경계를 넘어서 동작하지 않는다. 공유 스토리지는 VMID 충돌의 원인도 된다.

공식 문서는 각 노드만 접근하는 스토리지(새 NFS export, 새 Ceph 풀 등)를 만들고 데이터와 VM을 그쪽으로 옮기라고 안내한다.

### 1.5 QDevice 제거 {#qdevice-removal}

QDevice를 구성했다면 먼저 제거한다.

```bash
pvecm qdevice remove
```

### 1.6 Ceph 사용 여부 확인 {#ceph-check}

PVE 내장 Ceph를 쓰는 클러스터에는 이 문서의 절차를 그대로 적용하지 않는다. OSD, 모니터, 매니저, 메타데이터 서버를 노드별로 해체하는 작업이 먼저 필요하다. 이 과정은 [Remove a Cluster Node](https://pve.proxmox.com/pve-docs/chapter-pvecm.html#_remove_a_cluster_node)의 Ceph 항목을 따른다.

---

## 2. 작업 순서와 쿼럼 변화 {#order-and-quorum}

작업 순서는 `pve3` 분리, `pve2` 분리, `pve1` 단독 전환이다. 노드마다 1표를 가지며, 쿼럼은 기대 투표 수(expected votes)의 과반수(`floor(expected / 2) + 1`)다([Quorum](https://pve.proxmox.com/pve-docs/chapter-pvecm.html#_quorum)).

| 시점                    | 클러스터 멤버  | 기대 투표 수 | 쿼럼 | 상태           |
| ----------------------- | -------------- | ------------ | ---- | -------------- |
| 작업 전                 | pve1·pve2·pve3 | 3            | 2    | 정상           |
| `pve3` 분리 직후        | pve1·pve2      | 3            | 2    | 2표 확보, 정상 |
| `pve3` delnode 이후     | pve1·pve2      | 2            | 2    | 정상           |
| `pve2` 분리 직후        | pve1           | 2            | 2    | 1표, 쿼럼 상실 |
| `pvecm expected 1` 이후 | pve1           | 1            | 1    | 쓰기 가능      |

`pve3`이 빠질 때는 남은 두 노드가 쿼럼을 유지한다. `pve2`가 빠지는 순간에는 `pve1`이 쿼럼을 잃고 `/etc/pve`가 읽기 전용이 된다. [§6.2](#delnode-pve2)의 `pvecm expected 1`은 이 상태를 풀기 위한 명령이다.

---

## 3. pve3 분리 {#separate-pve3}

`pve3`에서 실행한다.

```bash
# 클러스터 파일시스템과 corosync 중지
systemctl stop pve-cluster
systemctl stop corosync

# pmxcfs를 로컬 모드로 기동 (쿼럼 없이 /etc/pve 쓰기 가능)
pmxcfs -l

# corosync 설정 삭제
rm /etc/pve/corosync.conf
rm -r /etc/corosync/*

# 클러스터 ID 삭제 (노드가 자기 ID를 새로 생성하게 한다)
rm /etc/pve/cluster-id

# 로컬 모드 pmxcfs 종료 후 정상 서비스로 재기동
killall pmxcfs
systemctl start pve-cluster
```

`pmxcfs -l`은 쿼럼 검사 없이 `/etc/pve`를 쓸 수 있게 하는 로컬 모드다. corosync 설정을 지운 뒤 `pve-cluster`를 다시 시작하면 pmxcfs는 클러스터 통신 없이 단독 노드로 동작한다.

## 4. 클러스터에서 pve3 제거 {#delnode-pve3}

`pve1`에서 실행한다. delnode는 클러스터에 남는 노드에서 실행해야 한다.

```bash
pvecm delnode pve3
pvecm nodes
```

`pvecm nodes` 출력에 `pve3`이 없는지 확인한다. 이어서 클러스터 쪽에 남은 `pve3`의 흔적을 지운다.

1. `/etc/pve/nodes/pve3` 디렉터리를 지운다. 노드 이름이 맞는지 먼저 확인한다. `pve3`의 VM 설정은 `pve3`의 로컬 설정 DB에도 남아 있으므로 여기서 지워도 사라지지 않는다.
2. `/etc/pve/priv/authorized_keys`에서 주석이 `root@pve3`인 줄을 지운다. 지우지 않으면 노드끼리 공개키 인증으로 계속 로그인할 수 있다.

```bash
ls /etc/pve/nodes/pve3        # 지우기 전에 내용 확인
rm -r /etc/pve/nodes/pve3
nano /etc/pve/priv/authorized_keys   # root@pve3 줄 삭제
```

## 5. pve3 잔여 설정 정리 {#cleanup-pve3}

`pve3`에서 실행한다. 먼저 공식 절차에 있는 잔여 파일을 지운다.

```bash
rm /var/lib/corosync/*
```

::: info 논리적 추론에 따른 절차
아래 정리는 공식 문서가 직접 다루지 않는다. 분리된 노드의 `/etc/pve`는 클러스터 시절 내용을 그대로 복사한 상태라서 다른 노드의 디렉터리가 남아 있다. 정리하지 않으면 GUI에 다른 노드가 오프라인 상태로 계속 표시된다. 그래서 §4의 정리를 반대 방향으로 한 번 더 적용한다.
:::

1. `pve3` 자신의 게스트 설정이 남아 있는지 확인한다.

    ```bash
    ls /etc/pve/nodes/pve3/qemu-server /etc/pve/nodes/pve3/lxc
    ```

2. 확인이 끝나면 다른 노드의 디렉터리를 지운다.

    ```bash
    rm -r /etc/pve/nodes/pve1 /etc/pve/nodes/pve2
    ```

3. `/etc/pve/priv/authorized_keys`에서 `root@pve1`, `root@pve2` 줄을 지운다.
4. `pvesm status`로 스토리지 상태를 확인한다. 이 노드에서 접근할 수 없어 inactive로 나오는 항목은 `/etc/pve/storage.cfg`에서 지운다.

---

## 6. pve2 분리와 제거 {#separate-pve2}

### 6.1 pve2 분리 {#separate-pve2-node}

`pve2`에서 실행한다. [§3](#separate-pve3)에서 `pve3`를 분리한 절차와 동일하다.

```bash
# 클러스터 파일시스템과 corosync 중지
systemctl stop pve-cluster
systemctl stop corosync

# pmxcfs를 로컬 모드로 기동 (쿼럼 없이 /etc/pve 쓰기 가능)
pmxcfs -l

# corosync 설정 삭제
rm /etc/pve/corosync.conf
rm -r /etc/corosync/*

# 클러스터 ID 삭제 (노드가 자기 ID를 새로 생성하게 한다)
rm /etc/pve/cluster-id

# 로컬 모드 pmxcfs 종료 후 정상 서비스로 재기동
killall pmxcfs
systemctl start pve-cluster
```

### 6.2 클러스터에서 pve2 제거 {#delnode-pve2}

`pve1`에서 실행한다.

`pve2`가 분리된 시점에 `pve1`은 쿼럼을 잃은 상태이므로 delnode가 실패한다. 공식 문서는 이 경우 `pvecm expected 1`로 기대 투표 수를 낮춘 뒤 delnode를 다시 실행하라고 안내한다.

```bash
# pvecm delnode pve2     # 쿼럼 상실로 실패하는 것이 정상
pvecm expected 1
pvecm delnode pve2
pvecm nodes
```

이어서 [§4](#delnode-pve3)와 같은 방식으로 `pve1`의 `/etc/pve/nodes/pve2`와 `authorized_keys`의 `root@pve2` 줄을 지운다.

### 6.3 pve2 잔여 설정 정리 {#cleanup-pve2}

`pve2`에서 실행한다. [§5](#cleanup-pve3)에서 `pve3`를 정리한 절차와 동일하다. 지울 대상은 `/etc/pve/nodes/pve1`, `/etc/pve/nodes/pve3`과 `authorized_keys`의 `root@pve1`, `root@pve3` 줄이다.

먼저 공식 절차에 있는 잔여 파일을 지운다.

```bash
rm /var/lib/corosync/*
```

1. `pve2` 자신의 게스트 설정이 남아 있는지 확인한다.

    ```bash
    ls /etc/pve/nodes/pve2/qemu-server /etc/pve/nodes/pve2/lxc
    ```

2. 확인이 끝나면 다른 노드의 디렉터리를 지운다.

    ```bash
    rm -r /etc/pve/nodes/pve1 /etc/pve/nodes/pve3
    ```

3. `/etc/pve/priv/authorized_keys`에서 `root@pve1`, `root@pve3` 줄을 지운다.
4. `pvesm status`로 스토리지 상태를 확인한다. 이 노드에서 접근할 수 없어 inactive로 나오는 항목은 `/etc/pve/storage.cfg`에서 지운다.

---

## 7. pve1 단독 노드 전환 {#standalone-pve1}

이 시점의 `pve1`은 멤버가 자기 하나뿐인 클러스터다. delnode를 대신 실행할 노드가 없으므로, [§3](#separate-pve3)의 명령과 `rm /var/lib/corosync/*`만 `pve1`에서 실행한다.

::: info 논리적 추론에 따른 절차
공식 문서의 분리 절차는 클러스터에 남는 노드가 있다는 전제로 쓰여 있고, 마지막 노드는 다루지 않는다. 다만 분리 절차 중 노드 자신에게 실행하는 부분이 corosync 설정과 클러스터 ID를 지우는 작업 전부이므로, 이 부분만으로 마지막 노드를 단독 노드로 되돌릴 수 있다고 판단했다.
:::

---

## 8. 결과 검증 {#verification}

세 노드에서 각각 실행한다.

```bash
pvecm status
systemctl status pve-cluster
ls /etc/pve/nodes
```

| 확인 항목                    | 기대 결과                                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------------------------- |
| `pvecm status`               | `Error: Corosync config '/etc/pve/corosync.conf' does not exist - is this node part of a cluster?` |
| `pve-cluster` 서비스         | active (단독 노드에서도 pmxcfs는 동작한다)                                                         |
| `/etc/pve/nodes`             | 자기 노드 디렉터리 하나만 존재                                                                     |
| GUI **Datacenter → Cluster** | Standalone node 표시                                                                               |

`pvecm status`의 오류는 클러스터 설정이 없다는 뜻이므로 정상 결과다.

---

## 9. 재설치를 전제로 하는 해체 {#reinstall-path}

노드를 재설치할 계획이라면 공식 권장 절차가 더 단순하다.

1. 대상 노드의 VM과 컨테이너를 다른 노드로 옮기거나 백업한다.
2. 대상 노드의 전원을 끈다. 기존 설정 그대로 클러스터 네트워크에서 다시 켜지지 않게 한다. 그대로 켜면 클러스터가 깨져 복구하기 어려워질 수 있다.
3. 남은 노드에서 `pvecm delnode <노드 이름>`을 실행한다. `could not kill node (error = cs_err_not_exist)` 오류는 무시해도 된다.
4. `/etc/pve/nodes/<노드 이름>`과 `authorized_keys`의 키를 정리한다.
5. 다시 쓸 노드는 Proxmox VE를 재설치한다.

마지막으로 남은 노드는 [§7](#standalone-pve1)로 단독 노드로 전환한다.

## 10. 클러스터 재구성 시 고려 사항 {#re-clustering}

- 해체 뒤에는 세 노드가 VMID를 각자 발급한다. 나중에 다시 클러스터로 묶으면 VMID가 겹칠 수 있다.
- `pvecm add`로 가입하는 노드에는 게스트가 없어야 한다([Adding Nodes to the Cluster](https://pve.proxmox.com/pve-docs/chapter-pvecm.html#pvecm_join_node_to_cluster)). 가입 전에 게스트를 백업하고 지운 뒤, 가입 후 복원한다. VMID가 겹치면 복원할 때 새 VMID를 지정한다.
- 같은 IP나 호스트명으로 다시 가입하다가 SSH 오류가 나면, 다시 가입한 노드에서 `pvecm updatecerts`를 한 번 실행한다.

---

## 참고 자료 {#references}

- [Proxmox VE Administration Guide: Cluster Manager](https://pve.proxmox.com/pve-docs/chapter-pvecm.html)
  - [Remove a Cluster Node](https://pve.proxmox.com/pve-docs/chapter-pvecm.html#_remove_a_cluster_node)
  - [Separate a Node Without Reinstalling](https://pve.proxmox.com/pve-docs/chapter-pvecm.html#pvecm_separate_node_without_reinstall)
- [Proxmox VE Administration Guide: High Availability, Fencing](https://pve.proxmox.com/pve-docs/chapter-ha-manager.html#ha_manager_fencing)
