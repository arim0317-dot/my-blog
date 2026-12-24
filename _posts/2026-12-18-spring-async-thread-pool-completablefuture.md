---
layout: post
title: "1억 명에게 알림을 보내느라 응답이 멈춘다면 - 프로세스와 스레드, @Async와 스레드 풀"
date: 2026-12-18 11:00:00 +0900
series: "Spring Event·Async"
categories: [Spring]
tags: [spring, async, thread-pool, completablefuture, thread]
mermaid: true
module: "Module 4"
---

## 들어가며 (Situation)

[앞 글]({{ site.baseurl }}/2026/12/18/spring-transactional-event-listener-after-commit/)까지 결제·수강·알림을 **이벤트와 트랜잭션** 기준으로 나눴다. 그래도 남은 문제가 하나 있다. 리스너가 여전히 **요청을 받은 스레드에서** 실행된다는 점이다. 알림이 오래 걸리면 사용자는 그만큼 응답을 기다린다.

이번 강의(`15_Spring-Async-Event/module02-async/section01`)는 이걸 **스레드** 관점에서 푼다. 먼저 프로세스와 스레드부터 정리한다.

### 프로세스와 스레드

강의 슬라이드 그림은 이렇다. IntelliJ에서 **run ▶ 버튼**을 누르면 Spring 앱이 컴퓨터 위에서 하나의 **프로세스**로 뜨고(8080 포트), 그 안에서 **스레드**라는 "일꾼"들이 실제 일을 한다.

```mermaid
flowchart LR
    R[▶ run 버튼] --> PR
    subgraph PR[프로세스: Spring APP :8080]
      direction TB
      T1[스레드 = 일꾼 1<br/>nio-8080-exec-1]
      T2[스레드 = 일꾼 2<br/>async-1]
    end
```

| | 프로세스 | 스레드 |
|---|---|---|
| 비유 | 공장 (실행 중인 프로그램) | 공장 안의 일꾼 |
| 메모리 | 각자 독립 | 같은 프로세스의 힙을 **공유** |
| 이 강의에서 | Spring 앱 1개 | 요청 처리 `nio-8080-exec-N`, 비동기 `async-N`, 스케줄러 `scheduling-1` |

Tomcat은 요청이 들어올 때마다 요청 처리 스레드(`nio-8080-exec-N`) 하나에게 일을 맡긴다. 그 스레드가 컨트롤러 → 서비스를 **위에서 아래로** 실행하고, 끝나야 응답이 나간다.

## 문제 상황 (Task)

### 동기 방식의 한계

강의 슬라이드의 요구사항이다.

> 상인회가 쿠폰을 발급하면, 우리 서비스 모든 회원에게 쿠폰 발급 알림을 발송한다.
> 우리 서비스는 **1억 명**의 회원을 가지고 있다고 가정해 보자.

```java
// 슬라이드의 코드 (예시)
public void 쿠폰발급() {
    쿠폰발급();   // 1줄
    알림발송();   // 2줄 - 1억 명에게
}
```

동기 방식은 위에서 아래로 흐른다. 2줄(알림 1억 건)이 끝나야 `쿠폰발급()`이 끝나고, 그제야 상인회에게 "발급 완료" 응답이 간다. 슬라이드가 제시한 해결 방향은 두 가지다.

1. **event 방식**으로 알림/쿠폰 도메인의 결합도 낮추기 → [이벤트 글]({{ site.baseurl }}/2026/12/18/spring-event-domain-coupling-eventlistener/)
2. **별도의 쓰레드**에서 작업을 하게 분리 → **이번 글**

실습에서는 "알림 1건 = 2초"(`Thread.sleep(2000)`)로 흉내 낸다.

## 해결 과정 (Action)

### 1. @EnableAsync + @Async

```java
// 강의 코드
@SpringBootApplication
@EnableAsync           // @Async 기능 켜기
public class Section01Application { ... }

@Service
public class NotificationService {
    public void sendSync(String to) {      // 동기
        sleep(2000);
        log.info("[알림] {} 에게 발송 완료", to);
    }

    @Async                                  // 다른 스레드에서 실행
    public void sendAsync(String to) {
        sleep(2000);
        log.info("[알림] {} 에게 발송 완료", to);
    }
}
```

`@Async`가 붙은 메서드를 부르면 **프록시**가 호출을 가로채서 스레드 풀에 작업을 맡기고, 호출한 쪽은 기다리지 않고 바로 다음 줄로 간다.

```mermaid
sequenceDiagram
    participant C as Client
    participant R as nio-8080-exec-1
    participant Px as @Async 프록시
    participant A as async-1
    C->>R: POST /notifications/async
    R->>Px: sendAsync()
    Px->>A: 작업 맡김 (스레드 풀)
    Px-->>R: 즉시 반환
    R-->>C: "응답까지 3ms"
    A->>A: sleep 2초 → "발송 완료" 로그
```

