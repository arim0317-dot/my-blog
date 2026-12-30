---
layout: post
title: "@Entity를 붙였더니 테스트가 깨졌다 - 클린 아키텍처와 Port/Adapter로 의존 방향 지키기"
date: 2026-12-30 10:00:00 +0900
series: "Architecture"
categories: [Spring]
tags: [clean-architecture, hexagonal, port-adapter, archunit, spring]
mermaid: true
module: "Module 4"
---

## 들어가며 (Situation)

부트캠프 `17_Architecture` 강의(`lms-architecture` 프로젝트)를 정리한 첫 번째 글이다. 지금까지 만든 LMS(강좌, 수강 신청, 결제)를 **같은 기능 그대로** 다시 짰다. 기능은 바뀌지 않는데 패키지 구조와 의존 방향이 완전히 달라진다.

지금까지 내가 짠 Spring 코드는 대부분 이런 모양이었다.

```mermaid
flowchart LR
    C[Controller] --> S[Service] --> R["Repository<br/>(JpaRepository)"] --> E["@Entity 클래스"]
    S --> E
    C --> E
```

`@Entity` 클래스 하나가 DB 테이블이면서, 비즈니스 규칙을 담는 객체이면서, 때로는 API 응답이기도 했다. 이번 강의는 이 구조가 왜 문제인지, 그리고 **"의존은 안쪽으로만"**이라는 규칙을 어떻게 코드와 테스트로 지키는지를 다뤘다.

## 문제 상황 (Task)

기존 구조로 개발하다 보면 이런 일이 생긴다.

| 상황 | 기존 구조에서 생기는 일 |
|------|------------------------|
| 컬럼 이름이 바뀐다 | `@Entity`를 쓰는 Service, Controller까지 같이 고친다 |
| "정원이 차면 신청을 막는다" 규칙을 테스트하고 싶다 | DB와 Spring 컨텍스트를 띄워야 한다 (`@SpringBootTest`) |
| 결제사를 토스에서 다른 회사로 바꾼다 | 결제 Service 안의 HTTP 호출 코드를 뜯어고친다 |
| 강좌 기능을 다른 서버로 떼어 낸다 | 강좌 Repository를 주입받던 수강·결제 코드가 모두 깨진다 |

공통점은 **비즈니스 규칙(가장 중요한 것)이 바깥 세부사항(DB, 프레임워크, 외부 API)에 묶여 있다**는 것이다. 바깥이 흔들리면 규칙도 같이 흔들린다.

그래서 이번 과제는 두 가지다.

1. 비즈니스 규칙을 담은 도메인을 **Spring과 JPA 없이도 돌아가는 순수 Java**로 만든다.
2. 그 규칙을 사람의 기억이 아니라 **테스트로 강제**한다.

## 해결 과정 (Action)

### 1. 패키지를 계층으로 나눈다: 의존은 안쪽으로만

강의 프로젝트의 수강(enrollment) 패키지 구조다.

```text
enrollment/
├── domain/            ← 가장 안쪽: 비즈니스 규칙 (순수 Java)
│   ├── model/         Enrollment, EnrollmentStatus
│   └── repository/    EnrollmentRepository (인터페이스 = Port)
├── application/       ← 유스케이스 흐름 조립
│   ├── usecase/       EnrollmentCommandUseCase (들어오는 Port)
│   ├── port/          CoursePort (나가는 Port)
│   ├── command/       ApplyEnrollmentCommand
│   └── service/       EnrollmentCommandService (구현)
├── infrastructure/    ← 바깥: 세부사항 (JPA, 다른 컨텍스트 호출, 이벤트)
│   ├── persistence/   EnrollmentJpaEntity, EnrollmentRepositoryAdapter
│   ├── adapter/       CourseAdapter
│   └── event/         PaymentResultListener
└── presentation/      ← 바깥: HTTP
    └── EnrollmentController
```

