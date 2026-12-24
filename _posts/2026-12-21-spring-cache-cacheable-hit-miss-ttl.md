---
layout: post
title: "1초 걸리던 강좌 목록 조회가 0.1ms로 - @Cacheable, 캐시 히트/미스, 갱신·파기와 TTL"
date: 2026-12-21 10:00:00 +0900
series: "Spring Cache"
categories: [Spring]
tags: [spring, cache, cacheable, caffeine, ttl]
mermaid: true
module: "Module 4"
---

## 들어가며 (Situation)

`15_Spring-Async-Event`의 마지막 모듈(`module03-cache`)은 **캐시**다. 수업에서 정리하라고 한 주제는 네 가지였다.

1. 캐시를 왜 써야 하는가 - 요구사항 및 설계 관점에서
2. Local 캐시와 분산 캐시 - 어떤 상황에서 선택해야 하는지 서버 관점에서
3. 캐시 Hit / Miss + 캐시 갱신 / 파기 + TTL - 동작 원리, 갱신·파기 시점, TTL 설정 기준
4. Redis 분산 캐시 환경의 장단점

이 글은 1번과 3번을 실습 코드로 정리한다. 2번과 4번은 [다음 글]({{ site.baseurl }}/2026/12/21/spring-local-vs-distributed-cache-redis/)에서 다룬다.

실습 주제는 LMS 이벤트 스토밍 보드의 Read Model **"수강 가능 강좌 목록"**이다. 수강생이 신청할 강좌를 고를 때 보는 정보다.

## 문제 상황 (Task)

### 프로덕트 개발에서 가장 큰 병목은 네트워크 요청이다

수업에서 든 예시는 커뮤니티 사이트의 **인기 게시글 Top 10**이었다.

> 인기 게시글 Top 10은 **전날 기준**으로 조회 수 Top 10을 바탕으로 선정된다.

00:01에 Top 10이 정해지면, 그날 하루 동안 데이터가 **바뀌지 않는다.** 그런데 사용자가 메인 화면을 열 때마다 App이 DB까지 갔다 온다. 최초 호출과 최초 응답 이후 데이터 변경이 없는데 **호출마다 DB를 왕복하는 건 비효율**이다. 캐시라는 공간을 만들어 결과를 담아 두고 거기서 넘겨주면, DB 왕복은 한 번이면 된다.

```mermaid
flowchart LR
    U[사용자] -->|req| B[Backend Server]
    B -->|req| DB[(DB)]
    DB -->|res| B
    B -->|res| U
    B <-->|그 다음부터는| C[캐시 저장소]
```

캐시가 줄여 주는 것은 **HTTP 네트워크 왕복 비용**(서버 ↔ DB)이다.

### 캐시를 적용할 곳은?

| 조건 | 이유 | LMS 예 |
|---|---|---|
| **조회 빈도가 높다** | 많이 읽을수록 아끼는 왕복이 많다 | 수강생은 신청 전에 강좌 목록을 계속 본다 |
| **수정 주기가 길다** | 자주 바뀌면 캐시가 금방 틀린 값이 된다 | 강좌 가격·정원은 가끔 바뀐다 |

강의 코드 주석의 말 그대로, 캐시는 **무작위로 적용하는 게 아니라 시스템 요구사항에 맞춰 대상을 고르는 것**이 중요하다.

실습 DB는 데이터가 몇 건 없어서 조회가 몇 ms에 끝난다. 그래서 실무의 무거운 쿼리(여러 테이블 조인, 집계, 외부 API 호출)를 흉내 내려고 조회 메서드마다 `slowQuery()`로 **1초**를 기다리게 했다.

## 해결 과정 (Action)

### 1. 준비 - 스프링 캐시 추상화 + Caffeine

```groovy
// 강의 코드 - build.gradle
implementation 'org.springframework.boot:spring-boot-starter-cache'   // @Cacheable 등
implementation 'com.github.ben-manes.caffeine:caffeine'               // 로컬 캐시 라이브러리
```

```java
// 강의 코드 - CacheConfig
@Configuration
@EnableCaching                         // 캐시 어노테이션 켜기
public class CacheConfig {
    @Bean
    public Caffeine<Object, Object> caffeine() {
        return Caffeine.newBuilder()
                .maximumSize(100)                          // 최대 100개, 넘으면 오래 안 쓴 것부터 삭제 (SIZE)
                .expireAfterWrite(Duration.ofSeconds(30))  // TTL (EXPIRED)
                .scheduler(Scheduler.systemScheduler())    // 만료 시각에 바로 지운다
                .removalListener((key, value, cause) ->
                        log.info("[캐시 삭제] key={}, cause={}", key, cause));
    }
}
```