### 2. 실제로 측정한 응답 시간

IntelliJ HTTP Client는 응답을 `.idea/httpRequests/`에 시각별로 저장한다. 실습하며 남은 기록이 그대로 비교 자료가 됐다.

**처음(오전)**: TODO를 채우기 전, `@Async`가 아직 동작하지 않던 상태

| 요청 | 응답 |
|---|---|
| `/notifications/async` (09:37) | `비동기 : 응답까지 2003ms` |
| `/notifications/parallel` (10:11, 10:15) | `응답까지 4005ms`, `4027ms` |
| `/notifications/error` (10:17, 10:19) | **500** Internal Server Error |

**완성 후(12:03~12:04)**

| 요청 | 응답 | 해석 |
|---|---|---|
| `/notifications/async` | `비동기 : 응답까지 3ms` | 2초 작업을 기다리지 않는다 |
| `/notifications/parallel` | `이메일 발송 완료, 문자 발송 완료 : 응답까지 2005ms` | 2초 + 2초가 아니라 **동시에 2초** |
| `/notifications/error` | **200** `요청 성공 (예외는 콘솔 로그에만 남는다.)` | 예외가 호출자에게 안 온다 |
| `/notifications/self-invocation` | `응답까지 4019ms` | `@Async`가 **안 먹었다** (아래 4번) |
| `/notifications/bulk?count=20` | `20건 중 14건 접수, 6건 거절` | 스레드 풀 한계 (아래 5번) |

`async`는 **2003ms → 3ms**, `parallel`은 **4005ms → 2005ms**로 줄었다. (동기 `/notifications/sync`는 이번 기록에 없어서 표에서 뺐다. 강의 `.http` 기준 기대값은 2초다.)

### 3. 결과가 필요하면 CompletableFuture

`void`로는 "작업이 끝났는지, 결과가 뭔지" 알 수 없다. 결과가 필요하면 반환 타입을 **`CompletableFuture<T>`**로 한다. "지금은 비어 있지만, 나중에 결과가 채워질 상자"다.

```java
// 강의 코드
@Async
public CompletableFuture<String> send(String channel, String to) {
    sleep(2000);
    return CompletableFuture.completedFuture(channel + " 발송 완료");
}

// 컨트롤러
CompletableFuture<String> email = notificationService.send("이메일", to);  // 바로 반환, async-1이 작업
CompletableFuture<String> sms   = notificationService.send("문자", to);    // 바로 반환, async-2가 작업
String result = email.join() + ", " + sms.join();  // join() : 결과가 나올 때까지 기다린다
```

| 시간 | 0초 | → | 2초 |
|---|---|---|---|
| `async-1` | 이메일 시작 | 진행 중 | 완료 |
| `async-2` | 문자 시작 | 진행 중 | 완료 |
| 요청 스레드 | `join()` 대기 | 대기 | 응답 (측정 2005ms) |

이메일과 문자가 **동시에** 2초씩 돌고, 요청 스레드는 둘 다 끝날 때까지 `join()`으로 기다린다. 그래서 4초가 아니라 2초다. 이 요청은 기다리긴 하지만, **둘을 나란히 돌리는 것**이 목적이다.

JavaScript의 `Promise.all`과 비슷한 그림이다. ([JS 비동기 글]({{ site.baseurl }}/2026/11/20/javascript-callback-hell-promise-async-await/) 참고) 다만 JS는 스레드 하나 + 이벤트 루프로, Java는 **스레드 여러 개**로 동시성을 만든다는 점이 다르다.

### 4. 주의할 점 세 가지

**(1) void 비동기 메서드의 예외는 호출자에게 안 온다**

```java
@Async
public void sendWithError(String to) {
    sleep(500);
    throw new IllegalStateException(to + " 에게 알림 발송 실패");
}
```

`/notifications/error`가 **200**을 받았다. 요청 스레드는 이미 떠났기 때문에 예외를 받을 사람이 없다. Spring이 콘솔에 `Unexpected exception occurred invoking async method` 로그만 남긴다. `AsyncUncaughtExceptionHandler`를 등록하거나, `CompletableFuture`로 반환해 받는 쪽에서 처리해야 한다.

**(2) self-invocation - 같은 클래스 안에서 부르면 @Async가 안 된다**

```java
// 강의 코드
public void sendTwice(String to) {
    sendAsync(to);   // this.sendAsync() - 프록시를 거치지 않는다
    sendAsync(to);
}
```

