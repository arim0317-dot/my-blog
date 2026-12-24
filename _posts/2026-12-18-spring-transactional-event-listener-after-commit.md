---
layout: post
title: "결제가 확정된 뒤에 움직인다 - @TransactionalEventListener와 AFTER_COMMIT의 REQUIRES_NEW 함정"
date: 2026-12-18 10:00:00 +0900
series: "Spring Event·Async"
categories: [Spring]
tags: [spring, transactional-event-listener, after-commit, requires-new, transaction]
mermaid: true
module: "Module 4"
---

## 들어가며 (Situation)

[앞 글]({{ site.baseurl }}/2026/12/18/spring-event-domain-coupling-eventlistener/)에서 결제(Payment)가 수강·알림을 직접 부르지 않고 `PaymentCompletedEvent`만 발행하도록 바꿨다. 코드 의존성은 사라졌지만, 알림 시스템이 고장 나면 **결제가 여전히 롤백**됐다. `@EventListener`가 발행한 쪽과 같은 트랜잭션에서 동기로 실행되기 때문이다.

section03(`section03/transaction`)은 **리스너만** 바꿔서 이 문제를 푼다. `PaymentService`는 section02와 똑같다.

## 문제 상황 (Task)

- 알림이 실패해도 **결제와 수강 승인은 남아야** 한다.
- 그런데 수강 승인은 "결제가 진짜 확정됐을 때"만 해야 한다. 결제가 롤백됐는데 수강만 승인되면 공짜 수강이 된다.

즉 리스너를 **"결제 트랜잭션이 커밋된 다음"**에 실행해야 한다.

## 해결 과정 (Action)

### 1. @TransactionalEventListener - 트랜잭션 결과에 맞춰 실행

```java
// 강의 코드 - section03/transaction/NotificationEventListener
@TransactionalEventListener   // 기본값 phase = AFTER_COMMIT
public void notifyStudent(PaymentCompletedEvent event) {
    notificationSender.send(event.amount() + " 원 결제 완료!");
}
```

`publishEvent()`를 호출하는 순간 리스너가 바로 실행되지 않는다. 이벤트를 **현재 트랜잭션에 등록해 뒀다가**, 정해진 시점(phase)에 실행한다.

| phase | 실행 시점 | 트랜잭션 |
|---|---|---|
| `BEFORE_COMMIT` | 커밋 직전 | 같은 트랜잭션 안 |
| **`AFTER_COMMIT`** (기본값) | 커밋 **성공 후** | 커밋 끝난 뒤 |
| `AFTER_ROLLBACK` | 롤백된 뒤 | - |
| `AFTER_COMPLETION` | 커밋이든 롤백이든 끝난 뒤 | - |

트랜잭션이 없는 곳에서 발행한 이벤트는 **기본적으로 무시**된다(`fallbackExecution = true`로 바꿀 수 있다). 처음엔 이걸 몰라서 "리스너가 왜 안 불리지?" 하기 쉽다.

### 2. 실행 순서가 바뀐다

`PaymentService`에는 `"[결제] 결제하기 메서드 끝 (아직 커밋 전)"` 로그가 있다.

```mermaid
sequenceDiagram
    participant P as PaymentService.pay
    participant TX as 트랜잭션 매니저
    participant E as 수강 리스너
    participant N as 알림 리스너
    Note over P: T1 시작
    P->>P: INSERT 결제
    P->>TX: publishEvent() → 등록만
    P->>P: "결제하기 메서드 끝 (아직 커밋 전)"
    P->>TX: 메서드 종료
    TX->>TX: COMMIT T1 ✅
    TX->>E: approve() (REQUIRES_NEW → T2)
    TX->>N: notifyStudent()
    N--xTX: 💥 예외 → 로그만 남음
    TX-->>P: 정상 반환 → 200
```

| | section02 `@EventListener` | section03 `@TransactionalEventListener` |
|---|---|---|
| 리스너 실행 시점 | `publishEvent()` 호출 즉시 | **커밋 후** |
| 콘솔 순서 | 리스너 로그 → "메서드 끝" | **"메서드 끝" → 리스너 로그** |
| 리스너 예외 | 결제까지 롤백, 500 | **호출한 쪽에 전달되지 않고 로그만**, 200 |

`.http` 시나리오 결과도 달라진다.

| 순서 | 요청 | section02 | section03 |
|---|---|---|---|
| 3 | 알림 장애 중 결제 (2번 수강) | 500 | **200** (콘솔에 예외 로그) |
| 4 | 결제 목록 | 2번 없음 | **2번 있음** |
| 5 | 수강 목록 | 2번 APPLIED | **2번 APPROVED** |

### 3. 함정: AFTER_COMMIT에서 DB를 바꾸면 조용히 사라진다

수강 승인 리스너에는 `@Transactional(propagation = REQUIRES_NEW)`가 붙어 있다.

```java
// 강의 코드 - section03/transaction/EnrollmentEventListener
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void approve(PaymentCompletedEvent event) {
    enrollmentService.approve(event.enrollmentId());
}
```

왜 필요할까? 강의의 [실습]이 이걸 보여 준다.

> `REQUIRES_NEW`를 주석 처리하고, DB를 초기화하고, 재시작한 뒤 결제를 보내 보자.
> → "수강 승인됨" 로그는 찍히지만, 1번 수강은 **APPLIED 그대로**이다.