스프링 캐시는 **추상화**다. `@Cacheable`은 그대로 두고 저장소만 갈아 끼울 수 있다. 스프링 부트는 클래스패스를 보고 저장소를 고른다.

| 클래스패스 | CacheManager | 만료(TTL) |
|---|---|---|
| Caffeine 있음 | `CaffeineCacheManager` | ✅ |
| 아무것도 없음 | `ConcurrentMapCacheManager` (HashMap 같은 것) | ❌ 없음 |
| Redis 설정 | `RedisCacheManager` | ✅ (다음 글) |

`application.yaml`의 `spring.cache.caffeine.spec`로도 설정할 수 있지만, 값이 지워지는 순간을 로그로 보려면 `removalListener`가 필요해서 자바 코드로 설정했다.

### 2. @Cacheable - 캐시 히트와 미스

```java
// 강의 코드 - CourseService
@Transactional(readOnly = true)
@Cacheable("availableCourses")
public List<CourseDTO> findAvailableCourses() {
    log.info("[DB 조회] 수강 가능 강좌 목록");
    slowQuery();
    return courseRepository.findAvailableCourses().stream().map(CourseDTO::from).toList();
}
```

수업 그림의 순서를 그대로 옮기면 이렇다. (초록 = 최초 요청, 빨강 = 최초 이후 요청)

```mermaid
sequenceDiagram
    participant C as client
    participant P as @Cacheable 프록시
    participant S as 캐시 저장소
    participant M as 코스조회()
    participant DB as db
    Note over C,DB: 최초 요청 - 캐시 미스
    C->>P: 1. GET /courses
    P->>S: 2. 있나?
    S-->>P: 3. 없음 (miss)
    P->>M: 메서드 실행
    M->>DB: 4. SELECT
    DB-->>M: 5. 결과
    P->>S: 6. 저장
    P-->>C: 7. 응답 (~1000ms)
    Note over C,DB: 최초 이후 요청 - 캐시 히트
    C->>P: 1. GET /courses
    P->>S: 2. 있나?
    S-->>P: 3. 있음 (hit)
    P-->>C: 4. 응답 (메서드 실행 안 함, DB 안 감)
```

| 용어 | 뜻 |
|---|---|
| **캐시 미스** | 캐시에 값이 없어 메서드를 실행(DB 조회)하고 결과를 저장 |
| **캐시 히트** | 캐시에 값이 있어 **메서드를 아예 실행하지 않고** 바로 반환 |

**최초 요청 시에는 무조건 miss**가 될 수밖에 없고, 그 이후에는 캐시가 만료되지 않는다면 hit가 된다. 콘솔에 `[DB 조회]` 로그와 SQL이 찍히면 미스, 안 찍히면 히트다.

캐시 이름이 `availableCourses`이고, 파라미터가 없으니 키는 `SimpleKey.EMPTY` 하나뿐이다. 값은 메서드의 반환값(`List<CourseDTO>`)이다.

#### 응답 시간은 왜 컨트롤러에서 재나

캐시 히트면 프록시가 서비스 메서드를 **실행하지 않는다.** 서비스 메서드 안에서 시간을 재면 히트일 때 아무것도 안 찍힌다. 그래서 프록시 바깥(컨트롤러)에서 서비스 호출 전체를 잰다. [@Async 글]({{ site.baseurl }}/2026/12/18/spring-async-thread-pool-completablefuture/)에서 본 것처럼 `@Cacheable`도 **프록시 기반**이라, 같은 클래스 안에서 `this.findAvailableCourses()`로 부르면 캐시가 동작하지 않는다.

### 3. 엔티티 대신 DTO(record)를 캐시한다

```java
// 강의 코드
public record CourseDTO(Long courseId, String title, int price, int capacity, int enrolledCount, Course.Status status) { ... }
```

로컬 캐시는 **객체 참조를 그대로** 보관한다. 엔티티를 캐시하면 누군가 꺼내서 `changePrice()`를 호출하는 순간 **캐시 안의 값까지 바뀐다.** record는 불변이라 여러 요청이 같이 꺼내 써도 안전하다.

### 4. key - 강좌마다 따로 저장 (공간적 지역성)

```java
// 강의 코드
@Transactional(readOnly = true)
@Cacheable(value = "course", key = "#courseId")
public CourseDTO findCourse(Long courseId) { ... }
```

`key = "#courseId"`(SpEL)로 강좌마다 따로 저장된다. 1번 강좌를 조회하면 `course::1`만 캐시되고, 2번을 조회하면 다시 DB에 간다.

