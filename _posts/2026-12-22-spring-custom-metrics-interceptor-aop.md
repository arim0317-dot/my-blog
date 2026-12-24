---
layout: post
title: "데이터로 결정하기 위한 핵심 비즈니스 지표 - Interceptor, AOP, Micrometer로 커스텀 메트릭 설계하기"
date: 2026-12-22 11:00:00 +0900
series: "Observability"
categories: [Spring]
tags: [spring, micrometer, custom-metrics, aop, interceptor]
mermaid: true
module: "Module 4"
---

## 들어가며 (Situation)

[앞 글]({{ site.baseurl }}/2026/12/22/spring-actuator-health-metrics-loggers/)에서 Actuator로 메모리, CPU, 요청 수 같은 **시스템 지표**가 노출되는 것을 봤다. 오늘의 핵심 키워드 나머지 셋은 그다음 이야기다.

> - 우리 프로젝트의 **핵심 비즈니스 지표 설계** → **데이터 기반의 의사결정을 하기 위해!**
> - AOP, Interceptor 등 **모듈화를 통한 유지보수 가능한 구조 설계**
> - **커스텀 메트릭**들을 통한 핵심 비즈니스 지표 구현 및 적용

실습은 `module02-metrics`다. LMS 도메인 코드는 그대로 두고 `metrics` 패키지를 더해서 지표를 붙인다.

## 문제 상황 (Task)

### 시스템 지표만으로는 부족하다

기본 지표 `http.server.requests`는 "`/payments`가 몇 번, 얼마나 걸렸나"까지 알려 준다. 하지만 서비스를 운영하는 사람이 정말 궁금한 건 이런 것이다.

| 궁금한 것 | 기본 지표로 알 수 있나 |
|---|---|
| **결제 도메인** API가 느려졌나? | ❌ `domain` 태그가 없다 |
| 결제 **성공률**은? | ❌ 결제 실패는 API 오류가 아니다 (202로 성공 응답) |
| 느린 게 우리 코드인가, **외부 결제 시스템**인가? | ❌ |
| 진짜 **서버 오류율**은? | ❌ 정원 초과(정상 거절)까지 500으로 섞여 있다 |

코드 주석의 말을 빌리면, `/courses`, `/courses/{id}`는 LMS의 핵심 API다. 개발자는 이 안에 지표를 심어서 **어떤 강의의 접속률이 좋은지, 선택률이 좋은지**를 보고 싶다. 그래야 "어떤 강좌를 더 만들까", "결제 시스템을 바꿔야 하나" 같은 결정을 감이 아니라 **데이터로** 할 수 있다.

### 그런데 API마다 측정 코드를 넣으면?

처음 떠올린 방법은 컨트롤러 안에서 직접 재는 것이다.

```java
// 예시 코드 - 강의에서 주석으로 남겨 둔 "하지 말아야 할" 방향
@GetMapping("/courses")
public List<Course> courses() {
    Timer.Sample timer = Timer.start(meterRegistry);
    List<Course> result = courseRepository.findAll();
    timer.stop(meterRegistry.timer("lms.api", "api", "GET /courses"));
    return result;
}
```

이걸 모든 API에 복사하면 **측정 코드가 비즈니스 코드를 덮는다.** 강의 코드 주석의 Q&A가 답이다.

> Q) 모든 API마다 시간 지표 수집을 하고 싶으면 어떻게 하면 좋을까?
> A) 모든 API마다 동작하는 로직은 **인터셉터**, 특정 메서드마다 동작하는 로직은 **AOP**를 활용!

## 해결 과정 (Action)

### 1. 어디서, 무엇을 셀 것인가 - 전체 설계

| 어디서 | 메트릭 | 무엇을 | 왜 여기서 |
|---|---|---|---|
| **Interceptor** (모든 API) | `lms.api{domain, api, status}` | API 요청 수와 시간 - 도메인별 | 모든 웹 요청이 지나간다 |
| **AOP** (`*Service` 메서드) | `lms.command{domain, command, exception}` | 보드의 Command(수강 신청하기, 결제하기) 시간 | 웹 요청이 아닌 `@Async` 스레드도 잡는다 |
| **AOP** (`@ExternalSystem`) | `lms.external{system, exception}` | 외부 시스템 호출 시간 | 메서드의 **특징**(느리고 실패할 수 있음)으로 고른다 |
| **RestControllerAdvice** | `lms.api.errors{domain, status, exception}` | 오류 수 → 오류율 | 예외가 상태 코드로 바뀌는 곳 |
| **도메인 코드** (`PaymentService`) | `lms.payment.results{result}` | 결제 완료 / 실패 | "실패"의 의미는 **도메인만** 안다 |