```mermaid
flowchart TB
    subgraph OUT["바깥 (세부사항)"]
        P["presentation<br/>Controller"]
        I["infrastructure<br/>JPA · 외부 호출 · 이벤트"]
    end
    subgraph APP["application"]
        U["UseCase · Port · Service"]
    end
    subgraph DOM["domain (가장 안쪽)"]
        D["Model · Repository 인터페이스"]
    end
    P --> U
    I --> U
    I --> D
    U --> D
```

화살표는 모두 **안쪽을 향한다.** domain은 application을, application은 infrastructure를 모른다. 바깥은 안쪽을 알아도 된다. 강의 코드 주석의 표현대로 "바깥(infrastructure)이 안쪽(domain)의 `EnrollmentStatus`를 아는 것은 괜찮다. 의존은 안쪽으로 향한다."

| 계층 | 아는 것 | 모르는 것 |
|------|---------|-----------|
| domain | 자기 자신, `java.*` | Spring, JPA, HTTP, 다른 계층 |
| application | domain, Port 인터페이스 | JPA, Controller, Adapter 구현 |
| infrastructure | domain, application | (바깥이라 제약 적음) |
| presentation | UseCase, Command/View | 도메인 모델, Repository, JPA |

### 2. 도메인은 순수 Java: Enrollment에는 @Entity가 없다

가장 놀라웠던 점이다. 수강 도메인 모델에는 어노테이션이 하나도 없다.

```java
// enrollment/domain/model/Enrollment.java (강의 코드 일부)
public class Enrollment {

    private final Long id;
    private final Long courseId;
    private final Long studentId;   // 수강생은 ID 만. 이름 · 이메일은 계정 컨텍스트가 안다.
    private EnrollmentStatus status;
    private final Instant appliedAt;

    /* 수강생 : 수강 신청하기 -> 수강 신청됨 */
    public static Enrollment apply(Long courseId, Long studentId, Instant appliedAt) {
        return new Enrollment(null, courseId, studentId, EnrollmentStatus.APPLIED, appliedAt);
    }

    /* 결제 완료됨에 반응 -> 수강 승인됨 */
    public void approve() {
        ensureApplied();
        this.status = EnrollmentStatus.APPROVED;
    }

    /* 신청 상태일 때만 승인 · 거부할 수 있다. 같은 결제 이벤트가 두 번 와도 두 번 바뀌지 않는다. */
    private void ensureApplied() {
        if (status != EnrollmentStatus.APPLIED) {
            throw new DomainRuleViolationException("신청 상태의 수강만 승인 · 거부할 수 있습니다. (지금 : " + status.label() + ")");
        }
    }
}
```

setter가 없고, 상태는 `approve()`, `reject()` 같은 **의미 있는 메서드로만** 바뀐다. 규칙("신청 상태일 때만")이 객체 안에 있어서 어디서 불러도 지켜진다.

#### 시각도 밖에서 받는다: Clock

`Instant.now()`를 도메인이 직접 부르지 않는다는 점도 새로웠다. 강의 코드는 `Clock`을 빈으로 등록하고 Application Service가 시각을 구해 넘긴다.

```java
// global/infrastructure/ClockConfig.java (강의 코드)
@Bean
public Clock clock() {
    return Clock.systemDefaultZone();   // 테스트에서는 Clock.fixed(...) 로 바꿔 끼운다
}
```

"지금 몇 시인가"도 DB처럼 **바깥 세부사항**이라는 관점이다. 덕분에 도메인 테스트에서 시각을 `Instant.parse("2026-12-28T01:00:00Z")`로 고정할 수 있다.

### 3. 저장은 바깥에서: 도메인 모델과 JPA 엔티티를 분리한다

그럼 DB 저장은 누가 하나? `infrastructure`에 **저장 전용 모델**을 따로 둔다.

