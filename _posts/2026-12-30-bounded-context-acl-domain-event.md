---
layout: post
title: "수강이 강좌의 Repository를 주입받으면 안 되는 이유 - 바운디드 컨텍스트, ACL, 도메인 이벤트로 컨텍스트 잇기"
date: 2026-12-30 11:00:00 +0900
series: "Architecture"
categories: [Spring]
tags: [ddd, bounded-context, domain-event, anti-corruption-layer, spring]
mermaid: true
module: "Module 4"
---

## 들어가며 (Situation)

[앞 글]({{ site.baseurl }}/2026/12/30/clean-architecture-port-adapter-archunit/)에서 한 컨텍스트 **안**의 계층(domain → application → infrastructure)을 나눴다. 이번 글은 `17_Architecture` 강의의 두 번째 주제인 **컨텍스트 사이**의 이야기다.

LMS에는 강좌, 수강 관리, 결제라는 세 덩어리가 있다. 지난번 이벤트 스토밍 보드에서 나눈 그대로다. 이 셋은 같은 서버, 같은 DB에 있지만 강의에서는 이렇게 말했다.

> 수강과 강의는 별도의 바운디드 컨텍스트이다. (다른 생명주기) 다른 바운디드 컨텍스트끼리의 직접적인 의존은 반드시 피해야 한다.

## 문제 상황 (Task)

수강 신청을 하려면 강좌의 정원을 확인해야 한다. 가장 쉬운 방법은 이것이다.

```java
// 예시 코드 - 강의가 "하지 말라" 고 한 방법
@Service
public class EnrollmentCommandService {
    private final CourseRepository courseRepository;   // 강좌 컨텍스트의 저장소를 바로 주입

    public Long apply(...) {
        Course course = courseRepository.findById(courseId).orElseThrow();
        course.reserveSeat();
        ...
    }
}
```

한 줄이면 되는데 왜 안 될까?

| 문제 | 설명 |
|------|------|
| 강좌의 내부가 새어 나온다 | 수강이 `Course` 모델, 저장 방식, 정원 규칙까지 다 알게 된다 |
| 강좌가 바뀌면 수강도 깨진다 | 강좌 팀이 `Course` 필드를 바꾸면 수강 코드가 컴파일 에러 |
| 서버를 나눌 수 없다 | 강좌를 다른 서버로 떼어 내는 순간(MSA) `CourseRepository`를 주입할 방법이 없다. 강의 표현으로 "대형 사고" |
| 결제 결과 반영이 얽힌다 | 결제가 끝나면 수강을 승인해야 하는데, 결제가 수강을 직접 부르면 결제가 수강의 내부를 알아야 한다 |

그래서 과제는 **"서로 모르면서도 함께 일하게 만드는 것"**이었다. 강의 코드 주석에 해결 방향이 세 줄로 적혀 있었다.

1. 다른 바운디드 컨텍스트끼리 직접 의존하지 않는다.
2. interface를 활용해 구현체를 숨긴다. (Port / Adapter)
3. event를 활용한다. (발행과 구독으로 결합도 분리)

## 해결 과정 (Action)

### 1. 세 컨텍스트와 만나는 방식

먼저 전체 그림이다.

```mermaid
flowchart LR
    subgraph COURSE["강좌"]
        CUC["CourseCommandUseCase<br/>CourseQueryUseCase<br/>(공개한 문)"]
    end
    subgraph ENROLL["수강 관리"]
        CP["CoursePort"] -.-> CA["CourseAdapter"]
        EUC["EnrollmentQueryUseCase<br/>(공개한 문)"]
        PRL["PaymentResultListener"]
    end
    subgraph PAY["결제"]
        EP["EnrollmentPort"] -.-> EA["EnrollmentAdapter (ACL)"]
        EV["PaymentCompletedEvent<br/>PaymentFailedEvent<br/>(공개한 약속)"]
    end
    CA -->|동기 호출| CUC
    EA -->|동기 호출| EUC
    EV -.->|이벤트| PRL
```

| 누가 → 누구 | 무엇이 필요한가 | 방식 |
|-------------|-----------------|------|
| 수강 → 강좌 | 정원 확인 (자리 잡기) | 동기 호출: `CoursePort` → 강좌의 UseCase |
| 결제 → 수강 | "이 수강을 얼마에 결제할 수 있나?" | 동기 호출: `EnrollmentPort` → 수강의 UseCase (ACL로 번역) |
| 결제 → 수강 | "결제가 끝났다" | **이벤트**: 결제가 발행, 수강이 구독 |