왜 목록만이 아니라 **상세까지** 캐시할까? 수업의 "인기 게시글 상세 API" 예시가 답이다. 인기 게시글 Top 10을 본 사용자는 **그다음에 그 글을 누른다**(`/board/1`). 사용자의 요청 흐름을 예측해서, 목록과 함께 쓰일 가능성이 높은 상세 데이터도 캐시해 둔다. 수업에서는 이걸 **공간적 지역성**을 고려한 설계라고 불렀다.

### 5. 가장 중요한 것 - 언제 갱신하고, 언제 파기하나

수업 슬라이드의 질문이다.

> Q1) 캐시 적용하는 건 굉장히 쉽다. 그러면 도대체 뭘 신경 써야 할까?
> A1) 적용 범위 설계
> A2) 캐시 갱신/파기 (최신화)

캐시를 쓸 때 가장 주의할 점은 **DB와의 데이터 정합성**이다. 강좌 가격이 바뀌었는데 캐시에 옛날 가격이 남아 있으면 수강생은 틀린 가격을 본다. 이 프로젝트에서는 **코스 작성자가 데이터를 수정(PATCH, PUT)할 때** 캐시를 갱신·파기한다.

```java
// 강의 코드
@Transactional
@Caching(
        put   = @CachePut(value = "course", key = "#courseId"),                 // 이 강좌 상세는 새 값으로 덮어쓴다
        evict = @CacheEvict(value = "availableCourses", allEntries = true)      // 목록은 통째로 지운다
)
public CourseDTO changePrice(Long courseId, int price) {
    Course course = courseRepository.findById(courseId).orElseThrow();
    course.changePrice(price);
    return CourseDTO.from(course);
}
```

| 어노테이션 | 메서드 실행 | 캐시 동작 | 여기서 쓴 곳 |
|---|---|---|---|
| `@Cacheable` | 캐시에 없을 때만 | 결과 저장 | 조회 |
| **`@CachePut`** | **항상** | 결과로 **덮어쓰기** (갱신) | 수정한 강좌의 상세 |
| **`@CacheEvict`** | 항상 | **삭제** (파기) | 강좌 목록 |
| `@Caching` | - | 여러 개를 한 메서드에 묶음 | |

상세는 갱신(put)하고 목록은 파기(evict)한 이유는 이렇다.

- **상세**: 수정한 메서드가 새 값을 이미 들고 있다. 바로 넣어 두면 다음 조회도 히트다.
- **목록**: 가격이 바뀐 강좌가 목록의 어디에 있는지 찾아 고치기보다, 지우고 다음 조회 때 DB에서 새로 채우는 게 단순하고 안전하다.

```mermaid
flowchart LR
    A[PATCH /courses/1/price] --> B[DB UPDATE]
    B --> C["@CachePut course::1 ← 새 값<br/>(cause=REPLACED)"]
    B --> D["@CacheEvict availableCourses 전체<br/>(cause=EXPLICIT)"]
    C --> E[GET /courses/1 → 히트, 새 가격]
    D --> F[GET /courses → 미스, DB에서 새 가격]
```

### 6. TTL - 캐시를 얼마나 유지할 것인가

**TTL(Time To Live)**은 캐시에 저장된 값이 살아 있는 시간이다.

| 방식 | 만료 기준 | 특징 |
|---|---|---|
| `expireAfterWrite` | **저장한 뒤** N초 | 조회를 아무리 많이 해도 N초 뒤엔 DB를 다시 본다 |
| `expireAfterAccess` | **마지막으로 읽은 뒤** N초 | 계속 읽히는 값은 만료되지 않아 옛날 값이 오래 남을 수 있다 |

TTL은 `@CacheEvict`가 놓친 변경을 막아 주는 **안전망**이다. `.http` 시나리오 9번이 이걸 보여 준다.

> MySQL에서 직접 `UPDATE tbl_course SET price = 99000 WHERE course_id = 2;`
> → 목록을 바로 조회하면 **옛날 가격(150000)**, `cause=EXPIRED`가 찍힌 뒤 조회하면 새 가격

애플리케이션을 거치지 않은 변경은 캐시가 모른다. 이때 틀린 값이 보이는 최대 시간이 곧 TTL이다.

| TTL | 장점 | 단점 |
|---|---|---|
| 짧다 | 옛날 값이 금방 사라진다 | DB 조회가 늘어난다 |
| 길다 | DB 조회가 줄어든다 | DB와 다른 옛날 값이 오래 보인다 |

결국 기준은 **"데이터가 얼마나 자주 바뀌는가"**와 **"옛날 값이 얼마 동안 보여도 괜찮은가"**다. 전날 기준 인기 게시글 Top 10이라면 TTL을 하루 가까이 둬도 되고, 재고 수량이라면 아주 짧게 두거나 캐시하지 않는다.