측정 결과 **4019ms**. 2초짜리가 요청 스레드에서 두 번 돈 것이다. `@Async`는 **프록시가 호출을 가로채야** 동작하는데, `this.xxx()`는 프록시 바깥이 아니라 객체 안에서 바로 부르는 호출이다. [AOP]({{ site.baseurl }}/2026/11/02/spring-aop-logging-performance/), `@Transactional`과 똑같은 이유다.

| 호출 방식 | 프록시 경유 | @Async 동작 |
|---|---|---|
| 컨트롤러 → `notificationService.sendAsync()` | ✅ | ✅ |
| `sendTwice()` 안에서 → `sendAsync()` | ❌ | ❌ (4019ms) |

**(3) 스레드는 무한하지 않다 → 스레드 풀**

### 5. 스레드 풀 - 일꾼을 미리 뽑아 두고 돌려 쓴다

요청마다 스레드를 새로 만들면 비싸고, 1억 건이면 서버가 버티지 못한다. Spring Boot는 `@Async`용으로 `ThreadPoolTaskExecutor`를 만들어 주고, 크기는 설정으로 정한다.

```yaml
# 강의 코드 - application.yaml
spring:
  task:
    execution:
      thread-name-prefix: async-
      pool:
        core-size: 2        # 기본 일꾼
        queue-capacity: 10  # 대기열
        max-size: 4         # 대기열이 꽉 차면 늘릴 수 있는 최대 일꾼
```

작업이 들어오면 이 순서로 처리된다.

```mermaid
flowchart TD
    J[새 작업] --> A{실행 중 스레드 < core 2?}
    A -->|예| T[새 스레드에서 실행]
    A -->|아니오| B{큐에 자리 있음? 10칸}
    B -->|예| Q[큐에서 대기]
    B -->|아니오| C{스레드 < max 4?}
    C -->|예| T2[스레드 추가해서 실행]
    C -->|아니오| X[거절<br/>TaskRejectedException]
```

`bulk?count=20`의 측정 결과 **14건 접수, 6건 거절**이 정확히 이 계산이다.

| 작업 번호 | 처리 |
|---|---|
| 1~2 | core 스레드 2개 (`async-1`, `async-2`) |
| 3~12 | 큐 10칸에서 대기 |
| 13~14 | 큐가 꽉 차서 스레드 추가 (`async-3`, `async-4`) |
| 15~20 | **거절** (6건) |

**큐가 먼저 차고, 그다음에야 스레드가 늘어난다**는 순서가 직관과 반대라 헷갈리기 쉽다. 그리고 설정을 안 하면 기본값은 core 8개, **큐 무제한**이다. 스레드는 절대 늘지 않고, 작업은 거절되지 않은 채 큐에 끝없이 쌓인다(메모리 위험).

## 결과 (Result)

| 요청 | Before (@Async 동작 전) | After |
|---|---|---|
| 알림 1건 응답 | 2003ms | **3ms** |
| 이메일 + 문자 | 4005ms | **2005ms** |
| 비동기 예외 | 500 | 200 (예외는 로그로) |
| 20건 일괄 | - | 14건 접수 / 6건 거절 (core 2, queue 10, max 4) |

배운 점

- `@Async`는 "빨라지는" 게 아니라 **기다리지 않는 것**이다. 알림은 여전히 2초 걸린다. 다만 응답과 상관없는 일꾼이 한다.
- 비동기로 넘긴 순간 **예외도 같이 넘어간다.** 실패를 누가 처리할지 정해야 한다.
- 스레드 풀 설정은 "얼마나 받아 주고, 언제 거절할지"를 정하는 일이다.

## 더 학습하면 좋은 개념

- **`AsyncUncaughtExceptionHandler` / `AsyncConfigurer`** — void 비동기 메서드의 예외를 한곳에서 처리하는 방법.
- **`RejectedExecutionHandler` 정책** — 거절 대신 호출한 스레드가 직접 실행(`CallerRunsPolicy`)하는 등 넘칠 때의 전략.
- **가상 스레드 (Java 21, `spring.threads.virtual.enabled`)** — 스레드를 아주 싸게 만들 수 있게 되면 스레드 풀 설계가 어떻게 달라지는지.
- **`ThreadLocal`과 비동기** — 다른 스레드로 넘어가면 트랜잭션, 보안 컨텍스트(로그인 정보)가 따라가지 않는다.
- **`CompletableFuture` 조합 (`thenApply`, `thenCompose`, `allOf`)** — `join()`으로 막지 않고 결과를 이어 붙이는 방법. 다음 글의 결제 흐름에서 쓴다.

## 참고 자료

- [Spring Framework - Task Execution and Scheduling (@Async)](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Spring Boot - Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)
- [Spring Framework - Understanding AOP Proxies (self-invocation)](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html)
- [Java 21 API - CompletableFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)
- [Java 21 API - ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)
