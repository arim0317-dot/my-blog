---
layout: post
title: "결제 시스템이 3초씩 걸리고 가끔 응답이 없다 - 202 Accepted, @Retryable, @Scheduled로 결제 마무리하기"
date: 2026-12-18 11:30:00 +0900
series: "Spring Event·Async"
categories: [Spring]
tags: [spring, async, retryable, scheduled, idempotency]
mermaid: true
module: "Module 4"
---

## 들어가며 (Situation)

[앞 글]({{ site.baseurl }}/2026/12/18/spring-async-thread-pool-completablefuture/)에서 `@Async`로 알림을 다른 스레드에 넘겼다. 이번에는 같은 기술을 **결제**에 적용한다(`module02-async`의 section02, section03).

LMS 이벤트 스토밍 보드에는 **Hot Spot**(아직 답이 없는 질문)이 하나 붙어 있었다.

> 결제 시스템 응답이 늦거나 실패하면 수강은 어떻게 되나요?

실습의 가짜 외부 결제 시스템(`PaymentGateway`)은 응답에 **3초**(section03은 1초)가 걸리고, 설정으로 **거절**이나 **응답 시간 초과**를 흉내 낼 수 있다.

## 문제 상황 (Task)

| 상황 | 그냥 동기로 부르면 |
|---|---|
| 결제 시스템이 3초 걸림 | 수강생이 결제 버튼을 누르고 3초 동안 멈춘 화면을 본다 |
| 결제 시스템이 잠깐 응답 없음 (일시 장애) | 바로 실패 처리 → 사실은 결제됐을 수도 있다 |
| 응답 기다리는 중에 서버가 꺼짐 | 결제가 어떤 상태인지 아무도 모른다 |

과제는 세 단계다.

1. 수강생을 **기다리게 하지 않는다.** (section02)
2. 일시 장애는 **잠깐 뒤에 다시 시도**한다. (section03 `@Retryable`)
3. 그래도 안 되면 **나중에 다시 확인**해서 마무리한다. (section03 `@Scheduled`)

## 해결 과정 (Action)

### 1단계. 결제 상태를 쪼갠다

[이벤트 글]({{ site.baseurl }}/2026/12/18/spring-event-domain-coupling-eventlistener/)에서는 `Payment`를 만들자마자 `COMPLETED`였다. 이번에는 외부 시스템의 답을 기다려야 하니 상태가 나뉜다.

```mermaid
stateDiagram-v2
    [*] --> REQUESTED: 결제하기 (INSERT)
    REQUESTED --> COMPLETED: 결제 시스템 승인
    REQUESTED --> FAILED: 결제 시스템 거절
```

```java
// 강의 코드 - Payment
public Payment(Long enrollmentId, int amount) {
    ...
    this.status = Status.REQUESTED;            // 결제 시작됨
}
public void finish(boolean approved) {
    this.status = approved ? Status.COMPLETED : Status.FAILED;
}
```

### 2단계. 202 Accepted - "접수했어요, 결과는 나중에"

```java
// 강의 코드 - section02/flow/PaymentController
@PostMapping
@ResponseStatus(HttpStatus.ACCEPTED)                                     // 202
public Payment pay(@RequestParam Long enrollmentId, @RequestParam int amount) {
    Payment payment = paymentService.start(enrollmentId, amount);        // 1. REQUESTED 저장 + 커밋까지 끝

    paymentGateway.approve(payment.getPaymentId(), payment.getAmount())  // 2. @Async → 바로 CompletableFuture 반환
            .thenAccept(approved ->                                      // 3. 3초 뒤 결과가 오면
                    paymentService.finish(payment.getPaymentId(), approved)); //    COMPLETED/FAILED로 UPDATE

    return payment;                                                      // 4. 기다리지 않고 바로 응답
}
```

```mermaid
sequenceDiagram
    participant C as 수강생
    participant R as nio-8080-exec
    participant DB as DB
    participant A as async-1
    participant G as 결제 시스템
    C->>R: POST /payments
    R->>DB: INSERT REQUESTED, COMMIT
    R->>A: approve() 맡김
    R-->>C: 202 Accepted {status: REQUESTED}
    A->>G: 승인 요청 (3초)
    G-->>A: 승인 true
    A->>DB: UPDATE COMPLETED (thenAccept)
    C->>R: GET /payments/{id} (polling)
    R-->>C: {status: COMPLETED}
```