```mermaid
flowchart LR
    R[HTTP 요청] --> I[Interceptor<br/>lms.api]
    I --> C[Controller]
    C --> S[Service<br/>AOP: lms.command]
    S --> G[PaymentGateway<br/>AOP: lms.external]
    G --> D[PaymentService.finish<br/>직접: lms.payment.results]
    C -.예외.-> A[RestControllerAdvice<br/>lms.api.errors]
    I & S & G & D & A --> MR[(MeterRegistry<br/>지표 저장소)]
    MR --> ACT[/actuator/metrics/]
```

`MeterRegistry`는 **메트릭(지표) 저장소**다. 어디서 재든 여기에 남기고, Actuator가 여기서 꺼내 보여 준다.

### 2. Interceptor - 모든 API를 도메인별로

```java
// 강의 코드 - ApiMetricsInterceptor
@Component
@RequiredArgsConstructor
public class ApiMetricsInterceptor implements HandlerInterceptor, WebMvcConfigurer {

    private static final String SAMPLE = "lms.api.sample";
    private final MeterRegistry meterRegistry;

    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(this).excludePathPatterns("/error");   // 자기 자신을 등록
    }

    @Override   // 컨트롤러 실행 전 : 시간 재기 시작
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
        request.setAttribute(SAMPLE, Timer.start(meterRegistry));
        return true;
    }

    @Override   // 응답이 끝난 뒤 : Advice가 정한 상태 코드까지 보고 남긴다
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) {
        if (!(handler instanceof HandlerMethod method)) return;
        Timer timer = Timer.builder("lms.api")
                .tag("domain", StringUtils.unqualify(method.getBeanType().getPackageName()))    // com.wanted.lms.payment → payment
                .tag("api", request.getMethod() + " " + request.getAttribute(HandlerMapping.BEST_MATCHING_PATTERN_ATTRIBUTE))
                .tag("status", String.valueOf(response.getStatus()))
                .register(meterRegistry);
        ((Timer.Sample) request.getAttribute(SAMPLE)).stop(timer);
    }
}
```

설계 포인트 세 가지.

- **`domain` 태그는 패키지 이름에서 뽑는다.** `course`, `enrollment`, `payment` 패키지로 도메인을 나눠 둔 구조가 그대로 지표가 된다.
- **`api` 태그에는 실제 id가 아니라 경로 패턴**(`/payments/{paymentId}`)을 넣는다. `/payments/1`, `/payments/2`… 처럼 id마다 태그 값이 생기면 메트릭 종류가 끝없이 늘어난다(**카디널리티 폭발**).
- `postHandle`이 아니라 **`afterCompletion`**에서 남긴다. 예외가 나서 Advice가 409로 바꾼 최종 상태 코드까지 보고 기록하기 위해서다.

[모듈 2의 인터셉터 글]({{ site.baseurl }}/2026/11/02/spring-mvc-exception-handler-interceptor/)에서 배운 `preHandle`/`afterCompletion`이 여기서 다시 쓰인다.

### 3. AOP - 도메인별(패키지) + 특징별(어노테이션)

Interceptor는 **웹 요청만** 본다. 결제 완료 처리(`PaymentService.finish`)는 `@Async` 스레드에서 돌기 때문에 Interceptor가 못 본다. 메서드 단위로 잡으려면 AOP다.

```java
// 강의 코드 - MetricsAspect
@Aspect
@Component
@RequiredArgsConstructor
public class MetricsAspect {

    private final MeterRegistry meterRegistry;

    // 1. 도메인별 : com.wanted.lms 아래 모든 *Service 클래스의 메서드 = 보드의 Command
    @Around("within(com.wanted.lms..*Service)")
    public Object command(ProceedingJoinPoint joinPoint) throws Throwable {
        String domain = StringUtils.unqualify(joinPoint.getSignature().getDeclaringType().getPackageName());
        return record(joinPoint, "lms.command", "domain", domain, "command", joinPoint.getSignature().getName());
    }

    // 2. 특징별 : @ExternalSystem을 붙인 메서드
    @Around("@annotation(externalSystem)")
    public Object external(ProceedingJoinPoint joinPoint, ExternalSystem externalSystem) throws Throwable {
        return record(joinPoint, "lms.external", "system", externalSystem.value());
    }

    private Object record(ProceedingJoinPoint joinPoint, String name, String... tags) throws Throwable {
        Timer.Sample sample = Timer.start(meterRegistry);
        String exception = "none";
        try {
            return joinPoint.proceed();
        } catch (Throwable e) {
            exception = e.getClass().getSimpleName();   // 예외 이름을 태그로
            throw e;                                     // 예외는 삼키지 않고 다시 던진다
        } finally {
            sample.stop(Timer.builder(name).tags(tags).tags("exception", exception).register(meterRegistry));
        }
    }
}
```