규칙은 하나다. **다른 컨텍스트의 도메인 모델과 Repository는 절대 쓰지 않고, 상대가 공개한 문(UseCase)이나 약속(이벤트)만 쓴다.**

DB도 같은 원칙이다. 강의 SQL 스크립트 주석에 "테이블마다 주인 컨텍스트가 있다. 다른 컨텍스트의 테이블은 읽지도 쓰지도 않는다. (컨텍스트 사이에는 FK도 걸지 않는다.)"라고 적혀 있다. `arch_payment.enrollment_id`는 FK 없이 **값으로만** 가진다. 나중에 DB를 나눌 수 있게 하려는 것이다.

### 2. 수강 → 강좌: 필요한 만큼만 적은 Port

수강은 강좌에게 바라는 것을 **수강의 관점에서, 필요한 만큼만** 인터페이스로 적는다.

```java
// enrollment/application/port/CoursePort.java (강의 코드)
public interface CoursePort {
    void reserveSeat(Long courseId);   // 정원 확인 : 자리를 하나 잡는다
    void releaseSeat(Long courseId);   // 잡아 둔 자리를 돌려준다
    List<CourseInfo> findCourses(Collection<Long> courseIds);
}

/* 수강이 강좌에 대해 알아야 하는 것. 정원과 남은 자리는 강좌의 일이라 없다. */
public record CourseInfo(Long courseId, String title, int price) { }
```

`CourseInfo`에는 정원(`capacity`)이 없다. 수강은 정원이 몇 명인지 알 필요가 없고 "자리를 잡아 줘"라고만 하면 된다. 구현은 바깥(infrastructure)에 있다.

```java
// enrollment/infrastructure/adapter/CourseAdapter.java (강의 코드)
/* 강좌가 다른 서버로 나가면 이 클래스만 HTTP 호출로 바꾼다. */
@Component
@RequiredArgsConstructor
public class CourseAdapter implements CoursePort {

    private final CourseCommandUseCase courseCommandUseCase;   // 강좌가 공개한 문
    private final CourseQueryUseCase courseQueryUseCase;

    @Override
    public void reserveSeat(Long courseId) {
        courseCommandUseCase.reserveSeat(courseId);
    }
    // ...
}
```

수강의 서비스는 `CoursePort`(자기 패키지의 인터페이스)만 안다. 강좌가 다른 서버로 나가는 날, `CourseAdapter` 안을 `RestClient` 호출로 바꾸면 **수강의 서비스와 도메인은 한 줄도 바뀌지 않는다.**

```java
// EnrollmentCommandService.apply (강의 코드)
coursePort.reserveSeat(command.courseId());                        // 강좌는 Port 로만
Enrollment enrollment = Enrollment.apply(command.courseId(), command.studentId(), clock.instant());
return enrollmentRepository.save(enrollment).getId();              // 저장도 Port 로만
```

`@Transactional`이 서비스에 걸려 있어서 "자리 잡기"와 "수강 저장"은 함께 성공하거나 함께 실패한다.

### 3. 결제 → 수강: ACL(Anti-Corruption Layer)로 말을 번역한다

결제는 "이 수강을 결제해도 되나?"를 물어야 한다. 그런데 수강의 말은 `EnrollmentStatus.APPLIED`, `EnrollmentView` 같은 **수강의 언어**다. 결제가 이걸 그대로 쓰면 수강의 언어가 결제 안으로 스며든다(오염된다). 그래서 결제는 **결제의 언어**로 Port를 적는다.

```java
// payment/application/port/EnrollmentPort.java (강의 코드)
public interface EnrollmentPort {
    PayableEnrollment getPayableEnrollment(Long enrollmentId);   // "결제할 수 있는 수강"
}
```

그리고 Adapter가 **번역**한다.

