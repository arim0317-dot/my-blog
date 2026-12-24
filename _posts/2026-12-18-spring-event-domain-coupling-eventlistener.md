---
layout: post
title: "알림이 실패했는데 결제까지 취소된다? 도메인 간 강한 결합을 Spring Event로 끊기"
date: 2026-12-18 09:00:00 +0900
series: "Spring Event·Async"
categories: [Spring]
tags: [spring, application-event, eventlistener, coupling, bounded-context]
mermaid: true
module: "Module 4"
---

## 들어가며 (Situation)

이번 강의(`15_Spring-Async-Event/module01-spring-event`)는 앞서 했던 **LMS 이벤트 스토밍 보드**에서 출발한다. 보드에 적힌 시스템 요구사항은 한 줄이다.

> 강의를 수강할 때 결제가 완료되면 수강 신청이 된다.

보드에서는 **결제(Payment)**와 **수강 관리(Enrollment Management)**를 서로 다른 바운디드 컨텍스트로 나누고, 둘 사이를 **Event** 화살표로 연결했다. 여기에 결제 완료 **알림(Notification)**도 붙는다.

```mermaid
flowchart LR
    subgraph 결제 컨텍스트
      P[결제하기] --> PC([결제 완료됨])
    end
    subgraph 수강 관리 컨텍스트
      E[수강 승인하기] --> EA([수강 승인됨])
    end
    subgraph 알림 컨텍스트
      N[알림 보내기]
    end
    PC -- Event --> E
    PC -- Event --> N
```

이 글은 "Event로 연결한다"가 **코드에서 무엇을 의미하는지**, 그리고 왜 그래야 하는지를 정리한다.

## 문제 상황 (Task)

### SW 개발에서 중요한 것: 낮은 결합도, 높은 응집도

강의 슬라이드에서 별표를 친 문장이다.

| 용어 | 뜻 | 좋은 상태 |
|---|---|---|
| **결합도** (Coupling) | 모듈끼리 서로를 얼마나 알고 의존하는가 | **낮을수록** 좋다 - 하나를 고쳐도 다른 게 안 흔들린다 |
| **응집도** (Cohesion) | 한 모듈 안의 코드가 하나의 목적에 얼마나 모여 있는가 | **높을수록** 좋다 - 결제 코드엔 결제 일만 |

### 일부러 강하게 결합한 코드 (section01)

section01은 이벤트 없이, 결제가 수강과 알림을 **직접 호출**하도록 일부러 만들었다.

```java
// 강의 코드 - section01/coupling/PaymentService
@Service
@RequiredArgsConstructor
public class PaymentService {
    private final PaymentRepository paymentRepository;
    // 다른 컨텍스트에 대한 의존성
    private final EnrollmentService enrollmentService;
    private final NotificationSender notificationSender;

    @Transactional
    public Payment pay(Long enrollmentId, int amount) {
        Payment payment = paymentRepository.save(new Payment(enrollmentId, amount));
        enrollmentService.approve(enrollmentId);                     // 수강 컨텍스트 직접 호출
        notificationSender.send(amount + "원 결제가 완료되었습니다.");   // 알림 컨텍스트 직접 호출
        return payment;
    }
}
```

문제는 두 가지다.

1. **결제가 수강과 알림을 전부 알고 있다.** 결제 후 할 일(포인트 적립, 강사 알림 …)이 늘어날 때마다 결제 코드를 고쳐야 한다. 결합도가 높고, 결제 클래스의 응집도는 떨어진다.
2. **모든 게 하나의 트랜잭션이다.** 강의 슬라이드("도메인 간의 강한 결합 시 문제")의 내용 그대로다.

> 하나의 트랜잭션에 각각의 바운디드 컨텍스트 도메인 로직들이 섞여 있기 때문에,
> 하나의 로직만 오류가 발생하더라도 정상적인 동작을 하는 로직도 전부 Rollback이 된다.

실습용 가짜 알림 시스템에는 **장애 모드**가 있다(`PUT /notification/fail-mode?enabled=true` → `send()`가 예외를 던짐). `.http` 시나리오는 이렇다.

| 순서 | 요청 | 결과 |
|---|---|---|
| 1 | 결제 (1번 수강, 15만원) | 결제 완료 + 수강 승인 + 알림 |
| 2 | 알림 장애 모드 켜기 | |
| 3 | 결제 (2번 수강) | **500** - 알림 실패 때문에 결제까지 실패 |
| 4 | `GET /payments` | 2번 결제 **없음** (롤백) |
| 5 | `GET /enrollments` | 2번 수강도 **APPLIED 그대로** (롤백) |