`@ExternalSystem`은 직접 만든 어노테이션이다.

```java
// 강의 코드
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface ExternalSystem {
    String value();   // 외부 시스템 이름 → system 태그
}

// PaymentGateway
@Async
@ExternalSystem("payment-gateway")
public CompletableFuture<Boolean> approve(Long paymentId, int amount) { ... }
```

| 포인트컷 | 고르는 기준 | 장점 |
|---|---|---|
| `within(com.wanted.lms..*Service)` | **위치**(패키지, 클래스 이름) | 새 Service를 만들면 자동으로 측정된다 |
| `@annotation(externalSystem)` | **표시**(어노테이션) | 어느 도메인이든 외부 호출에 붙이기만 하면 같은 이름으로 모인다 |

외부 결제 시스템이 느려지면 `lms.external{system=payment-gateway}`에서 가장 먼저 보인다. "우리 코드가 느린지, 외부 시스템이 느린지"를 숫자로 가를 수 있다. [AOP 글]({{ site.baseurl }}/2026/11/02/spring-aop-logging-performance/)에서 성능 측정을 AOP로 뺐던 것과 같은 아이디어를, 이번엔 로그가 아니라 **메트릭**으로 남긴다.

### 4. RestControllerAdvice - 상태 코드를 바로잡고, 오류를 센다

앞 글에서 정원 초과가 **500**으로 세어지는 문제를 봤다. Advice에서 예외 종류별로 상태 코드를 정하고, 동시에 센다.

```java
// 강의 코드 - ApiExceptionHandler
@ExceptionHandler
public ProblemDetail handle(RuntimeException e, HandlerMethod handler) {
    HttpStatus status = switch (e) {
        case IllegalStateException rejected -> HttpStatus.CONFLICT;     // 정책이 막았다 (정원 확인)
        case NoSuchElementException notFound -> HttpStatus.NOT_FOUND;   // 없는 강좌, 수강, 결제
        default -> HttpStatus.INTERNAL_SERVER_ERROR;                    // 진짜 서버 오류
    };
    String domain = StringUtils.unqualify(handler.getBeanType().getPackageName());
    meterRegistry.counter("lms.api.errors",
            "domain", domain, "status", String.valueOf(status.value()), "exception", e.getClass().getSimpleName()).increment();
    return ProblemDetail.forStatusAndDetail(status, e.getMessage());
}
```

이제 **서버 오류율 = 5xx 수 ÷ 전체 요청 수(`lms.api` COUNT)**가 진짜 장애만 가리킨다. 응답은 RFC 9457 형식의 `ProblemDetail`(`{"detail", "status", "title"}`)로 나간다. `switch`의 타입 패턴 매칭(`case IllegalStateException rejected ->`)은 Java 21 문법이다.

### 5. 도메인 코드 - 결제 결과는 도메인만 안다

결제 시스템이 거절해도 `POST /payments`는 **202(성공)**로 응답한다. 실패는 3초 뒤 `@Async` 스레드에서 정해진다. Interceptor도 Advice도 이 실패를 모른다. "실패"의 의미를 아는 건 도메인 코드뿐이라, 여기서는 AOP가 아니라 **직접** 센다.

```java
// 강의 코드 - PaymentService.finish
meterRegistry.counter("lms.payment.results", "result", approved ? "completed" : "failed").increment();
```

**결제 성공률 = completed ÷ (completed + failed)**. 강의 주석에 따르면 이후 module05 알람의 기준이 된다.

| 메트릭 | 모듈화 가능? | 이유 |
|---|---|---|
| API 시간, Command 시간, 외부 호출 시간 | ✅ Interceptor / AOP | "시간"은 어느 메서드든 같은 방식으로 잰다 |
| 오류 수 | ✅ Advice | 예외 → 상태 코드 변환이 한곳에 모여 있다 |
| **결제 성공/실패** | ❌ 도메인 코드 | `approved`라는 **업무 의미**는 그 코드만 안다 |

### 6. 시행착오 - 실제 실습 기록

IntelliJ HTTP Client에 남은 오늘(12:27~12:29) 기록이다.

**(1) Advice 완성 전 → 후**

| 요청 | 12:27, 12:28 (완성 전) | 12:29 (완성 후) |
|---|---|---|
| 정원 찬 3번 강좌 신청 | **500** "정원이 가득 찼습니다. capacity=2" | **409** Conflict (ProblemDetail) |
| 없는 수강 결제 (`enrollmentId=999`) | **500** "No value present" | **404** Not Found |