```java
// payment/infrastructure/adapter/EnrollmentAdapter.java (강의 코드)
/* 하는 일은 번역이다. 수강 관리의 말(EnrollmentView, "APPLIED")을 결제의 말(PayableEnrollment, payable)로 바꾼다.
   이 번역층이 ACL(Anti-Corruption Layer) 이다. 수강 관리의 모델이 바뀌어도 고칠 곳은 이 클래스 하나다. */
@Component
@RequiredArgsConstructor
public class EnrollmentAdapter implements EnrollmentPort {

    private final EnrollmentQueryUseCase enrollmentQueryUseCase;

    @Override
    public PayableEnrollment getPayableEnrollment(Long enrollmentId) {
        EnrollmentView enrollment = enrollmentQueryUseCase.findEnrollment(enrollmentId);
        return new PayableEnrollment(enrollment.enrollmentId(), enrollment.price(), "APPLIED".equals(enrollment.status()));
    }
}
```

`"APPLIED".equals(...)`라는 수강의 사정은 이 한 줄에 갇힌다. 결제 서비스는 `payable`이라는 결제의 말만 본다. 수강이 상태 이름을 `REQUESTED`로 바꿔도 고칠 곳은 이 Adapter 하나다.

강의 주석에 비교가 하나 있었다. "참고 교안은 상대의 Repository를 불렀다. 그러면 상대의 저장 방식이 바뀔 때 우리도 흔들린다." 같은 Port/Adapter 모양이라도 **Adapter가 상대의 무엇을 부르느냐**가 중요하다는 뜻이다.

### 4. 결제 → 수강: "결제 완료됨"은 이벤트로

결제가 끝나면 수강을 승인해야 한다. 결제가 `enrollmentCommandUseCase.approve()`를 직접 부를 수도 있다. 하지만 그러면 결제가 "결제 후에 누가 무엇을 해야 하는지"를 알아야 한다. 나중에 "결제 완료되면 알림도 보내자", "포인트도 쌓자"가 생기면 결제 코드가 계속 커진다.

그래서 결제는 **"결제가 완료됐다"는 사실만 발표**하고, 누가 반응할지는 모른다.

| | 커맨드 (보드의 파랑 스티커) | 이벤트 (보드의 주황 스티커) |
|---|---|---|
| 뜻 | 해 달라는 요청 | 이미 일어난 사실 |
| 이름 | 명령형: 결제하기 | 과거형: 결제 완료됨 (`PaymentCompletedEvent`) |
| 실패 | 할 수 있다 | 되돌릴 수 없다 |
| 받는 쪽 | 정해져 있다 | 발행하는 쪽은 모른다 |

이벤트 클래스는 결제가 **공개한 약속(Published Language)**이다. 그래서 다른 컨텍스트가 이 클래스를 알아도 된다. 대신 강의 주석대로 "필드를 바꾸면 듣는 쪽이 깨진다. 이벤트는 신중하게 고친다."

```java
// payment/domain/event/PaymentCompletedEvent.java (강의 코드)
public record PaymentCompletedEvent(Long paymentId, Long enrollmentId, Instant occurredAt) implements DomainEvent { }
```

강의에서 하나 더 짚은 점이 있다. **보드의 주황 스티커가 모두 클래스가 되지는 않는다.** "수강 승인됨"은 지금 반응하는 곳이 없어서 이벤트 클래스를 만들지 않고 상태(`APPROVED`)로만 남긴다. 반응할 곳이 생기면 그때 만든다.

### 5. 도메인은 "기록"만, 발행은 저장한 뒤에

여기가 가장 섬세한 부분이었다. 도메인은 Spring의 `ApplicationEventPublisher`를 모른다(앞 글의 ArchUnit 규칙). 그래서 도메인은 이벤트를 **리스트에 기록만** 한다.

```java
// payment/domain/model/Payment.java (강의 코드 일부)
private final List<DomainEvent> domainEvents = new ArrayList<>();

public void complete(Instant now) {
    ensureStarted();
    this.status = PaymentStatus.COMPLETED;
    domainEvents.add(new PaymentCompletedEvent(id, enrollmentId, now));   // 기록만 한다
}

/* 기록해 둔 이벤트를 꺼내 준다. 꺼내면 비운다. (같은 이벤트를 두 번 발행하지 않는다.) */
public List<DomainEvent> pullDomainEvents() {
    List<DomainEvent> events = List.copyOf(domainEvents);
    domainEvents.clear();
    return events;
}
```

발행은 Application Service가 **저장한 뒤에** 한다.

