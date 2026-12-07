---
title: "4부 명세 1~7"
date: 2026-11-26
lastmod: 2026-11-26
author: "Davi"
description: "EVS를 정의하는 명세 1~7을 하나씩 풀이한다. 네 가지 사건과 선행 관계, ord 함수, 원문 그림 1~5의 기호를 먼저 정리하고, 기본 전달부터 안전 전달까지 각 명세를 조건과 결론으로 나누어 읽은 뒤, 명세 사이의 관계와 서비스 수준, 앞선 예와의 대응을 정리한다."
slug: "evs-specifications"

section: "deep-dive"
category: "deep-dive/group-communication/extended-virtual-synchrony"
tags: [distributed-systems, group-communication, extended-virtual-synchrony]

# ── deep-dive 전용 필드 ──
doc_type: "technical-deep-dive"
milestone: ~
series: "Extended Virtual Synchrony"
series_order: 4

status: "wip"
difficulty: "advanced"
order: 4
toc: true
search: true
draft: false

ai_assistance:
  authorship: "ai-drafted"
  role: [drafting, research, diagramming]
  model: ["claude-opus-5.5"]
  review: "reviewed"
---

# 4부 명세 1~7 {#part-4-specifications}

명세(**specification**)는 구현이 반드시 지켜야 할 동작을 빈틈없이 정한 규칙 집합이다. 논문 2.1절은 EVS를 명세 1~7로 정의한다. [3부 확장 가상 동기성 모델]에서 말로 설명한 약속을 사건과 순서 관계로 정확히 다시 쓴 규칙이다. 순서는 하나로 정해지고, 구성 변경은 모든 멤버에게 같은 지점에 끼어들며, <u>\*보낸 메시지는 스스로도 전달한다는 약속이 그 예다.</u>

> \* 네트워크를 통해 $p$가 다른 프로세스로 보낸 메시지는 $p$의 애플리케이션에게도 전달된다는 뜻이다.

아래에서는 명세를 읽는 데 필요한 표기를 먼저 정리하고, 명세를 하나씩 풀이한 뒤, 명세 사이의 관계를 정리한다.

## 명세의 구성 요소 {#spec-building-blocks}

### 네 가지 사건 {#spec-events}

명세는 네 종류의 사건으로 쓰인다. $p$, $q$, $r$은 프로세스, $m$은 메시지, $c$는 구성이다(원문 2절).

<!-- REVIEW-REQUIRED · 원문 슬롯: 원문 2절의 네 가지 사건 정의. 표에 원문 열을 더해 붙인다 -->

| 표기 | 뜻 |
| --- | --- |
| $deliver\_conf_p(c)$ | $p$가 구성 $c$를 시작하는 구성 변경 메시지를 전달함. $p$는 $c$의 멤버다<br/>(process $p$ delivers a configuration change message initiating configuration $c$, where $p$ is a member of $c$) |
| $send_p(m, c)$ | $p$가 구성 $c$의 멤버인 동안 메시지 $m$을 보냄<br/>(process $p$ sends (originates) message $m$ while $p$ is a member of configuration $c$) |
| $deliver_p(m, c)$ | $p$가 구성 $c$의 멤버인 동안 메시지 $m$을 애플리케이션에 전달함<br/>(process $p$ delivers message $m$ while $p$ is a member of configuration $c$) |
| $fail_p(c)$ | $p$가 구성 $c$의 멤버인 동안 장애를 겪음<br/>(process $p$ fails while $p$ is a member of configuration $c$) |

$fail_p(c)$는 $p$에게 실제로 일어난 장애다. 다른 프로세스 $q$가 $p$를 빼고 새 구성 $c'$을 설치하는 사건 $deliver\_conf_q(c')$과는 다른 사건이다. 장애 뒤 $p$는 영원히 멈춰 있을 수도 있고, $deliver\_conf_p(c'')$로 복구될 수도 있다. 이때 $c''$의 멤버는 $p$ 하나뿐이다.

명세에서 "$send_p(m, c)$가 있다"는 말은 프로세스 $p$, 메시지 $m$, 구성 $c$가 있고 $p$가 $c$에서 $m$을 보낸다는 뜻이다. 다른 사건도 같은 방식으로 읽는다. 원문은 이 설명에서 $deliver\_conf_p(m, c)$라고 적었지만, $deliver\_conf$ 사건은 구성 하나만 인자로 받으므로 $deliver\_conf_p(c)$로 읽는다([부록 B](./appendix-b-errata.md)).