원인은 AFTER_COMMIT 시점의 상태에 있다.

- 커밋은 **끝났다.**
- 하지만 원래 트랜잭션의 자원(DB 커넥션, 영속성 컨텍스트)은 **아직 정리되지 않고 스레드에 묶여 있다.**
- 이때 `EnrollmentService.approve()`(기본 `REQUIRED`)를 부르면 "진행 중인 트랜잭션이 있네" 하고 **그 자원에 참여**한다.
- 그 트랜잭션은 이미 커밋됐으니 **다시 커밋되지 않는다.** 변경 감지(dirty checking)로 만든 UPDATE는 DB에 가지 않고, **예외도 없이** 사라진다.

Spring 공식 문서(`TransactionSynchronization#afterCommit`)도 같은 내용을 경고한다. 커밋 후 콜백에서 실행되는 데이터 접근 코드는 원래 트랜잭션에 "참여"하지만 커밋되지 않으므로, 새 트랜잭션이 필요하면 `PROPAGATION_REQUIRES_NEW`를 쓰라고 한다.

```mermaid
flowchart TD
    A[AFTER_COMMIT 리스너 실행] --> B{리스너의 전파 속성}
    B -->|REQUIRED 또는 없음| C[커밋 끝난 T1 자원에 참여]
    C --> D[UPDATE가 flush·commit 안 됨<br/>로그는 찍히는데 DB는 그대로 😱]
    B -->|REQUIRES_NEW| E[새 트랜잭션 T2 시작]
    E --> F[UPDATE → COMMIT ✅]
```

[트랜잭션 전파 글]({{ site.baseurl }}/2026/11/03/spring-transactional-propagation/)에서 `REQUIRES_NEW`를 "가입이 롤백돼도 이력은 남기는" 용도로 배웠는데, 여기서는 **"이미 끝난 트랜잭션에 끼어들지 않기"** 용도로 쓰인다.

참고로 Spring 6.1부터는 `@TransactionalEventListener` 메서드에 `@Transactional`을 붙일 때 `REQUIRES_NEW`나 `NOT_SUPPORTED`만 허용한다. `REQUIRED`를 붙이면 애플리케이션이 뜰 때 오류가 나서, 적어도 리스너 자체에서 실수하는 일은 막아 준다. (리스너 안에서 부르는 **다른 빈**의 `REQUIRED`까지 막아 주지는 않는다. 그래서 리스너에 `REQUIRES_NEW`를 붙여 그 아래를 통째로 새 트랜잭션으로 감싼다.)

### 4. 알림 리스너에는 왜 REQUIRES_NEW가 없나

알림은 DB를 바꾸지 않는다(가짜 알림은 로그만 찍는다). 트랜잭션이 필요 없으니 붙이지 않았다. **DB를 바꾸는 AFTER_COMMIT 리스너에만** 새 트랜잭션이 필요하다.

### 남은 숙제

- 수강 승인과 알림은 여전히 요청 스레드(`nio-8080-exec-N`)에서 실행된다. 알림이 2초 걸리면 **응답도 2초 늦어진다.** → `@Async`로 해결 ([다음 글]({{ site.baseurl }}/2026/12/18/spring-async-thread-pool-completablefuture/))
- 커밋 직후 서버가 꺼지면 리스너가 실행되지 못하고 이벤트가 사라진다. 메모리에만 있는 이벤트의 한계다.

## 결과 (Result)

| 항목 | section01 직접 호출 | section02 @EventListener | section03 @TransactionalEventListener |
|---|---|---|---|
| 결제의 수강·알림 의존 | 있음 | 없음 | 없음 |
| 알림 장애 중 결제 응답 | 500 | 500 | **200** |
| 결제 기록 | 롤백 | 롤백 | **남음** |
| 수강 상태 | APPLIED | APPLIED | **APPROVED** |

(위 결과는 강의 `.http` 시나리오에 적힌 기대 결과다.)

배운 점

- 이벤트로 **코드**를 나누고, `@TransactionalEventListener`로 **트랜잭션**을 나눈다. 둘 다 해야 진짜로 독립적이다.
- AFTER_COMMIT 리스너에서 DB를 바꾸려면 `REQUIRES_NEW`가 필요하다. 안 붙이면 **에러 없이 조용히** 사라져서 가장 찾기 어려운 버그가 된다.

## 더 학습하면 좋은 개념

- **`TransactionSynchronization`** — `@TransactionalEventListener`가 내부적으로 쓰는 콜백. `afterCommit`, `afterCompletion` 시점이 정확히 언제인지 알 수 있다.
- **트랜잭셔널 아웃박스 패턴** — 서버가 커밋 직후 꺼져 이벤트가 사라지는 문제를 해결하는 표준 방법.
- **Spring Modulith의 이벤트 발행 레지스트리** — 실패한 이벤트 리스너를 기록하고 다시 실행해 주는 Spring 공식 도구.
- **최종적 일관성 (Eventual Consistency)** — 결제와 수강이 "동시에"가 아니라 "결국" 맞춰지는 상태를 받아들이는 설계.

## 참고 자료

- [Spring Framework - Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
- [Spring Framework API - @TransactionalEventListener](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/event/TransactionalEventListener.html)
- [Spring Framework API - TransactionSynchronization#afterCommit](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/support/TransactionSynchronization.html#afterCommit())
- [Spring Framework - Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)