```java
// PaymentCommandService.finish (강의 코드)
PaymentResult result = paymentGatewayPort.pay(payment.getId(), payment.getAmount());
if (result.approved()) {
    payment.complete(clock.instant());
} else {
    payment.fail(result.failureReason(), clock.instant());
}
paymentRepository.save(payment);         // 1. 저장
publish(payment.pullDomainEvents());     // 2. 발행 (ApplicationEventPublisher)
```

순서가 중요한 이유를 강의 주석이 한 문장으로 설명했다. **"저장이 실패했는데 이벤트만 나가면, 없는 결제에 수강이 승인되는 일이 생긴다."**

시행착오 포인트 하나. `pay()`에는 `publish(payment.pullDomainEvents())`에 "이벤트는 저장 전 객체(payment)가 들고 있다. 저장소는 새 객체를 돌려준다."라는 주석이 붙어 있다. Adapter가 JPA 엔티티를 도메인으로 **새로 만들어** 돌려주기 때문에, `save()`의 반환값에서 이벤트를 꺼내면 빈 리스트다. 도메인 모델과 저장 모델을 분리하면 이런 부분까지 신경 써야 한다.

### 6. 커밋된 뒤에, 다른 스레드에서 반응한다

수강 쪽 리스너는 [Spring Event 수업]({{ site.baseurl }}/2026/12/18/spring-transactional-event-listener-after-commit/)에서 배운 두 어노테이션을 그대로 쓴다.

```java
// enrollment/infrastructure/event/PaymentResultListener.java (강의 코드)
@Async
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
public void on(PaymentCompletedEvent event) {
    log.info("[수강] 결제 완료됨을 받았다 -> 수강 승인하기 (enrollmentId={})", event.enrollmentId());
    enrollmentCommandUseCase.approve(event.enrollmentId());   // 이벤트를 수강의 커맨드로 바꾼다
}
```

| 어노테이션 | 효과 |
|------------|------|
| `@TransactionalEventListener(AFTER_COMMIT)` | 결제 결과가 DB에 **커밋된 뒤에만** 반응한다. 롤백된 결제에는 반응하지 않는다 |
| `@Async` | 다른 스레드의 새 트랜잭션에서 수강을 바꾼다. 수강 쪽이 실패해도 이미 끝난 결제는 그대로다 |

전체 흐름은 이렇다. 결제 시스템(2초)을 기다리는 것도 이벤트로 떼어 내서, 결제하기 요청은 **202 Accepted**로 바로 답한다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant PC as PaymentController
    participant PS as PaymentCommandService
    participant EA as EnrollmentAdapter (ACL)
    participant H as PaymentStartedEventHandler
    participant PG as 결제 시스템 (2초)
    participant L as PaymentResultListener
    participant ES as 수강 관리
    C->>PC: POST /payments
    PC->>PS: pay()
    PS->>EA: getPayableEnrollment()
    EA-->>PS: PayableEnrollment(payable=true)
    PS->>PS: Payment.start() → 저장 → 결제 시작됨 발행
    PC-->>C: 202 Accepted {paymentId}
    Note over H: 커밋 후, lms-async 스레드
    H->>PS: finish()
    PS->>PG: pay(amount)
    PG-->>PS: 승인 / 거절(100만 원 초과)
    PS->>PS: complete() 또는 fail() → 저장 → 발행
    Note over L: 커밋 후, lms-async 스레드
    L->>ES: approve() 또는 reject()
```

결제 실패면 `reject()`가 수강을 거부하고 `coursePort.releaseSeat()`로 잡아 둔 자리도 돌려준다.

### 7. 같은 이벤트가 두 번 오면? 결제 버튼을 두 번 누르면?

비동기 이벤트는 "두 번"을 대비해야 한다. 강의 코드는 두 겹으로 막는다.

| 상황 | 막는 곳 | 방법 |
|------|---------|------|
| 같은 결제 이벤트가 두 번 온다 | 도메인 | `Enrollment.ensureApplied()`: 신청 상태일 때만 승인·거부 |
| 결제 버튼을 2초 안에 두 번 누른다 | DB | `UNIQUE (enrollment_id)` 제약 → `DataIntegrityViolationException` → 409 |

두 번째가 흥미로웠다. 첫 결제가 아직 진행 중이라 수강은 여전히 "신청" 상태다. 그래서 `payable` 검사로는 두 번째 결제를 막을 수 없다. 마지막 방어선은 **DB 제약**이다. 코드의 검사와 DB 제약이 서로 다른 구멍을 막는다.

### 8. 컨텍스트 사이 규칙도 ArchUnit으로

앞 글의 계층 규칙 4개에 더해, 컨텍스트 사이 규칙 6개가 있다.

```java
// ArchitectureTest.java (강의 코드 일부)
@ArchTest
static final ArchRule 수강의_안쪽은_다른_컨텍스트를_모른다 = noClasses()
        .that().resideInAnyPackage("..enrollment.domain..", "..enrollment.application..")
        .should().dependOnClassesThat().resideInAnyPackage("..course..", "..payment..");