```java
// enrollment/infrastructure/persistence/EnrollmentJpaEntity.java (강의 코드 일부)
@Entity
@Table(name = "arch_enrollment")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
class EnrollmentJpaEntity {   // public 이 아니다. 패키지 밖에서는 보이지도 않는다.
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    @Column(name = "enrollment_id")
    private Long id;
    private Long courseId;
    private Long studentId;
    @Enumerated(EnumType.STRING)
    private EnrollmentStatus status;
    private Instant appliedAt;
}
```

둘을 바꾸는 곳은 **Adapter 하나뿐**이다.

```java
// enrollment/infrastructure/persistence/EnrollmentRepositoryAdapter.java (강의 코드 일부)
@Repository
@RequiredArgsConstructor
class EnrollmentRepositoryAdapter implements EnrollmentRepository {   // 도메인의 Port 를 구현

    private final SpringDataEnrollmentRepository repository;          // Spring Data JPA

    @Override
    public Optional<Enrollment> findById(Long enrollmentId) {
        return repository.findById(enrollmentId).map(this::toDomain);
    }

    /* 저장 모델 -> 도메인 모델. 위쪽 계층에는 JPA 엔티티가 새어 나가지 않는다. */
    private Enrollment toDomain(EnrollmentJpaEntity entity) {
        return Enrollment.restore(entity.getId(), entity.getCourseId(), entity.getStudentId(),
                entity.getStatus(), entity.getAppliedAt());
    }
}
```

여기서 **의존성 역전(DIP)**이 일어난다. `EnrollmentRepository` 인터페이스는 **domain에** 있고, 구현은 **infrastructure에** 있다. 원래라면 "서비스 → JPA"로 향하던 의존이 "JPA 어댑터 → 도메인 인터페이스"로 뒤집힌다.

```mermaid
flowchart LR
    SVC["EnrollmentCommandService<br/>(application)"] -->|사용| PORT["EnrollmentRepository<br/>(domain, 인터페이스)"]
    ADP["EnrollmentRepositoryAdapter<br/>(infrastructure)"] -.->|구현| PORT
    ADP --> JPA["SpringDataEnrollmentRepository<br/>+ EnrollmentJpaEntity"]
    JPA --> DB[("MySQL")]
```

솔직히 처음엔 "클래스가 두 배로 늘었다"는 생각이 먼저 들었다. `Enrollment`와 `EnrollmentJpaEntity`, 거의 같은 필드를 두 번 쓴다. 대가가 분명히 있다. 대신 얻는 것은 **테이블이 바뀌어도 도메인 코드는 한 줄도 안 바뀐다**는 것이다.

### 4. Port와 Adapter: 헥사고날 아키텍처

강의에서 쓰는 용어를 정리하면 이렇다.

| 용어 | 뜻 | 이 프로젝트의 예 |
|------|-----|-----------------|
| 들어오는 Port (UseCase) | 밖에서 우리를 부르는 문 | `EnrollmentCommandUseCase` |
| 들어오는 Adapter | 바깥의 말을 UseCase 호출로 바꾼다 | `EnrollmentController` (HTTP), `PaymentResultListener` (이벤트) |
| 나가는 Port | 우리가 밖에 바라는 것 | `EnrollmentRepository`, `CoursePort`, `PaymentGatewayPort` |
| 나가는 Adapter | 나가는 Port를 실제 기술로 구현 | `EnrollmentRepositoryAdapter` (JPA), `FakePaymentGatewayAdapter` (PG) |

```mermaid
flowchart LR
    HTTP(("HTTP")) --> CTRL["EnrollmentController"]
    EVT(("결제 이벤트")) --> LSN["PaymentResultListener"]
    CTRL --> UC
    LSN --> UC
    subgraph CORE["애플리케이션 + 도메인"]
        UC["EnrollmentCommandUseCase"] --> SVC["EnrollmentCommandService"]
        SVC --> DOMAIN["Enrollment"]
        SVC --> RP["EnrollmentRepository"]
        SVC --> CP["CoursePort"]
    end
    RP -.-> RA["EnrollmentRepositoryAdapter"] --> DB[("MySQL")]
    CP -.-> CA["CourseAdapter"] --> COURSE["강좌 컨텍스트"]
```