| 코드 | 뜻 |
|---|---|
| 200 OK | 처리 끝, 결과 여기 있음 |
| 201 Created | 새 자원 생성 끝 |
| **202 Accepted** | **요청은 받았고, 처리는 아직 끝나지 않았다** |

수강생은 202를 받고 "결제 처리 중" 화면을 띄운 뒤, `GET /payments/{paymentId}`로 상태를 주기적으로 물어본다(**polling**).

설계에서 짚을 점 두 가지.

- **`start()`의 트랜잭션이 커밋된 뒤에** 결제 시스템을 부른다. 커밋 전에 async 스레드가 이 결제를 조회하면 아직 DB에 없는 결제라 찾을 수 없기 때문이다. 그래서 컨트롤러에서 `start()`(트랜잭션 종료) → `approve()` 순서로 나눴다.
- `결제 시작됨 → 결제 시스템 호출`은 **결제 컨텍스트 안의 일**이라 이벤트를 쓰지 않았다. 이벤트는 다른 컨텍스트에 알릴 때 쓴다.

### 3단계. @Retryable - 일시 장애는 잠깐 뒤에 다시

먼저 실패를 두 종류로 나눈다. 이게 이번 강의에서 가장 중요한 판단이었다.

| 실패 종류 | 예 | 다시 하면? | 재시도 |
|---|---|---|---|
| **일시적 장애** | 응답 시간 초과, 연결 끊김 | 성공할 수 있다 | ✅ |
| **업무상 거절** | 카드 한도 초과 | 몇 번을 해도 같다 | ❌ |

Spring Framework 7에 들어온 `@Retryable`(`org.springframework.resilience.annotation`)을 쓴다. 별도 라이브러리 없이 `@EnableResilientMethods`로 켠다.

```java
// 강의 코드 - section03/retry/PaymentGateway
@Async
@Retryable(includes = GatewayTimeoutException.class, maxRetries = 3, delay = 500, multiplier = 2)
public CompletableFuture<Boolean> approve(Long paymentId, int amount) { ... }
```

| 속성 | 값 | 뜻 |
|---|---|---|
| `includes` | `GatewayTimeoutException` | **이 예외일 때만** 재시도. 거절 같은 다른 실패는 바로 끝 |
| `maxRetries` | 3 | 첫 호출 제외 최대 3번 → **총 최대 4번** 호출 |
| `delay` | 500 | 첫 재시도는 0.5초 뒤 |
| `multiplier` | 2 | 간격을 0.5초 → 1초 → 2초로 늘린다 (**지수 백오프**) |

간격을 늘리는 이유는, 이미 힘든 시스템에 요청을 쏟아부어 더 힘들게 만들지 않기 위해서다.

`@Async`와 함께 쓰면 재시도도 **async 스레드 안에서** 일어난다. 사용자는 이미 202를 받았으니 재시도를 기다리지 않는다. 대신 재시도하는 동안 async 스레드 하나를 붙잡고 있다.

### 4단계. 멱등성 - 재시도하면 두 번 결제되지 않을까?

**응답 시간 초과는 "실패"가 아니라 "결과를 모름"**이다. 결제 시스템은 이미 돈을 빼 갔는데 응답만 못 왔을 수도 있다. 그 상태에서 재시도하면 **이중 결제**가 된다.

그래서 `paymentId`를 **멱등 키**로 보내고, 결제 시스템은 이미 처리한 `paymentId`면 다시 결제하지 않고 처음 결과를 돌려준다. 실제 PG사들도 이렇게 한다.

```java
// 강의 코드 - 가짜 결제 시스템
boolean approved = results.computeIfAbsent(paymentId, id -> {
    log.info("[결제 시스템] 결제 처리 (paymentId 당 한 번만 실행된다.) ...");
    return !rejectMode;
});
if (timeoutCount.getAndUpdate(n -> Math.max(0, n - 1)) > 0) {
    throw new GatewayTimeoutException(paymentId);   // 처리는 했지만 응답이 안 간 상황
}
```

우리 쪽 `Payment.finish()`도 멱등하게 바꿨다. 재시도와 스케줄러가 같은 결제를 두 번 반영해도 결과가 바뀌지 않도록, **REQUESTED일 때만** 상태를 바꾼다.

```java
// 강의 코드 - section03 Payment
public void finish(boolean approved) {
    if (status != Status.REQUESTED) return;
    this.status = approved ? Status.COMPLETED : Status.FAILED;
}
```