```mermaid
sequenceDiagram
    participant C as Client
    participant P as PaymentService
    participant E as EnrollmentService
    participant N as NotificationSender
    participant DB as DB
    C->>P: POST /payments
    Note over P,DB: 트랜잭션 시작 (하나뿐)
    P->>DB: INSERT 결제
    P->>E: approve()
    E->>DB: UPDATE 수강 APPROVED
    P->>N: send()
    N--xP: 💥 IllegalStateException
    Note over P,DB: 전부 ROLLBACK
    P-->>C: 500
```

돈은 정상적으로 결제됐는데, **알림 하나 못 보냈다고** 결제 기록이 사라진다. 과제는 이것이다.

> 결제는 자기 일만 하고, 결제 후의 일은 결제가 몰라도 되게 만든다.

## 해결 과정 (Action)

### 1. 대안 비교

| 방법 | 결제가 수강·알림을 아는가 | 새 후속 작업 추가 시 | 비고 |
|---|---|---|---|
| 직접 호출 (section01) | 안다 | 결제 코드 수정 | 현재 문제 |
| 인터페이스로 추상화 | 인터페이스는 안다 | 결제 코드 수정 (호출 추가) | 결합은 약해지지만 여전히 "누구를 부를지"를 안다 |
| **Spring 이벤트** (section02) | **모른다** | **리스너 클래스만 추가** | 별도 의존성 없음 (`spring-context`) |
| 메시지 브로커 (Kafka 등) | 모른다 | 컨슈머 추가 | 서버가 나뉠 때. 이번 범위 밖 |

같은 애플리케이션 안에서 컨텍스트를 나누는 단계라서, 추가 인프라가 필요 없는 **Spring 이벤트**를 쓴다.

### 2. 이벤트 객체 - 받는 쪽에 필요한 값만

```java
// 강의 코드
public record PaymentCompletedEvent(Long paymentId, Long enrollmentId, int amount) {
}
```

보드의 도메인 이벤트 "결제 완료됨"을 **다른 컨텍스트에 알려 줄 때만** 객체로 만든다. `Payment` 엔티티를 통째로 넘기지 않는 이유는, 받는 쪽이 결제의 내부 구조에 묶이기 때문이다(그러면 다시 결합이 생긴다). 수강 승인엔 `enrollmentId`, 알림엔 `amount`, 관리자 알림엔 `paymentId`가 필요해서 딱 그 셋만 담았다.

### 3. 발행 - ApplicationEventPublisher

```java
// 강의 코드 - section02/event/PaymentService
private final PaymentRepository paymentRepository;
private final ApplicationEventPublisher eventPublisher;   // 수강·알림 의존성 대신 발행기 하나

@Transactional
public Payment pay(Long enrollmentId, int amount) {
    Payment payment = paymentRepository.save(new Payment(enrollmentId, amount));
    eventPublisher.publishEvent(
            new PaymentCompletedEvent(payment.getPaymentId(), enrollmentId, amount));
    log.info("[결제] 결제하기 메서드 끝 (아직 커밋 전)");
    return payment;
}
```

`EnrollmentService`, `NotificationSender` 필드가 사라졌다. 결제는 "결제가 완료되었다"고 **외치기만** 하고, 누가 듣는지는 모른다.

### 4. 구독 - @EventListener

```java
// 강의 코드 - section02/event/EnrollmentEventListener (수강 관리 컨텍스트)
@EventListener
@Order(1)   // 숫자가 작을수록 먼저
public void approve(PaymentCompletedEvent event) {
    enrollmentService.approve(event.enrollmentId());
}

// 강의 코드 - section02/event/NotificationEventListener (알림 컨텍스트)
@EventListener
@Order(2)
public void notifyStudent(PaymentCompletedEvent event) {
    notificationSender.send(event.amount() + "원 결제가 정상 완료 되었습니다!");
}

@EventListener(condition = "#event.amount >= 150000")   // SpEL 조건
@Order(3)
public void notifyAdmin(PaymentCompletedEvent event) {
    notificationSender.send("[관리자] 고액 결제 - 결제 ID : " + event.paymentId() + " 특별 관리");
}
```

| 요소 | 역할 |
|---|---|
| **메서드 파라미터 타입** | 어떤 이벤트를 받을지 정한다 (`PaymentCompletedEvent`) |
| `@Order(n)` | 같은 이벤트를 받는 리스너가 여럿일 때 순서 |
| `condition` (SpEL) | 조건이 참일 때만 실행 - 15만원 이상이면 관리자에게도 알림 |