인상 깊었던 점은 **Controller와 이벤트 리스너가 같은 종류**라는 것이다. Controller는 "HTTP 요청"을, 리스너는 "이벤트"를 UseCase 호출로 바꾼다. 둘 다 들어오는 Adapter라서 둘 다 `infrastructure`/`presentation`에 있다.

Controller는 UseCase 인터페이스만 안다.

```java
// enrollment/presentation/EnrollmentController.java (강의 코드 일부)
@RestController
@RequiredArgsConstructor
public class EnrollmentController {

    private final EnrollmentCommandUseCase enrollmentCommandUseCase;   // 구현(Service)이 아니라 인터페이스

    @PostMapping("/enrollments")
    @ResponseStatus(HttpStatus.CREATED)
    public ApplyEnrollmentResponse apply(@Valid @RequestBody ApplyEnrollmentRequest request) {
        Long enrollmentId = enrollmentCommandUseCase.apply(request.toCommand());   // Request -> Command
        return new ApplyEnrollmentResponse(enrollmentId);
    }
}
```

`Request`(HTTP의 말)와 `Command`(유스케이스의 말)도 나뉘어 있다. `@NotNull` 같은 입력 검증은 Request에서 끝나서, 값이 빠진 요청은 서비스와 도메인까지 가지 않는다(400).

### 5. 예외도 번역한다: 도메인은 HTTP를 모른다

도메인은 "정원이 찼다"는 사실만 알린다. 그게 409인지는 바깥이 정한다.

```java
// global/presentation/ApiExceptionHandler.java (강의 코드 일부)
@ExceptionHandler
public ProblemDetail handle(DomainRuleViolationException e) {   // 규칙에 막힌 정상적인 거절
    return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, e.getMessage());
}

@ExceptionHandler
public ProblemDetail handle(NoSuchElementException e) {          // 없는 강좌, 없는 수강
    return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
}
```

| 도메인 예외 | HTTP | 예 |
|-------------|------|-----|
| `DomainRuleViolationException` | 409 Conflict | 정원이 찼습니다 |
| `NoSuchElementException` | 404 Not Found | 강좌가 없습니다 |
| Bean Validation 실패 | 400 Bad Request | courseId 누락 |

### 6. 규칙을 테스트로 강제한다: ArchUnit

여기까지는 "다들 조심하자"로 끝날 수 있다. 하지만 팀원이 급하게 `Enrollment`에 `@Entity`를 붙이면? 강의는 **ArchUnit**으로 아키텍처 규칙 자체를 테스트로 만들었다.

```groovy
// build.gradle (강의 코드)
testImplementation 'com.tngtech.archunit:archunit-junit5:1.3.0'
```

```java
// ArchitectureTest.java (강의 코드 일부) - DB 와 Spring 없이 돈다
@AnalyzeClasses(packages = "com.wanted.lms", importOptions = ImportOption.DoNotIncludeTests.class)
class ArchitectureTest {

    @ArchTest
    static final ArchRule 도메인은_바깥_계층을_모른다 = noClasses()
            .that().resideInAPackage("..domain..")
            .should().dependOnClassesThat().resideInAnyPackage("..application..", "..infrastructure..", "..presentation..");

    @ArchTest
    static final ArchRule 도메인은_Spring_과_JPA_를_모른다 = noClasses()
            .that().resideInAPackage("..domain..")
            .should().dependOnClassesThat().resideInAnyPackage("org.springframework..", "jakarta.persistence..");

    @ArchTest
    static final ArchRule 애플리케이션은_어댑터와_JPA_를_모른다 = noClasses()
            .that().resideInAPackage("..application..")
            .should().dependOnClassesThat().resideInAnyPackage("..infrastructure..", "..presentation..", "jakarta.persistence..");

    @ArchTest
    static final ArchRule 컨트롤러는_도메인_모델과_저장소를_모른다 = noClasses()
            .that().resideInAPackage("..presentation..")
            .should().dependOnClassesThat().resideInAnyPackage("..domain.model..", "..domain.repository..", "..infrastructure..");
    // ... 컨텍스트 사이 규칙 6개는 다음 글에서
}
```