재시도를 다 써도 응답이 없으면 어떻게 할까? **실패로 단정하지 않는다.** 결과를 모르니 `REQUESTED`로 남겨 둔다.

```java
// 강의 코드 - section03 PaymentController
paymentGateway.approve(paymentId, payment.getAmount())
        .thenAccept(approved -> paymentService.finish(paymentId, approved))
        .exceptionally(e -> {
            log.warn("[결제] 재시도 모두 실패 ({}) -> REQUESTED 로 두고 스케줄러가 다시 확인한다.", e.getCause().getMessage());
            return null;
        });
```

### 5단계. @Scheduled - 나중에 다시 확인

`@Retryable`이 "지금, 몇 초 안에" 다시 해 보는 것이라면, `@Scheduled`는 **"나중에" 다시 확인**하는 것이다. 재시도를 다 써도 안 됐거나, 서버가 꺼져서 기다리던 작업이 사라진 결제가 `REQUESTED`로 남는다. 이런 결제를 주기적으로 찾아서, 결제 시스템에 **결과를 조회**해 마무리한다.

```java
// 강의 코드 - section03 PaymentService
@Scheduled(fixedDelay = 5000)
@Transactional
public void recheckRequestedPayments() {
    List<Payment> payments = paymentRepository.findByStatusAndRequestedAtBefore(
            Payment.Status.REQUESTED, LocalDateTime.now().minusSeconds(15));
    for (Payment payment : payments) {
        Boolean approved = paymentGateway.findResult(payment.getPaymentId());
        payment.finish(approved);
        log.info("[결제 재확인] paymentId={}", payment.getPaymentId());
    }
}
```

**15초**는 재시도에 걸리는 최대 시간보다 넉넉하게 잡은 값이다. 아직 재시도 중인 결제를 스케줄러가 건드리지 않게 하려는 것이다.

| 실행 주기 | 뜻 |
|---|---|
| `fixedDelay = 5000` | 이전 실행이 **끝나고** 5초 뒤 (작업이 길어져도 겹치지 않음) |
| `fixedRate = 5000` | 이전 실행이 **시작하고** 5초마다 |
| `cron = "0 0 3 * * *"` | 매일 새벽 3시처럼 정해진 시각 (초 분 시 일 월 요일) |

주의할 점도 강의에서 짚었다.

- 스케줄러 스레드는 **기본 1개**(`scheduling-1`)다. 작업 하나가 오래 걸리면 다른 `@Scheduled`도 밀린다. (`spring.task.scheduling.pool.size`)
- 서버를 여러 대 띄우면 **모든 서버에서 동시에** 실행된다. 실무에서는 ShedLock 같은 도구로 한 서버만 실행하게 한다.

### 전체 흐름

```mermaid
flowchart TD
    A[POST /payments] --> B[REQUESTED 저장·커밋]
    B --> C[202 응답]
    B --> D[async: 결제 시스템 호출]
    D -->|승인/거절 응답| E[COMPLETED / FAILED]
    D -->|응답 시간 초과| F{재시도 남음?<br/>0.5s → 1s → 2s}
    F -->|예| D
    F -->|아니오| G[REQUESTED 그대로 둠]
    G --> H[15초 지나면 스케줄러가 5초마다 확인]
    H -->|결제 시스템 기록 있음| E
    H -->|기록 없음 = 요청 도착 안 함| I[FAILED]
```

### 시행착오 1: 실제 실행 기록

IntelliJ HTTP Client 기록(`.idea/httpRequests/`)에 남은 section03 [1] 시나리오(시간 초과 2번 → 결제)의 실제 결과다.

| 시각 | 요청 | 응답 |
|---|---|---|
| 12:05:09 | `PUT /payment-gateway/timeout?count=2` | `다음 2번의 호출은 응답 시간 초과` |
| 12:05:11 | `POST /payments?enrollmentId=1&amount=100000` | **202** `paymentId: 3, status: REQUESTED` |
| 12:05:24 | `GET /payments/3` | **200** `status: COMPLETED` |

시간 초과 2번을 재시도로 넘기고 결제가 완료됐다. 재미있는 점은 `requestedAt`이다. POST 응답은 `12:05:11.5917535`(메모리의 객체), GET 응답은 `12:05:12`(DB에서 읽은 값)였다. 테이블 컬럼이 소수점 없는 `DATETIME`이라 MySQL이 **.59초를 반올림**해서 저장했기 때문이다.