#### 캐시 폭발 (Cache Stampede)

수업에서 "TTL 매우 중요!!!!"라고 강조한 이유다. 인기 데이터의 캐시가 만료되는 순간, 그때 들어온 요청들이 **모두 미스**가 되어 동시에 DB로 몰린다. 1초짜리 쿼리에 요청 1,000개가 한꺼번에 들어가는 셈이다. 대응 방법은 이런 것들이 있다.

- `@Cacheable(sync = true)`: 같은 키의 미스가 동시에 나면 **한 요청만** 메서드를 실행하고 나머지는 그 결과를 기다린다.
- 여러 키의 TTL에 약간의 무작위 값을 더해 **한꺼번에 만료되지 않게** 한다.
- 만료 전에 미리 새로 고쳐 둔다(Caffeine의 `refreshAfterWrite`).

## 결과 (Result)

`/courses/compare`는 목록 캐시를 비우고 같은 조회를 두 번 실행해 `StopWatch`로 잰다. 실습하면서 IntelliJ HTTP Client에 남은 실제 응답이다.

| 측정 시각 | 캐시 미스 | 캐시 히트 | 감소율 |
|---|---|---|---|
| 10:42:41 | 1007.774 ms | **0.106 ms** | 99.99% (9472배) |
| 10:43:12 | 1009.137 ms | **0.126 ms** | 99.99% (8009배) |
| 11:05:44 | 1015.368 ms | **0.161 ms** | 99.98% (6311배) |

강좌 1번의 가격을 110000으로 수정(PATCH)한 뒤에는 상세(`/courses/1`)와 목록(`/courses`) 모두 `price: 110000`으로 응답했다. `@CachePut`과 `@CacheEvict`가 옛날 값을 남기지 않았다.

미스 쪽 1초는 일부러 넣은 `slowQuery()`라서, 실무에서 이만큼 차이 난다는 뜻은 아니다. 핵심은 **히트일 때 DB 왕복과 메서드 실행이 통째로 사라진다**는 점이다.

### 짚고 갈 점: 주석과 다른 TTL

`CacheConfig`의 주석과 `.http` 시나리오는 모두 **"10초"** 기준인데, 코드는 `Duration.ofSeconds(30)`이다(11:30에 수정됨). 실습 중 TTL을 바꿔 본 것으로 보인다. 시나리오 4번, 9번의 "10초 기다리기"는 지금 코드로는 30초를 기다려야 결과가 같다.

배운 점

- 캐시 적용은 어노테이션 한 줄이다. 어려운 건 **어디에 적용하고(범위), 언제 지우는가(갱신·파기)**다.
- 캐시를 쓰는 순간 **정합성 문제**가 생긴다. `@CacheEvict`로 아는 변경을 지우고, TTL로 모르는 변경의 피해 시간을 제한한다.
- 캐시에는 **불변 DTO**를 넣는다.

## 더 학습하면 좋은 개념

- **캐시 전략 (Cache-Aside, Write-Through, Write-Behind)** — `@Cacheable`은 Cache-Aside(Look-Aside)다. 쓰기 시점에 캐시를 어떻게 다루는지에 따라 정합성과 성능이 달라진다.
- **캐시 교체 정책 (LRU, LFU, W-TinyLFU)** — `maximumSize`를 넘었을 때 무엇을 지울지. Caffeine은 W-TinyLFU를 쓴다.
- **트랜잭션과 캐시 갱신 순서** — `@CachePut`이 커밋 전에 실행되고 커밋이 실패하면 캐시만 새 값이 된다. `TransactionAwareCacheManagerProxy`가 이 문제를 다룬다.
- **시간 지역성 / 공간 지역성** — CPU 캐시에서 나온 개념. "최근에 쓴 것을 또 쓴다", "가까운 것을 같이 쓴다"를 설계에 어떻게 옮기는지.
- **HTTP 캐싱 (Cache-Control, ETag)** — 서버 캐시 앞단에서 브라우저·CDN이 하는 캐시.

## 참고 자료

- [Spring Framework - Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
- [Spring Framework - Declarative Annotation-based Caching](https://docs.spring.io/spring-framework/reference/integration/cache/annotations.html)
- [Spring Boot - Caching](https://docs.spring.io/spring-boot/reference/io/caching.html)
- [Caffeine Wiki - Eviction](https://github.com/ben-manes/caffeine/wiki/Eviction)
- [Caffeine Wiki - Removal](https://github.com/ben-manes/caffeine/wiki/Removal)