테스트 이름이 한글 문장이라 실패하면 **어떤 규칙을 어겼는지** 바로 읽힌다.

#### 일부러 깨 보기: Course에 @Entity를 붙였다

강의 코드 주석에 "일부러 깨 보기"가 적혀 있어서 직접 해 봤다. (강의 폴더는 그대로 두고, 복사본에서 `Course`에 `@jakarta.persistence.Entity` 한 줄만 붙였다.)

```text
ArchitectureTest > 도메인은_Spring_과_JPA_를_모른다 FAILED
10 tests completed, 1 failed

Class <com.wanted.lms.course.domain.model.Course> is annotated with <jakarta.persistence.Entity> in (Course.java:0)
```

어노테이션 한 줄에 **빌드가 실패한다.** 코드 리뷰에서 사람이 놓쳐도 CI가 막는다. "규칙을 문서가 아니라 테스트로 남긴다"는 말이 이런 뜻이었다.

### 7. 도메인 테스트는 Spring 없이

도메인이 순수 Java라서 테스트도 아주 단순하다. `@SpringBootTest`도, DB도 없다.

```java
// EnrollmentTest.java (강의 코드)
class EnrollmentTest {

    private static final Instant NOW = Instant.parse("2026-12-28T01:00:00Z");   // Clock 덕분에 시각 고정

    @Test
    void 같은_결제_이벤트가_두_번_와도_두_번_바뀌지_않는다() {
        Enrollment enrollment = Enrollment.apply(2L, 1L, NOW);
        enrollment.reject();

        assertThatThrownBy(enrollment::reject).isInstanceOf(DomainRuleViolationException.class);
        assertThatThrownBy(enrollment::approve).isInstanceOf(DomainRuleViolationException.class);
        assertThat(enrollment.getStatus()).isEqualTo(EnrollmentStatus.REJECTED);
    }
}
```

## 결과 (Result)

### 1. 테스트 실행 결과 (내 PC, 2026-12-30)

`./gradlew test`를 직접 돌린 결과다. **MySQL을 켜지 않은 상태**에서 모두 통과했다.

| 테스트 | 개수 | 결과 | 시간 |
|--------|------|------|------|
| ArchitectureTest (계층 4 + 컨텍스트 6) | 10 | 통과 | 4.133s |
| CourseTest | 3 | 통과 | 0.273s |
| EnrollmentTest | 2 | 통과 | 0.026s |
| PaymentTest | 4 | 통과 | 0.066s |
| **합계** | **19** | **실패 0** | |

도메인 테스트 9개를 모두 합쳐도 0.4초가 안 걸린다. `@SpringBootTest`로 컨텍스트를 띄우던 테스트와 비교하면, 규칙을 바꾸고 바로 확인하는 속도가 전혀 다르다.

### 2. 정원 확인 실습 (2026-12-28, IntelliJ HTTP Client 기록)

정원 2명인 "JPA 실전"(courseId 2)에 수강 신청을 4번 보냈다.

| 순서 | 요청 | 응답 |
|------|------|------|
| 1 | 수강생 2 → 강좌 2 | **201** `{"enrollmentId": 1}` |
| 2 | 수강생 1 → 강좌 2 | **201** `{"enrollmentId": 2}` |
| 3 | 수강생 2 → 강좌 2 | **409** `"정원이 찼습니다. (정원 2명)"` |
| 4 | 수강생 3 → 강좌 2 | **409** `"정원이 찼습니다. (정원 2명)"` |