구성 표기 $reg_p(c)$, $trans_p(c)$, $com_p(c)$는 [3부](./03-evs-model.md#configuration-notation)에서 정리했다. $deliver_p(m, com_p(c))$는 $deliver_p(m, reg_p(c))$와 $deliver_p(m, trans_p(c))$ 가운데 하나를 뜻한다.

### 선행 관계와 ord 함수 {#precedes-and-ord}

선행 관계(**precedes relation**, $\rightarrow$)는 시스템의 모든 사건에 전역 부분 순서를 정한다. [1부](./01-background.md#causality-and-logical-time)의 인과 관계처럼 사건의 앞뒤를 정하지만, 무엇이 무엇보다 앞서는지는 명세가 직접 정한다. $ord$ 함수는 사건을 자연수에 대응시켜 **가상의 전순서, 곧 논리 시간**을 정한다. 서로 다른 프로세스의 사건 가운데에는 같은 논리 시간에 일어나야 하는 사건이 있으므로 $ord$는 일대일 함수가 아니다. 같은 구성 변경의 전달과 같은 메시지의 전달이 그런 사건이다(원문 2절).

원문은 $\rightarrow$를 반사적(**reflexive**)으로 정의한다. 모든 사건 $e$에 대해 $e \rightarrow e$가 성립한다는 뜻이다. 비반사적으로 정의할 수도 있었지만 부분 순서의 표준 수학적 정의에 맞추려고 이렇게 정했다(원문 2.1절 각주). *그래서 명세 곳곳에 "단, $e \neq e'$" 같은 단서가 붙는다. 사건과 그 사건 자신 사이의 자명한 관계를 빼기 위한 단서다.*

### 조건과 결론 {#spec-conditions-and-conclusions}

명세는 모두 "이런 사건과 관계가 있으면, 저런 사건이나 관계도 있다(또는 없다)"는 형태다. 원문 그림 1~5는 이 구조를 기호로 나타낸다. 원문 2.1절이 밝힌 기호의 뜻은 다음과 같다.

| 기호 | 뜻 |
| --- | --- |
| 세로선 | 프로세스 |
| 빈 원 | 있다고 가정한 사건 |
| 별표 | 있다고 단언하는 사건 |
| 화살표 없는 가는 선 | 다른 명세 때문에 성립하는 선행 관계 |
| 화살표 있는 중간 굵기 선 | 성립한다고 가정한 선행 관계 |
| 화살표 있는 굵은 선 | 성립한다고 단언하는 선행 관계 |
| 사건이나 관계를 가로지르는 X | 그 사건이나 관계가 일어나지 않음 |

가정한 요소는 명세의 조건이고, 단언하는 요소는 명세의 결론이다. 아래 풀이도 각 명세를 조건과 결론으로 나누어 적는다. 명세 6과 7은 그림으로 나타내기 어려워 원문에도 그림이 없다. 이 문서는 원문 그림을 옮기지 않고, 명세 전체의 구조를 새 다이어그램 하나로 정리한다.

## 명세 지도 {#spec-map}

<figure>
  <img src="./_embeds/img/04-specifications/spec_map.svg" alt="명세 1~7을 세 묶음으로 나눈 지도. 명세 1 기본 전달과 명세 2 구성 변경 전달은 사건의 순서와 구성의 경계를, 명세 3 자기 전달과 명세 4 장애 원자성은 반드시 전달할 메시지를, 명세 5 인과 전달, 명세 6 전순서 전달, 명세 7 안전 전달은 점점 높아지는 서비스 수준을 정한다" />
  <figcaption>명세 1~7의 역할 지도. 세 묶음은 이해를 돕기 위한 분류이며 원문에는 없다.</figcaption>
</figure>

명세 1~7은 묶음마다 맡는 역할이 다르다. 명세 1과 2는 사건이 어떤 순서로 늘어서고 구성이 사건을 어떻게 나누는지 정한다. 명세 3과 4는 어떤 메시지를 반드시 전달해야 하는지 정한다. 명세 5~7은 애플리케이션이 고르는 전달 서비스의 수준을 정한다. 원문은 명세를 이렇게 나누지 않으며, 이 분류는 논리적 추론이다.

## 명세별 풀이 {#spec-by-spec}

### 명세 1 기본 전달 {#spec-1}

원문 제목은 기본 전달(**Basic Delivery**)이며, 네 항목으로 이루어진다.

#### 명세 1.1 {#spec-1-1st}

For any event $e$, $e \rightarrow e$. If there exist events $e$ and $e'$ such that $e \rightarrow e'$, where $e \neq e'$, then it is not the case that $e' \rightarrow e$. If there exist events $e$, $e'$ and $e''$ such that $e \rightarrow e'$ and $e' \rightarrow e''$, then $e \rightarrow e''$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_1_1_partial_order.svg" alt="세 칸의 다이어그램. 반사성 칸은 사건 e에서 나와 e로 돌아오는 굵은 화살표를, 반대칭성 칸은 e에서 e′으로 가는 화살표와 e′에서 e로 가는 화살표에 그은 가위표를, 추이성 칸은 e에서 e′, e′에서 e″으로 가는 화살표와 e에서 e″으로 가는 굵은 화살표를 보여 준다." />
  <figcaption>선행 관계의 세 성질. 굵은 화살표는 명세가 성립해야 한다고 요구하는 관계다.</figcaption>
</figure>

- 조건: 없음.
- 결론: 모든 사건 $e$에 대해 $e \rightarrow e$다. 서로 다른 두 사건에서 $e \rightarrow e'$이면 $e' \rightarrow e$는 성립하지 않는다. $e \rightarrow e'$이고 $e' \rightarrow e''$이면 $e \rightarrow e''$이다.
- 풀이: 선행 관계가 반사적, 반대칭적, 추이적이라는 요구다. 곧 $\rightarrow$는 부분 순서다. $e$가 $e'$보다 앞서고 $e'$가 다시 $e$보다 앞서는 순환은 생기지 않는다.

<br/>

#### 명세 1.2 {#spec-1-2nd}

If there exists an event $e$ that is $send_{p}(m,c)$, $deliver_{p}(m,c)$, $fail_{p}(c)$ or $deliver\_conf_{p}(c)$ and an event $e'$ that is $send_{p}(m',c')$, $deliver_{p}(m',c')$, $fail_{p}(c')$ or $deliver\_conf_{p}(c')$, then $e \rightarrow e'$ or $e' \rightarrow e$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_1_2_single_thread.svg" alt="프로세스 p의 생명선 두 줄. 위 줄은 구성 c의 send_p(m, c)에서 구성 c′의 deliver_p(m′, c′)으로, 아래 줄은 반대 순서로 굵은 화살표가 이어진다. 오른쪽 칸은 p의 생명선이 두 갈래로 나뉘어 두 사건 사이에 순서가 없는 경우를 보여 주고, 이 경우는 일어나지 않는다고 표시한다." />
  <figcaption>한 프로세스 안의 사건 순서. 두 사건 가운데 하나는 반드시 다른 하나보다 앞선다.</figcaption>
</figure>

- 조건: $e$와 $e'$은 모두 프로세스 $p$의 사건이다. $e$는 $send_p(m, c)$, $deliver_p(m, c)$, $fail_p(c)$, $deliver\_conf_p(c)$ 가운데 하나이고, $e'$은 $send_p(m', c')$, $deliver_p(m', c')$, $fail_p(c')$, $deliver\_conf_p(c')$ 가운데 하나다. 두 사건의 구성 $c$와 $c'$은 달라도 된다.
- 결론: $e \rightarrow e'$ 또는 $e' \rightarrow e$다.
- 풀이: 한 프로세스의 사건은 모두 한 줄로 늘어선다. 프로세스 안에는 실행 흐름이 하나뿐이라는 뜻이다. 원문은 이 명세를 한 구성 안으로 한정하면 한 프로세스 안의 인과성을 나타낸다고 덧붙인다.

<br/>

#### 명세 1.3 {#spec-1-3rd}

If there exists $deliver_{p}(m,c)$, then there exists $send_{q}(m,reg_{q}(c))$ such that $send_{q}(m,reg_{q}(c)) \rightarrow deliver_{p}(m,c)$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_1_3_send_precedes_delivery.svg" alt="두 칸의 다이어그램. 왼쪽은 정규 구성 c 안에서 q의 send_q(m, reg_q(c))가 p의 deliver_p(m, c)로 굵은 화살표로 이어진다. 오른쪽은 c가 전이 구성일 때로, 직전 정규 구성 reg_q(c)에서 보낸 메시지를 전이 구성 c에서 전달한다." />
  <figcaption>보낸 구성과 전달한 구성의 관계. 전이 구성에서 전달하는 메시지는 그 직전 정규 구성에서 보낸 메시지다.</figcaption>
</figure>

- 조건: $deliver_p(m, c)$가 있다.
- 결론: $send_q(m, reg_q(c)) \rightarrow deliver_p(m, c)$인 $send_q(m, reg_q(c))$가 있다.
- 풀이: 메시지는 보낸 뒤에만 전달된다. 또 전달한 구성과 보낸 구성은 같은 정규 구성에 묶인다. $c$가 정규 구성이면 $c$에서 보낸 메시지를, $c$가 전이 구성이면 직전 정규 구성에서 보낸 메시지를 전달한다.

<br/>

#### 명세 1.4 {#spec-1-4th}

If there exists $send_{p}(m,c)$, then $c = reg_{p}(c)$ and there does not exist $send_{p}(m,c')$, where $c \neq c'$, or $send_{q}(m,c'')$, where $p \neq q$. Moreover, if there exists $deliver_{p}(m,c)$, then there does not exist $deliver_{p}(m,c')$, where $c \neq c'$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_1_4_send_and_deliver_once.svg" alt="세 줄의 다이어그램. 첫 줄은 정규 구성 c의 send_p(m, c)와, 전이 구성에서 보내는 사건에 그은 가위표를 보여 준다. 둘째 줄은 p가 같은 m을 c′에서 다시 보내는 사건과 q가 m을 보내는 사건에 가위표를 그었다. 셋째 줄은 p가 m을 c에서 전달한 뒤 c′에서 다시 전달하는 사건에 가위표를 그었다." />
  <figcaption>송신과 전달의 유일성. 같은 메시지를 보내는 프로세스와 구성은 하나이고, 한 프로세스는 그 메시지를 한 구성에서만 전달한다.</figcaption>
</figure>

- 조건: $send_p(m, c)$가 있다. 또는 $deliver_p(m, c)$가 있다.
- 결론: 앞의 경우 $c = reg_p(c)$이므로 $c$는 정규 구성이다. 그리고 $c \neq c'$인 $send_p(m, c')$도, $p \neq q$인 $send_q(m, c'')$도 없다. 뒤의 경우 $c \neq c'$인 $deliver_p(m, c')$이 없다.
- 풀이: 메시지는 정규 구성에서만 보낸다. 한 메시지를 보낸 프로세스와 구성은 하나로 정해진다. 한 프로세스는 같은 메시지를 두 구성에서 전달하지 않는다.

---

### 명세 2 구성 변경 전달 {#spec-2}

원문 제목은 구성 변경 전달(**Delivery of Configuration Changes**)이다.

#### 명세 2.1 {#spec-2-1st}

If there exists $deliver\_conf_{p}(c)$, there does not exist $fail_{p}(c)$, there does not exist $deliver\_conf_{p}(c')$ such that $deliver\_conf_{p}(c) \rightarrow deliver\_conf_{p}(c')$, where $c \neq c'$, and if $q$ is a member of $c$, then there exists $deliver\_conf_{q}(c)$, there does not exist $fail_{q}(c)$ and there does not exist $deliver\_conf_{q}(c'')$ such that $deliver\_conf_{q}(c) \rightarrow deliver\_conf_{q}(c'')$, where $c \neq c''$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_2_1_members_stay_together.svg" alt="두 칸의 다이어그램. 왼쪽은 p가 구성 c를 설치하고 장애나 다음 구성 변경 없이 머물 때 q도 c를 설치하고 머문다는 결론을 보여 준다. 오른쪽은 q가 c에서 장애를 겪는 경우로, p가 새 구성 c′을 설치해야 한다는 굵은 화살표를 보여 준다." />
  <figcaption>구성에 머무는 멤버. 오른쪽처럼 멤버 하나가 장애를 겪으면 나머지는 그 구성에 계속 머물 수 없다.</figcaption>
</figure>

- 조건: $deliver\_conf_p(c)$가 있다. $fail_p(c)$는 없고, $deliver\_conf_p(c) \rightarrow deliver\_conf_p(c')$이면서 $c \neq c'$인 사건도 없다. $q$는 $c$의 멤버다.
- 결론: $deliver\_conf_q(c)$가 있다. $fail_q(c)$는 없고, $deliver\_conf_q(c) \rightarrow deliver\_conf_q(c'')$이면서 $c \neq c''$인 사건도 없다.
- 풀이: $p$가 $c$에 끝까지 머문다면 $c$의 다른 멤버도 모두 $c$를 설치하고 $c$에 끝까지 머문다. 거꾸로 읽으면 이 명세의 쓸모가 보인다. $c$의 멤버 가운데 $c$를 설치하지 않거나 $c$에 남지 않는 프로세스가 있으면, 나머지 프로세스는 새 구성을 설치해야 한다. 특히 어떤 멤버가 장애를 겪으면 나머지는 장애를 감지하고 새 구성을 설치한다(원문 2.1절).

<br/>

#### 명세 2.2 {#spec-2-2nd}

If there exists an event $e$ that is either $send_{p}(m,c)$ or $deliver_{p}(m,c)$ or $fail_{p}(c)$, then there exists $deliver\_conf_{p}(c)$ such that $deliver\_conf_{p}(c) \rightarrow e$ and there does not exist an event $e'$ such that $e'$ is $fail_{p}(c)$ or $deliver\_conf_{p}(c')$ and $deliver\_conf_{p}(c) \rightarrow e' \rightarrow e$, where $e \neq e'$ and $c \neq c'$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_2_2_events_between_boundaries.svg" alt="위 칸은 p의 생명선에서 deliver_conf_p(c)가 c의 사건 e보다 앞서고, 그 사이에 fail_p(c)와 다른 구성 변경이 없다는 결론을 보여 준다. 아래 칸은 c의 사건 send_p(m, c)가 다음 구성 c′ 안에 놓이는 경우에 가위표를 그었다." />
  <figcaption>구성 변경이 만드는 경계. 구성 c의 사건은 c를 시작하는 구성 변경과 c를 끝내는 경계 사이에만 놓인다.</figcaption>
</figure>

- 조건: $p$의 사건 $e$가 $send_p(m, c)$, $deliver_p(m, c)$, $fail_p(c)$ 가운데 하나다.
- 결론: $deliver\_conf_p(c) \rightarrow e$인 $deliver\_conf_p(c)$가 있다. 그리고 $deliver\_conf_p(c) \rightarrow e' \rightarrow e$인 사건 $e'$ 가운데 $fail_p(c)$나 $deliver\_conf_p(c')$은 없다. 여기서 $e \neq e'$이고 $c \neq c'$이다.
- 풀이: 프로세스는 어느 순간에나 구성 하나에만 속한다. 구성 $c$의 사건은 $c$를 시작하는 구성 변경과, $c$를 끝내는 장애나 다음 구성 변경 사이에 놓인다. 구성 변경이 사건의 경계가 된다.

<br/>

#### 명세 2.3 {#spec-2-3rd}

If there exist $deliver\_conf_{p}(c)$, $deliver\_conf_{q}(c)$ and $e$ such that $deliver\_conf_{p}(c) \rightarrow e$, where $e \neq deliver\_conf_{p}(c)$, then $deliver\_conf_{q}(c) \rightarrow e$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_2_3_after_configuration_change.svg" alt="프로세스 p, r, q의 생명선. p의 deliver_conf_p(c)에서 r의 사건 e로 가는 화살표가 있고, q의 deliver_conf_q(c)에서 e로 가는 굵은 화살표가 결론으로 그려져 있다." />
  <figcaption>구성 변경 뒤의 사건. p의 구성 변경보다 뒤인 사건은 q의 구성 변경보다도 뒤다.</figcaption>
</figure>

- 조건: $deliver\_conf_p(c)$와 $deliver\_conf_q(c)$가 있고, $deliver\_conf_p(c) \rightarrow e$이며 $e \neq deliver\_conf_p(c)$다.
- 결론: $deliver\_conf_q(c) \rightarrow e$다.

<br/>

#### 명세 2.4 {#spec-2-4th}

If there exist $deliver\_conf_{p}(c)$, $deliver\_conf_{q}(c)$ and $e$ such that $e \rightarrow deliver\_conf_{p}(c)$, where $e \neq deliver\_conf_{p}(c)$, then $e \rightarrow deliver\_conf_{q}(c)$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_2_4_before_configuration_change.svg" alt="프로세스 p, r, q의 생명선. r의 사건 e에서 p의 deliver_conf_p(c)로 가는 화살표가 있고, e에서 q의 deliver_conf_q(c)로 가는 굵은 화살표가 결론으로 그려져 있다." />
  <figcaption>구성 변경 앞의 사건. p의 구성 변경보다 앞인 사건은 q의 구성 변경보다도 앞이다.</figcaption>
</figure>

- 조건: $deliver\_conf_p(c)$와 $deliver\_conf_q(c)$가 있고, $e \rightarrow deliver\_conf_p(c)$이며 $e \neq deliver\_conf_p(c)$다.
- 결론: $e \rightarrow deliver\_conf_q(c)$다.

명세 2.3과 2.4를 함께 읽으면, 한 멤버에게 구성 변경보다 뒤인 사건은 다른 멤버에게도 뒤이고 앞인 사건은 다른 멤버에게도 앞이다. 구성 변경은 모든 멤버의 사건을 같은 위치에서 나누는 경계선이 된다.

---

### 명세 3 자기 전달 {#spec-3}

원문 제목은 자기 전달(**Self-Delivery**)이다.

If there exist $send_{p}(m,c)$ and $deliver\_conf_{p}(c')$ such that $send_{p}(m,c) \rightarrow deliver\_conf_{p}(c')$, where $c' \neq trans_{p}(c)$, and there does not exist $fail_{p}(com_{p}(c))$, then there exists $deliver_{p}(m,com_{p}(c))$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_3_self_delivery.svg" alt="p의 생명선이 정규 구성 c, 전이 구성 trans_p(c), 다음 정규 구성 c′을 지난다. c에서 보낸 m에 대해 장애가 없다면 deliver_p(m, com_p(c))가 있어야 하며, 다이어그램은 그 전달을 전이 구성 안에 별로 표시한다." />
  <figcaption>자기 전달. 장애가 없는 한 보낸 메시지는 c나 그 다음 전이 구성에서 전달된다.</figcaption>
</figure>

- 조건: $send_p(m, c)$와 $deliver\_conf_p(c')$이 있고 $send_p(m, c) \rightarrow deliver\_conf_p(c')$이다. $c' \neq trans_p(c)$이고, $fail_p(com_p(c))$는 없다.
- 결론: $deliver_p(m, com_p(c))$가 있다.
- 풀이: 프로세스는 장애를 겪지 않는 한 자기가 보낸 메시지를 전달한다. 전달 시점은 늦어도 $c$ 다음의 전이 구성까지다. 조건에서 $c'$을 $trans_p(c)$와 다르다고 둔 이유는, 전이 구성으로 넘어간 시점에는 아직 전달할 기회가 남아 있기 때문이다. 필요하면 $p$ 혼자만 멤버인 전이 구성에서라도 전달한다(원문 2.1절).

---

### 명세 4 장애 원자성 {#spec-4}

원문 제목은 장애 원자성(**Failure Atomicity**)이다.

If there exist $deliver\_conf_{p}(c)$, $deliver\_conf_{p}(c''')$, $deliver\_conf_{q}(c)$, $deliver\_conf_{q}(c''')$ and $deliver_{p}(m,c)$ such that $deliver\_conf_{p}(c) \rightarrow deliver\_conf_{p}(c''')$, where $c \neq c'''$, and there does not exist $deliver\_conf_{p}(c')$ such that $deliver\_conf_{p}(c) \rightarrow deliver\_conf_{p}(c') \rightarrow deliver\_conf_{p}(c''')$, where $c \neq c'$ and $c' \neq c'''$, and there does not exist $deliver\_conf_{q}(c'')$ such that $deliver\_conf_{q}(c) \rightarrow deliver\_conf_{q}(c'') \rightarrow deliver\_conf_{q}(c''')$, where $c \neq c''$ and $c'' \neq c'''$, then there exists $deliver_{q}(m,c)$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_4_failure_atomicity.svg" alt="p, q, r이 구성 c에 있다. p와 q는 다른 구성 변경 없이 함께 c‴으로 넘어가고, p가 c에서 m을 전달했으므로 q도 c에서 m을 전달해야 한다. r은 c‴이 아닌 구성으로 넘어가므로 같은 요구를 받지 않는다." />
  <figcaption>장애 원자성. 같은 구성에서 같은 다음 구성으로 함께 넘어간 프로세스는 그 구성에서 같은 메시지를 전달한다.</figcaption>
</figure>

- 조건: $deliver\_conf_p(c) \rightarrow deliver\_conf_p(c''')$이고 $c \neq c'''$이다. 그 사이에 $c \neq c'$이고 $c' \neq c'''$인 $deliver\_conf_p(c')$은 없다. $q$도 $deliver\_conf_q(c)$와 $deliver\_conf_q(c''')$을 전달했고, 그 사이에 $c \neq c''$이고 $c'' \neq c'''$인 $deliver\_conf_q(c'')$은 없다. 그리고 $deliver_p(m, c)$가 있다.
- 결론: $deliver_q(m, c)$가 있다. 곧 $q$도 $c$에서 $m$을 전달했다.
- 풀이: 같은 구성에서 같은 다음 구성으로 함께 넘어간 두 프로세스는 그 구성에서 같은 메시지 집합을 전달한다. $c'''$이 전이 구성이어도 마찬가지다. 3부 예의 $q$와 $r$은 $\{p, q, r\}$에서 함께 전이 구성 $\{q, r\}$로 넘어갔으므로 $\{p, q, r\}$에서 같은 메시지 집합을 전달한다. 반면 $p$는 전이 구성 $\{p\}$로 넘어갔으므로, 명세 4는 $p$와 $q$에게 $\{p, q, r\}$에서 같은 메시지를 전달하라고 요구하지 않는다. EVS는 이 차이를 숨기지 않고 서로 다른 전이 구성으로 드러낸다.

---

### 명세 5 인과 전달 {#spec-5}

원문 제목은 인과 전달(**Causal Delivery**)이다. 원문은 명세 5에 앞서 이 모델의 선택을 밝힌다. 인과성은 한 구성 안에 국한되고 멤버십 변경에서 끝난다. 분할 뒤 재병합되거나 안정 저장소와 식별자를 유지한 채 재시작하는 환경에서는 인과성을 더 단순하게 정식화하는 방식이 맞지 않기 때문이다.

If there exist $send_{p}(m,c)$, $send_{q}(m',c)$ and $deliver_{r}(m', com_{r}(c))$ such that $send_{p}(m,c) \rightarrow send_{q}(m',c)$, then there exists $deliver_{r}(m,com_{r}(c))$ such that $deliver_{r}(m,com_{r}(c)) \rightarrow deliver_{r}(m', com_{r}(c))$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_5_causal_delivery.svg" alt="구성 c에서 p가 m을 보낸 사건이 q가 m′을 보낸 사건보다 앞선다. r은 m′을 전달하므로 그보다 먼저 m을 전달해야 하고, 그 순서를 굵은 화살표로 표시한다. 보낸 사건과 전달한 사건을 잇는 옅은 선은 명세 1.3으로 성립하는 관계다." />
  <figcaption>인과 전달. 같은 구성에서 앞서 보낸 메시지는 뒤에 보낸 메시지보다 먼저 전달된다.</figcaption>
</figure>

- 조건: $send_p(m, c)$, $send_q(m', c)$, $deliver_r(m', com_r(c))$가 있고, $send_p(m, c) \rightarrow send_q(m', c)$다.
- 결론: $deliver_r(m, com_r(c)) \rightarrow deliver_r(m', com_r(c))$인 $deliver_r(m, com_r(c))$가 있다.
- 풀이: 같은 구성에서 $m$을 보낸 사건이 $m'$을 보낸 사건보다 앞서면, $m'$을 전달하는 프로세스는 $m$을 먼저 전달한다. 두 송신 사이의 앞섬은 명세 1.1~1.3이 만드는 선행 관계를 이어 붙여 얻는다. 예를 들어 $q$가 $m$을 전달한 뒤 $m'$을 보냈다면 $send_p(m, c) \rightarrow deliver_q(m, c) \rightarrow send_q(m', c)$이므로 조건이 성립한다.

원문은 명세 5의 조건에서 $send_p(m, c)$를 $deliver_q(m, c)$로 바꾼 명세도 따로 둘 필요가 없다고 짚는다. 바꾼 명세는 명세 5와 명세 1.3에서 따라 나온다. 명세 1.3에 따라 $m$의 송신이 $m$의 전달보다 앞서므로, 추이성에 따라 $m$의 송신이 $m'$의 송신보다 앞서기 때문이다.

---

### 명세 6 전순서 전달 {#spec-6}

원문 제목은 전순서 전달(**Totally Ordered Delivery**)이다. 세 항목 모두 $ord$ 함수를 제약한다.

#### 명세 6.1 {#spec-6-1st}

If there exist events $e$ and $e'$ such that $e \rightarrow e'$, where $e \neq e'$, then $ord(e) < ord(e')$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_6_1_ord_respects_precedence.svg" alt="p의 사건 e가 q의 사건 e′보다 앞선다. 아래 ord 축에서 e는 3, e′은 5에 놓여 ord(e) < ord(e′)이 성립한다. e와 선행 관계가 없는 q의 사건 f는 2에 놓여 있다." />
  <figcaption>ord와 선행 관계. 앞선 사건은 더 작은 ord 값을 받는다.</figcaption>
</figure>

- 조건: $e \rightarrow e'$이고 $e \neq e'$이다.
- 결론: $ord(e) < ord(e')$이다.
- 풀이: 논리 시간의 전순서는 선행 관계와 모순되지 않는다. 앞선 사건은 더 작은 번호를 받는다.

<br/>

#### 명세 6.2 {#spec-6-2nd}

If there exist events $e$ and $e'$ that are either $deliver\_conf_{p}(c)$ and $deliver\_conf_{q}(c)$ or $deliver_{p}(m,c)$ and $deliver_{q}(m,c')$, then $ord(e) = ord(e')$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_6_2_same_logical_time.svg" alt="p와 q가 서로 다른 시각에 구성 c의 구성 변경을 전달하지만 두 사건은 ord 축의 같은 값 2에 대응한다. p는 m을 정규 구성 c에서, q는 전이 구성 c′에서 전달하지만 두 전달은 같은 값 6에 대응한다." />
  <figcaption>같은 논리 시간. 같은 구성 변경과 같은 메시지의 전달은 프로세스와 구성이 달라도 같은 ord 값을 받는다.</figcaption>
</figure>

- 조건: $e$와 $e'$이 각각 $deliver\_conf_p(c)$와 $deliver\_conf_q(c)$다. 또는 각각 $deliver_p(m, c)$와 $deliver_q(m, c')$이다.
- 결론: $ord(e) = ord(e')$이다.
- 풀이: 같은 구성 변경은 모든 멤버에게 같은 논리 시간에 전달되고, 같은 메시지도 모든 프로세스에게 같은 논리 시간에 전달된다. 메시지의 경우 두 프로세스가 전달한 구성이 달라도 된다. 한 프로세스는 정규 구성에서, 다른 프로세스는 전이 구성에서 같은 메시지를 전달할 수 있기 때문이다.

<br/>

#### 명세 6.3 {#spec-6-3rd}

If there exist $deliver_{p}(m,com_{p}(c))$, $deliver_{p}(m', com_{p}(c))$, $deliver_{q}(m',c')$, $send_{r}(m,reg_{r}(c'))$ such that $ord(deliver_{p}(m,com_{p}(c))) < ord(deliver_{p}(m',com_{p}(c)))$ and $r$ is a member of $c'$, then there exists $deliver_{q}(m,com_{q}(c'))$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_6_3_total_order_with_exception.svg" alt="두 칸의 다이어그램. 두 칸 모두 p가 정규 구성 c에서 m과 m′을 이 순서로 전달한다. 위 칸에서는 m을 보낸 r이 q의 전이 구성 c′ = {q, r}에 있으므로 q가 m도 전달해야 한다. 아래 칸에서는 q의 전이 구성이 {q}뿐이라 r이 없으므로 q가 m을 전달하지 않아도 된다." />
  <figcaption>전순서 전달과 그 예외. 앞선 메시지를 보낸 프로세스가 전달 구성에 없을 때만 그 메시지를 건너뛸 수 있다.</figcaption>
</figure>

- 조건: $p$가 $com_p(c)$에서 $m$과 $m'$을 전달했고, $ord(deliver_p(m, com_p(c))) < ord(deliver_p(m', com_p(c)))$다. $q$는 구성 $c'$에서 $m'$을 전달했다. $m$을 보낸 프로세스 $r$은 $reg_r(c')$에서 $m$을 보냈고, $r$은 $c'$의 멤버다.
- 결론: $deliver_q(m, com_q(c'))$가 있다.
- 풀이: 어떤 프로세스가 $m'$을 전달하면, 전순서에서 $m'$보다 앞선 $m$도 전달해야 한다. 예외는 $m$을 보낸 프로세스가 $q$의 전달 구성 $c'$에 속하지 않는 경우다. 이 예외는 전이 구성에서 의미가 있다. 전이 구성에서는 그 구성에 속하지 않은 프로세스가 보낸 메시지를 전달할 의무가 없다(원문 2.1절).

원문은 명세 6에 나오는 $c$와 $c'$의 관계가 다음 세 경우뿐이라고 짚는다.

1. 두 구성이 같은 정규 구성이거나 같은 전이 구성이다.
2. 두 구성이 같은 정규 구성에서 갈라진 서로 다른 전이 구성이다.
3. 하나는 정규 구성이고 다른 하나는 그 뒤를 잇는 전이 구성이다.

---

### 명세 7 안전 전달 {#spec-7}

원문 제목은 안전 전달(**Safe Delivery**)이며, 안전 메시지에만 적용된다.

#### 명세 7.1 {#spec-7-1st}

If there exists $deliver_{p}(m,c)$ for a safe message $m$, then for all members $q$ of $c$ there exists $deliver_{q}(m,com_{q}(c))$ or $fail_{q}(com_{q}(c))$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_7_1_safe_delivery_everywhere.svg" alt="p가 정규 구성 c에서 안전 메시지 m을 전달한다. q는 c에서, r은 자기 전이 구성 {r}에서 m을 전달하고, s는 장애를 겪는다. 세 경우 모두 결론을 채운다." />
  <figcaption>안전 전달. 한 멤버가 안전 메시지를 전달하면 다른 멤버는 그 메시지를 전달하거나 장애를 겪는다.</figcaption>
</figure>

- 조건: 안전 메시지 $m$에 대해 $deliver_p(m, c)$가 있다.
- 결론: $c$의 모든 멤버 $q$에 대해 $deliver_q(m, com_q(c))$ 또는 $fail_q(com_q(c))$가 있다.
- 풀이: 한 프로세스가 구성 $c$에서 안전 메시지를 전달하면, $c$의 멤버는 모두 그 메시지를 전달하거나 장애를 겪는다. 전달하는 구성은 $c$일 수도 있고 각자의 전이 구성일 수도 있다.

<br/>

#### 명세 7.2 {#spec-7-2nd}

If there exists $deliver_{p}(m,reg_{p}(c))$ for a safe message $m$, then for all members $q$ of $reg_{p}(c)$ there exists $deliver\_conf_{q}(reg_{p}(c))$.

<figure>
  <img src="./_embeds/img/04-specifications/spec_7_2_safe_delivery_needs_installation.svg" alt="두 칸의 다이어그램. 왼쪽은 p가 정규 구성 reg_p(c)에서 안전 메시지 m을 전달했으므로 p, q, r 모두 그 구성의 구성 변경을 전달했어야 한다는 결론을 보여 준다. 오른쪽은 구성 c의 멤버 r이 c를 설치하지 않은 경우로, p가 c에서 m을 안전 메시지로 전달하는 사건에 가위표를 그었다." />
  <figcaption>정규 구성에서의 안전 전달. 정규 구성에서 안전 메시지가 전달되었다면 그 구성의 멤버는 모두 그 구성을 설치한 상태다.</figcaption>
</figure>

- 조건: 안전 메시지 $m$에 대해 $deliver_p(m, reg_p(c))$가 있다. 곧 $p$가 정규 구성에서 $m$을 전달했다.
- 결론: $reg_p(c)$의 모든 멤버 $q$에 대해 $deliver\_conf_q(reg_p(c))$가 있다.
- 풀이: 정규 구성에서 안전 메시지가 전달되었다면 그 구성의 멤버는 모두 그 구성을 설치한 상태다. 멤버가 확인 응답을 보내려면 먼저 그 구성을 설치해야 하므로, 정규 구성에서의 안전 전달은 전원이 그 구성에 들어와 있다는 증거가 된다. 이 이유 설명은 논리적 추론이다.

---

## 명세 사이의 관계와 서비스 수준 {#spec-relations}

원문은 명세 5~7이 점점 높아지는 서비스 수준이라고 정리한다. 어떤 시스템은 인과 순서 없이도 동작한다. 다른 시스템은 인과 순서가 필요하고, 애플리케이션에 따라 전순서나 안전 전달, 또는 둘 다를 더한다(원문 2.1절). 명세 1~4는 어느 수준을 고르든 항상 성립하는 바탕이다.

명세 전체를 한 표로 정리하면 다음과 같다. 마지막 열은 각 명세가 막는 상황의 예이며, 논리적 추론에 따른 정리다.

| 명세 | 원문 제목 | 쉽게 말하면 | 없으면 생기는 문제 |
| --- | --- | --- | --- |
| 1 | 기본 전달<br/>(Basic Delivery) | 선행 관계에 모순이 없고 한 프로세스의 사건은 한 줄로 늘어선다. 메시지는 정규 구성에서 보낸 뒤에만 전달되고, 같은 메시지를 두 번 보내거나 두 구성에서 전달하지 않는다 | 메시지가 중복 처리되거나, 보내기도 전에 처리된 것처럼 기록됨 |
| 2 | 구성 변경 전달</br>(Delivery of Configuration Changes) | 멤버가 사라지면 남은 멤버는 새 구성을 설치한다. 모든 사건은 정확히 한 구성 안에서 일어나고, 구성 변경 앞뒤의 사건은 모든 멤버에게 같은 편에 놓인다 | 장애 난 노드를 계속 멤버로 여기거나, 구성 변경 전후 순서가 노드마다 다름 |
| 3 | 자기 전달<br/>(Self-Delivery) | 보낸 프로세스는 장애가 없는 한 자기 메시지를 전달한다. 필요하면 혼자 남은 전이 구성에서라도 전달한다 | 보낸 쪽이 자기 요청의 처리 여부를 알 수 없음 |
| 4 | 장애 원자성<br/>(Failure Atomicity) | 같은 구성에서 같은 다음 구성으로 함께 넘어간 두 프로세스는 그 구성에서 같은 메시지 집합을 전달한다 | 함께 살아남은 노드끼리 상태가 갈라짐 |
| 5 | 인과 전달<br/>(Causal Delivery) | 같은 구성에서 앞서 보낸 메시지가 인과적으로 앞서면, 뒤 메시지를 전달하는 프로세스는 앞 메시지를 먼저 전달한다 | 답장이 질문보다 먼저 처리됨 |
| 6 | 전순서 전달<br/>(Totally Ordered Delivery) | 모든 사건에 하나의 논리 시간 번호가 붙고, 같은 구성 변경과 같은 메시지는 모두에게 같은 번호에서 전달된다. 전이 구성에서는 그 구성 밖 프로세스의 메시지를 전달할 의무가 없다 | 복제본마다 연산 순서가 달라 결과가 갈라짐 |
| 7 | 안전 전달<br/>(Safe Delivery) | 안전 메시지를 한 프로세스가 전달하면 그 구성의 모든 멤버가 전달하거나 장애를 겪는다. 정규 구성에서 안전 메시지가 전달되었다면 그 구성의 모든 멤버가 그 구성을 설치했다 | 일부만 받은 메시지를 모두가 받은 것처럼 확정함 |

## 앞 예와의 대응 {#specs-and-earlier-examples}

- [1부](./01-background.md#why-view-change-order-matters)의 작업 분배 예에서 담당자 계산이 갈리지 않는 근거는 명세 [2.2](#spec-2-2nd)와 [6.2](#spec-6-2nd)다. 원문 5.1절은 가상 동기성의 L3을 명세 [6.2](#spec-6-2nd)에서, L4를 명세 [1.3](#spec-1-3rd), [1.4](#spec-1-4th), [2.2](#spec-2-2nd)와 필터 규칙 1에서 이끌어 낸다([6부](./06-primary-component-and-filter.md#filter-correctness)).
- [3부](./03-evs-model.md#why-transitional-configurations)의 $z$ 예에서, $z$를 정규 구성 $\{1, 2, 3, 4, 5\}$에서 안전 메시지로 전달하면 명세 [7.1](#spec-7-1st)에 따라 노드 1·2·3도 $z$를 전달하거나 장애를 겪어야 한다. 노드 1·2·3은 $z$를 받지 못했으므로 이 요구를 채울 수 없다. 그래서 $z$는 전이 구성 $\{4, 5\}$에서 전달된다. 노드 4가 $z$를 반드시 전달하는 근거는 명세 [3](#spec-3)이다. *이 적용은 논리적 추론이다.*
- 논문 3.1절 예에서 $q$와 $r$은 자기 메시지를 전이 구성 $\{q, r\}$에서라도 전달한다(명세 [3](#spec-3)). $p$가 보낸 메시지는 전이 구성 $\{q, r\}$에서 전달할 의무가 없다(명세 [6.3](#spec-6-3rd)). $r$이 안전 메시지 $n$을 정규 구성 $\{p, q, r\}$에서 전달하지 못하는 근거는 명세 [7.1](#spec-7-1st)이다. 자세한 흐름은 [5부](./05-algorithm.md#algorithm-on-paper-example)에서 따라간다.

## 4부 요점 {#part-4-takeaways}

- 명세는 네 가지 사건($deliver\_conf$, $send$, $deliver$, $fail$)과 선행 관계 $\rightarrow$, 논리 시간 함수 $ord$로 쓰인다.
- 명세 1과 2는 사건의 순서와 구성의 경계를, 명세 3과 4는 반드시 전달할 메시지를, 명세 5~7은 점점 높아지는 서비스 수준을 정한다.
- 전이 구성에서는 그 구성 밖 프로세스의 메시지를 전달할 의무가 없다(명세 6.3). 이력의 불완전성을 허용하는 지점이 이 예외다.
- 정규 구성에서의 안전 전달은 구성 전원이 그 메시지를 받았고 그 구성을 설치했다는 뜻이다(명세 7).