같은 예외인데 상태 코드만 제자리를 찾았다.

**(2) 측정된 숫자**

| 조회 | 결과 |
|---|---|
| `lms.api?tag=domain:course` | `GET /courses` 200, COUNT 1, **0.3077초** (서버 시작 후 첫 요청) |
| `lms.api.errors` | COUNT **3**, domain [payment, enrollment], status [404, 409] |
| `lms.command?tag=exception:IllegalStateException` | `enrollment.apply` COUNT 1, 0.0043초 |

**(3) 시나리오대로 안 된 부분 - DB 초기화를 안 했다**

`.http`는 "6번 강좌(자바 기초 (온라인))에 수강 신청 → 결제"로 결제 흐름을 보여 주는데, 실제로는 6번 강좌 신청이 계속 실패했다(500 → Advice 후 404). 응답의 강좌 목록을 보니 강좌가 **5개뿐**이고 1번 강좌 가격이 **110000**이었다. 지난 캐시 실습에서 바꾼 값이 그대로 남아 있던 것이다. `sql/lms-observability-script.sql`(온라인 강좌 5개 추가, 총 10개)을 실행하지 않고 지난 수업 DB를 그대로 썼기 때문이다.

그래서 `lms.api.errors` COUNT가 시나리오의 2가 아니라 **3**(6번 강좌 404가 하나 더)이었고, `lms.external`, `lms.payment.results`(결제가 실제로 일어나야 생기는 지표)는 이번 기록으로 확인하지 못했다. **Counter와 Timer는 처음 셀 때 만들어지므로**, 한 번도 안 일어난 지표는 조회하면 404가 난다.

## 결과 (Result)

| 운영 질문 | Before (기본 지표) | After (커스텀 메트릭) |
|---|---|---|
| 결제 도메인 API가 느린가? | 알 수 없음 | `lms.api?tag=domain:payment` |
| 느린 게 외부 시스템인가? | 알 수 없음 | `lms.external{system=payment-gateway}` |
| `@Async` 결제 완료 처리 시간 | Interceptor가 못 봄 | `lms.command{command=finish}` (AOP) |
| 진짜 서버 오류율 | 정원 초과까지 500에 섞임 | 409/404 분리, `lms.api.errors{status}` |
| 결제 성공률 | 202라서 알 수 없음 | `lms.payment.results{result}` |
| 측정 코드 위치 | (컨트롤러마다 복붙) | `metrics` 패키지 4개 클래스 + 도메인 1줄 |

배운 점

- 지표 설계는 **"무엇을 알고 싶은가(비즈니스 질문)"**에서 시작해 **"어디서 재야 하나"**로 내려온다.
- 공통 관심사는 Interceptor(웹 요청)와 AOP(메서드)로 빼고, **업무 의미가 있는 것만** 도메인 코드에 남긴다. 그래야 도메인 코드가 측정 코드에 묻히지 않는다.
- 태그는 **값의 종류가 유한해야** 한다. id를 태그에 넣으면 안 된다.
- 실습 전에 **DB 초기화 스크립트부터**. 데이터가 다르면 지표도 다르게 나온다.

## 더 학습하면 좋은 개념

- **RED / USE 방법론** — 서비스는 Rate·Errors·Duration, 자원은 Utilization·Saturation·Errors. 무엇을 잴지 정하는 표준 틀.
- **SLI / SLO / 에러 버짓** — "결제 성공률 99.9%" 같은 목표를 정하고, 그 목표로 알람과 배포 속도를 정하는 방법.
- **Micrometer Observation API (`@Observed`)** — 메트릭과 트레이스를 한 번에 남기는 Spring Boot 3+ 방식. 직접 만든 AOP와 비교해 보면 좋다.
- **Histogram과 백분위(p95, p99)** — 평균은 느린 소수를 숨긴다. 강의 설정의 `percentiles-histogram`이 이걸 위한 것.
- **메트릭 카디널리티** — 태그 조합 수가 왜 Prometheus 메모리를 터뜨리는지.

## 참고 자료

- [Spring Boot - Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
- [Micrometer - Concepts (Counters, Timers, Tags)](https://docs.micrometer.io/micrometer/reference/concepts.html)
- [Spring Framework - Interception (HandlerInterceptor)](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet/handlermapping-interceptor.html)
- [Spring Framework - Declaring an Aspect (@AspectJ)](https://docs.spring.io/spring-framework/reference/core/aop/ataspectj.html)
- [Spring Framework - Error Responses (ProblemDetail)](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html)
- [RFC 9457 - Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457.html)