이 성공 전에는 `POST /payments`가 **500**으로 끝난 기록이 여러 번(10:39, 11:09, 11:43, 11:47, 11:48) 있다. 원인 메모가 남아 있지 않아 여기서는 추측하지 않는다.

### 시행착오 2: 스케줄러 코드의 null 문제

코드를 다시 읽다가 발견한 문제다. 강의 TODO 주석은 이렇게 말한다.

> 기록이 없으면(null) 요청이 도착하지 않은 것이므로 실패로 처리한다.

그런데 `findResult()`는 기록이 없으면 `null`(`Boolean`)을 돌려주고, `finish(boolean approved)`는 기본형 `boolean`을 받는다. `null`을 기본형으로 바꾸는 순간(언박싱) **`NullPointerException`**이 난다.

이 경우가 바로 강의 [실습]의 "결제 후 1초 안에 서버를 끄고 다시 켜기"다. 가짜 결제 시스템은 메모리에 기록하므로 재시작하면 기록이 `null`이 된다. 그러면:

- 기대: 20초쯤 뒤 `FAILED`로 정리됨
- 실제(코드대로라면): 스케줄러가 5초마다 NPE를 내고, `@Transactional`이라 **같은 회차의 다른 결제 변경까지 롤백**되며, 결제는 영원히 `REQUESTED`

(이 실습은 아직 직접 돌려 보지 않았다. 코드를 읽고 판단한 내용이다.)

```java
// 예시 코드 - null(기록 없음)을 false(실패)로 바꿔서 넘긴다
Boolean approved = paymentGateway.findResult(payment.getPaymentId());
payment.finish(Boolean.TRUE.equals(approved));
```

`Boolean`처럼 **null이 될 수 있는 래퍼 타입을 기본형 파라미터에 넘기는 곳**은 컴파일러가 잡아 주지 않는다. 주석에 적힌 요구사항이 코드에 반영됐는지는 직접 확인해야 한다.

## 결과 (Result)

| 상황 | 동기 호출이었다면 | 이번 구조 |
|---|---|---|
| 결제 시스템 3초 | 3초 대기 | **202 즉시 응답**, 결과는 polling |
| 시간 초과 2번 | 바로 실패 | 재시도로 **COMPLETED** (실측: 202 후 13초 뒤 조회 시 완료) |
| 업무상 거절 | 실패 | 재시도 없이 **바로 FAILED** (`.http` 기대: 승인 요청 1번만) |
| 재시도 다 써도 응답 없음 | 실패로 단정 | **REQUESTED 유지** → 스케줄러가 결과 조회 후 마무리 |
| 재시도로 같은 요청 여러 번 | 이중 결제 위험 | `paymentId` 멱등 키 + `finish()` 멱등 |

배운 점

- **응답 시간 초과는 실패가 아니라 "모름"**이다. 모를 때는 단정하지 말고, 확인할 수단(조회 API, 스케줄러)을 만든다.
- 재시도는 **멱등성**과 세트다. 멱등하지 않은 작업을 재시도하면 장애를 고치려다 사고를 낸다.
- 재시도할 실패와 하지 않을 실패를 **예외 타입으로 구분**해 두면 `@Retryable(includes=...)` 한 줄로 정책이 된다.

## 더 학습하면 좋은 개념

- **Idempotency-Key 헤더** — 결제 API들이 멱등 키를 받는 표준적인 방식. 이번 `paymentId`의 실제 버전.
- **서킷 브레이커 (Resilience4j)** — 외부 시스템이 계속 실패하면 아예 호출을 끊어 버리는 패턴. 재시도의 다음 단계.
- **지터(jitter)** — 재시도 간격을 조금씩 흩뜨려, 많은 요청이 같은 순간에 몰려 재시도하는 것을 막는다. `@Retryable`의 `jitter` 속성.
- **ShedLock** — 서버가 여러 대일 때 스케줄러를 한 대에서만 돌리는 방법.
- **Polling vs WebSocket/SSE** — 202 이후 결과를 프론트에 알려 주는 다른 방법들.

## 참고 자료

- [Spring Framework - Resilience Features (@Retryable)](https://docs.spring.io/spring-framework/reference/core/resilience.html)
- [Spring Framework - Task Execution and Scheduling (@Async, @Scheduled)](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [RFC 9110 - 202 Accepted](https://www.rfc-editor.org/rfc/rfc9110.html#name-202-accepted)
- [Java 21 API - CompletableFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)
- [MySQL - Fractional Seconds in Time Values](https://dev.mysql.com/doc/refman/8.4/en/fractional-seconds.html)