@ArchTest
static final ArchRule 수강은_강좌의_공개_UseCase_만_안다 = noClasses()
        .that().resideInAPackage("..enrollment..")
        .should().dependOnClassesThat(resideInAPackage("..course..")
                .and(not(resideInAPackage("..course.application.usecase.."))));

@ArchTest
static final ArchRule 수강은_결제의_이벤트만_안다 = noClasses()
        .that().resideInAPackage("..enrollment..")
        .should().dependOnClassesThat(resideInAPackage("..payment..")
                .and(not(resideInAPackage("..payment.domain.event.."))));
```

| 규칙 | 의미 |
|------|------|
| 강좌는 다른 컨텍스트를 모른다 | 강좌는 가장 독립적 |
| 수강·결제의 안쪽(domain, application)은 다른 컨텍스트를 모른다 | 다른 컨텍스트를 아는 건 바깥의 Adapter뿐 |
| 수강은 강좌의 공개 UseCase만 안다 | 강좌의 도메인·저장소 금지 |
| 수강은 결제의 이벤트만 안다 | 결제의 `Payment`, 서비스 금지 |
| 결제는 수강의 공개 UseCase만 안다 | 수강의 도메인·저장소 금지 |

#### 일부러 깨 보기: 수강 서비스에 CourseRepository를 주입했다

문제 상황에서 본 "쉬운 방법"을 실제로 해 봤다. (강의 폴더는 그대로 두고 복사본의 `EnrollmentCommandService`에 `private final CourseRepository courseRepository;` 한 줄만 추가)

```text
ArchitectureTest > 수강의_안쪽은_다른_컨텍스트를_모른다 FAILED
ArchitectureTest > 수강은_강좌의_공개_UseCase_만_안다 FAILED
10 tests completed, 2 failed

Field <...enrollment.application.service.EnrollmentCommandService.courseRepository>
  has type <com.wanted.lms.course.domain.repository.CourseRepository>
Constructor <...EnrollmentCommandService.<init>(..., com.wanted.lms.course.domain.repository.CourseRepository)>
  has parameter of type <...CourseRepository>