하나의 이벤트를 여러 컨텍스트가 구독할 수 있다. 포인트 적립이 생기면? **결제 코드는 그대로 두고 `PointEventListener`만 추가**하면 된다.

```mermaid
flowchart LR
    P[PaymentService] -->|publishEvent| C[Spring 컨테이너]
    C -->|1| E[EnrollmentEventListener.approve]
    C -->|2| N1[NotificationEventListener.notifyStudent]
    C -.->|3, amount ≥ 150000일 때만| N2[NotificationEventListener.notifyAdmin]
```

### 5. 그런데… 장애 모드에서 결과가 똑같다

section02로 같은 `.http` 시나리오를 돌리면:

| 순서 | 요청 | section01 | section02 |
|---|---|---|---|
| 3 | 알림 장애 중 결제 | 500 | **500** |
| 4 | 결제 목록 | 롤백 | **롤백** |
| 5 | 수강 목록 | APPLIED | **APPLIED** |

코드 구조(의존성)는 분리됐는데 **실행 결과는 그대로**다. 이유는 `@EventListener`가 기본적으로 **동기**이기 때문이다.

- 리스너는 발행한 쪽과 **같은 스레드**(`nio-8080-exec-N`)에서 실행된다.
- **같은 트랜잭션**(`PaymentService.pay`) 안에서 실행된다. `EnrollmentService`가 트랜잭션 이름을 로그로 찍게 해 두어서 콘솔에서 확인할 수 있다.
- 그래서 `publishEvent()`는 리스너가 **전부 끝나야** 돌아오고, 리스너의 예외는 결제까지 롤백시킨다.

```mermaid
sequenceDiagram
    participant P as PaymentService.pay
    participant C as 컨테이너
    participant E as 수강 리스너
    participant N as 알림 리스너
    Note over P: 트랜잭션 T1 시작
    P->>C: publishEvent()
    C->>E: approve() (같은 스레드, T1)
    C->>N: notifyStudent() (같은 스레드, T1)
    N--xC: 💥 예외
    C--xP: 예외 전파
    Note over P: T1 ROLLBACK
```

정리하면, 이벤트는 **"누가 누구를 아는가"(코드 결합)**를 끊었지만 **"언제, 어떤 트랜잭션에서 실행되는가"(실행 결합)**는 아직 그대로다. 이걸 끊는 게 다음 글의 `@TransactionalEventListener`다.

## 결과 (Result)

| 항목 | section01 (직접 호출) | section02 (@EventListener) |
|---|---|---|
| `PaymentService`의 다른 컨텍스트 의존성 | 2개 (`EnrollmentService`, `NotificationSender`) | **0개** (`ApplicationEventPublisher`만) |
| 후속 작업 추가 시 결제 코드 수정 | 필요 | **불필요** (리스너 추가) |
| 조건부 실행 (15만원 이상) | 결제 코드에 `if` | 리스너의 `condition` |
| 알림 장애 시 결제 | 롤백 | **여전히 롤백** |

배운 점

- 이벤트를 쓴다고 바로 독립적인 것은 아니다. **코드 결합과 실행(트랜잭션) 결합은 따로 끊어야 한다.**
- 이벤트에는 엔티티 대신 **필요한 값만** 담는다. 그래야 결합이 다시 생기지 않는다.

## 더 학습하면 좋은 개념

- **바운디드 컨텍스트와 컨텍스트 맵 (DDD)** — 보드에 그려진 OHS(Open Host Service), Event 같은 관계가 무엇을 뜻하는지.
- **옵저버 패턴 / 발행-구독(Pub/Sub)** — Spring 이벤트가 기반한 디자인 패턴.
- **`@TransactionalEventListener`** — 트랜잭션 결과에 맞춰 리스너를 실행한다. ([다음 글]({{ site.baseurl }}/2026/12/18/spring-transactional-event-listener-after-commit/))
- **트랜잭셔널 아웃박스 패턴** — 이벤트를 DB에 함께 저장해, 서버가 꺼져도 이벤트가 사라지지 않게 하는 방법.
- **메시지 브로커 (Kafka, RabbitMQ)** — 컨텍스트가 서로 다른 서버로 나뉠 때의 이벤트 전달.

## 참고 자료

- [Spring Framework - Standard and Custom Events](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events)
- [Spring Framework API - @EventListener](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/event/EventListener.html)
- [Spring Framework API - ApplicationEventPublisher](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/context/ApplicationEventPublisher.html)