`Course.reserveSeat()`의 규칙이 도메인에서 예외를 던지고, `ApiExceptionHandler`가 409 `ProblemDetail`로 번역했다. 규칙과 HTTP가 서로를 모른 채 이어졌다.

### 3. Before / After

| 항목 | Before (기존 구조) | After (클린 아키텍처) |
|------|-------------------|----------------------|
| 도메인 모델 | `@Entity` 클래스 = 테이블 | 순수 Java (`Enrollment`) + 저장 모델 분리 |
| 규칙 테스트 | DB · Spring 필요 | 순수 JUnit, 0.4초 |
| 계층 규칙 | 코드 리뷰에서 사람이 확인 | ArchUnit이 빌드에서 막음 |
| 결제사 교체 | 서비스 수정 | `PaymentGatewayPort`의 새 Adapter만 추가 |
| 대가 | 클래스 적음 | 클래스 수 증가 (모델 · 엔티티 · 어댑터 · 포트) |

### 배운 점

- **"의존은 안쪽으로만"** 하나만 기억하면 나머지 구조가 따라 나온다. 인터페이스를 안쪽에 두고 구현을 바깥에 두면 의존이 뒤집힌다(DIP).
- `Instant.now()`, `@Entity`, HTTP 상태 코드처럼 **당연하게 도메인에 넣던 것들이 사실 바깥 세부사항**이었다.
- 구조를 바꾸는 것보다 **유지하는 것**이 어렵다. ArchUnit은 그 일을 사람 대신 해 준다.
- 모든 프로젝트에 이 구조가 필요한 것은 아니라고 느꼈다. CRUD 위주의 작은 프로젝트에서는 클래스가 늘어나는 비용이 더 클 수 있다. 규칙이 복잡하고 오래 갈 서비스일수록 값어치가 있다.

다음 글에서는 강좌·수강·결제라는 **서로 다른 컨텍스트끼리** 어떻게 만나는지(Port/ACL, 도메인 이벤트)를 정리한다.

## 더 학습하면 좋은 개념

- **SOLID의 DIP(의존성 역전 원칙)** — Repository 인터페이스를 도메인에 두는 이유의 뿌리. 고수준 정책이 저수준 세부사항에 의존하지 않게 하는 원칙이다.
- **헥사고날 아키텍처(Ports and Adapters)** — Alistair Cockburn이 제안한 원래 개념. "왜 육각형인가"보다 "애플리케이션을 바깥과 대칭으로 격리한다"는 핵심을 이해하면 Controller와 리스너가 같은 종류인 이유가 보인다.
- **DDD 전술 패턴 (애그리거트, 값 객체, 리포지토리)** — `Enrollment`가 애그리거트 루트이고 상태는 메서드로만 바뀌는 설계의 바탕이다.
- **ArchUnit 고급 규칙 (layeredArchitecture, onionArchitecture)** — 오늘처럼 규칙을 하나씩 쓰지 않고 계층 구조를 한 번에 선언하는 API가 있다.
- **JPA 엔티티와 도메인 모델 분리의 트레이드오프** — 변경 감지(dirty checking), 지연 로딩 같은 JPA 장점을 일부 포기하게 된다. 언제 분리하고 언제 합칠지 판단 기준을 세워 두면 좋다.

## 참고 자료

- [ArchUnit 공식 문서 - User Guide](https://www.archunit.org/userguide/html/000_Index.html)
- [Alistair Cockburn - Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)
- [Robert C. Martin - The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Spring Framework 공식 문서 - Error Responses (ProblemDetail)](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html)
- [Java SE 21 API - java.time.Clock](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/Clock.html)
- [Spring Data JPA 공식 문서](https://docs.spring.io/spring-data/jpa/reference/)