```

필드 한 줄이 **규칙 2개**를 동시에 어겼다. "안쪽이 다른 컨텍스트를 알았다"와 "공개 UseCase가 아닌 것을 알았다"다. 실패 메시지가 어느 클래스의 어느 필드인지까지 짚어 준다.

## 결과 (Result)

### 1. 테스트로 확인한 것 (내 PC, 2026-12-30)

| 실험 | 결과 |
|------|------|
| 원래 코드로 `./gradlew test` (DB 없이) | 19개 모두 통과 (ArchitectureTest 10개 포함) |
| 수강 서비스에 `CourseRepository` 주입 | ArchitectureTest **2개 실패**, 빌드 실패 |
| `Course`에 `@Entity` 추가 (앞 글) | ArchitectureTest **1개 실패**, 빌드 실패 |
| PaymentTest: 결제 시작·완료·실패가 이벤트를 "기록"하는가, 꺼내면 비우는가 | 4개 통과 (Spring 없이) |

### 2. 결제 흐름 (강의 `.http`의 기대 결과)

결제 흐름(`http/payment.http`)은 이번에 내 PC에서 직접 실행하지 못했다. 아래는 강의 자료에 적힌 기대 결과다.

| 시나리오 | 기대 결과 |
|----------|-----------|
| Clean Architecture(9만 원) 결제하기 | 202 → 2초 뒤 결제 `COMPLETED` → 수강 `APPROVED` (이벤트로 이어짐) |
| 승인된 수강을 또 결제 | 409 "신청 상태의 수강만 결제할 수 있습니다." (ACL이 준 `payable=false`) |
| AI 엔지니어 부트캠프(150만 원) 결제 | 202 → 결제 `FAILED` "한도 초과 (100만 원)" → 수강 `REJECTED` |
| 2초 안에 결제 두 번 | 두 번째 409 "이미 처리된 요청입니다." (DB UNIQUE 제약) |
| 없는 수강 결제 | 404 "수강이 없습니다." (수강의 404가 결제를 거쳐 그대로) |

### 3. Before / After

| 항목 | Before (직접 의존) | After (Port · ACL · 이벤트) |
|------|-------------------|----------------------------|
| 수강 → 강좌 | `CourseRepository` 주입 | `CoursePort` → `CourseAdapter` → 강좌의 UseCase |
| 결제 → 수강 조회 | 수강의 `Enrollment`, 상태 enum 사용 | `EnrollmentPort` + ACL 번역 (`payable`) |
| 결제 → 수강 승인 | 결제가 수강 서비스 호출 | `PaymentCompletedEvent` 발행, 수강이 구독 |
| 서버 분리 시 고칠 곳 | 수강·결제의 서비스 전반 | Adapter 클래스만 (HTTP / 메시지 브로커로 교체) |
| DB | 컨텍스트 간 FK | FK 없음, ID를 값으로만 보관 |
| 규칙 유지 | 사람의 기억 | ArchUnit 10개 규칙 |

### 배운 점

- 바운디드 컨텍스트 사이의 경계는 **"무엇을 알아도 되는가"를 정하는 일**이었다. 공개한 문(UseCase)과 공개한 약속(이벤트)만 알고, 나머지는 모른다.
- **ACL은 거창한 게 아니라 번역 한 줄**이었다. `"APPLIED".equals(...)`를 Adapter에 가둔 것만으로 수강의 언어가 결제로 번지지 않는다.
- 이벤트는 결합을 끊어 주지만 **순서(저장 후 발행), 시점(커밋 후), 중복(두 번 와도 안전)**을 함께 설계해야 한다. 지난 Spring Event 수업에서 배운 것들이 여기서 전부 쓰였다.
- MSA는 "나중에 서버를 나누는 것"이 아니라 **지금 경계를 지켜 두는 것**에서 시작한다는 것을 느꼈다. 경계가 지켜져 있으면 서버 분리는 Adapter 교체다.

## 더 학습하면 좋은 개념

- **DDD 전략적 설계 (Context Map: ACL, Published Language, Customer-Supplier)** — 오늘 쓴 ACL과 Published Language는 컨텍스트 관계를 부르는 이름 중 일부다. 관계의 종류를 알면 팀 간 협업 방식까지 설계할 수 있다.
- **Transactional Outbox 패턴** — 지금은 같은 서버라 `@TransactionalEventListener`로 충분하다. 메시지 브로커(Kafka)로 나가면 "DB 커밋과 메시지 발행의 원자성" 문제가 생기고, 이를 푸는 표준 해법이 Outbox다.
- **멱등성(Idempotency)과 Idempotency-Key** — 결제 두 번 누르기를 DB 제약으로 막았다. 실제 PG 연동에서는 요청 단위 멱등키로 같은 결제를 두 번 처리하지 않게 한다.
- **Saga 패턴 (보상 트랜잭션)** — 결제 실패 → 수강 거부 → 자리 돌려주기는 작은 Saga다. 서버가 나뉘면 분산 트랜잭션 대신 이 패턴으로 일관성을 맞춘다.
- **Spring Modulith** — 오늘 ArchUnit으로 직접 쓴 "모듈 경계 검증"과 "모듈 간 이벤트"를 Spring이 공식으로 지원하는 프로젝트. 모놀리스 안에서 경계를 지키는 다음 단계로 보기 좋다.

## 참고 자료

- [Martin Fowler - Bounded Context](https://martinfowler.com/bliki/BoundedContext.html)
- [Microsoft Learn - Anti-corruption Layer pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer)
- [Spring Framework 공식 문서 - Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
- [Spring Framework 공식 문서 - Standard and Custom Events](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events)
- [ArchUnit 공식 문서 - User Guide](https://www.archunit.org/userguide/html/000_Index.html)
- [Spring Modulith 공식 문서](https://docs.spring.io/spring-modulith/reference/)
- [microservices.io - Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
