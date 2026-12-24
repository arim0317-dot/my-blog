---
layout: post
title: "구현만 하는 개발자에서 운영하는 개발자로 - Spring Actuator로 서버 안을 들여다보기 (health, metrics, loggers)"
date: 2026-12-22 10:00:00 +0900
series: "Observability"
categories: [Spring]
tags: [spring, actuator, observability, health-check, monitoring]
mermaid: true
module: "Module 4"
---

## 들어가며 (Situation)

16강 `16_Observability`(관측 가능성)의 첫 수업 키워드는 이 문장이었다.

> 구현 위주의 개발자가 아닌 **운영 위주의 개발자**!!

수업에서는 IT 업계를 세 갈래로 나눠 설명했다.

| 구분 | 하는 일 | 예 |
|---|---|---|
| **SI** | 외주 사업을 처리하는 업체 (만들어서 납품) | LG CNS, SK C&C |
| **SM / 솔루션** | 납품한 시스템의 유지보수, 패키지 솔루션 | SI와 맞닿아 있다 |
| **Service** | **자사 서비스** 개발 | 네카라쿠배당토, 스타트업들 |

자사 서비스 회사는 만들고 끝나는 게 아니라, **자기가 만든 서비스를 계속 운영**한다. 서버가 지금 건강한지, 어디가 느린지, 사용자가 무엇을 많이 하는지 알아야 다음 결정을 내릴 수 있다. 그래서 구현만큼 **운영할 수 있게 만드는 것**이 중요하다.

실습은 지난 강의의 LMS를 그대로 가져왔다. 강좌 목록 → 수강 신청(정원 확인) → 결제(`@Async`로 외부 결제 시스템 3초) → 수강 승인 흐름이다. ([비동기 결제 글]({{ site.baseurl }}/2026/12/18/spring-async-payment-retry-scheduled/) 참고)

## 문제 상황 (Task)

서버가 돌고 있을 때 운영자는 이런 질문에 답해야 한다.

- 서버가 **살아 있나?** DB, 외부 결제 시스템은 연결되어 있나?
- 메모리, CPU, 스레드는 **얼마나 쓰고** 있나?
- API가 **몇 번** 불렸고 **얼마나 걸렸나?** 에러는 몇 번 났나?
- 장애가 났을 때 **서버를 껐다 켜지 않고** 로그를 자세히 볼 수 있나?

지금까지의 서버는 콘솔 로그 말고는 안을 볼 방법이 없었다. 과제는 **"서버 밖에서 서버 안을 보는 창"**을 여는 것이다.

## 해결 과정 (Action)

### 1. Actuator 추가

```groovy
// 강의 코드 - build.gradle
implementation 'org.springframework.boot:spring-boot-starter-actuator'
```

의존성 하나로 `/actuator/*` 엔드포인트들이 생긴다. 하지만 **아무거나 열면 안 된다.**

### 2. 보안 설계 - 관리 포트를 분리하고, 필요한 것만 연다

```yaml
# 강의 코드 - application.yaml
management:
  server:
    port: 8081                 # Actuator는 8081에만
  endpoints:
    web:
      exposure:
        include: health, metrics, loggers   # 웹으로 보여 줄 것만
  endpoint:
    health:
      show-details: always     # 사내망 전용 포트라서 세부 정보 공개
```

```mermaid
flowchart LR
    S[수강생 - 인터넷] -->|8080| API[API 포트<br/>/courses, /payments ...]
    O[운영자·모니터링 도구 - 사내망] -->|8081| ACT[관리 포트<br/>/actuator/health, metrics, loggers]
    subgraph App[LMS 서버 프로세스]
      API
      ACT
    end
```

| 설정 | 이유 |
|---|---|
| `management.server.port: 8081` | API 포트(8080)는 인터넷에, 관리 포트는 **사내망에만** 연다. 8080으로 `/actuator/health`를 부르면 404 |
| `exposure.include` | 웹으로는 기본으로 `health`만 열려 있다. `heapdump`(메모리 통째로 덤프), `shutdown`(서버 종료)처럼 위험한 것은 열지 않는다 |
| `show-details: always` | DB, 결제 시스템, 디스크 상태까지 보여 준다. 밖에 열린 포트라면 기본값(`never`)으로 둔다 |

`heapdump`가 열려 있으면 메모리 안의 비밀번호, 토큰까지 밖으로 나갈 수 있다. **관측을 위해 연 창이 공격 통로가 되지 않게** 하는 게 첫 단계다.

### 3. health - 서버는 건강한가?

`GET :8081/actuator/health`는 `status: UP`과 함께 구성 요소(components)별 상태를 보여 준다.

| 컴포넌트 | 확인하는 것 |
|---|---|
| `db` | MySQL 연결 |
| `diskSpace` | 디스크 여유 공간 |
| `livenessState` / `readinessState` | 살아 있는가 / 요청을 받을 준비가 됐는가 |
| `ping` | 응답 자체 |
| **`paymentGateway`** | **우리가 직접 만든 것** - 외부 결제 시스템 |

#### 외부 시스템 상태를 health에 더하기 - HealthIndicator

우리 서버는 혼자 동작하지 않는다. 결제 시스템이 죽으면 서버 프로세스는 멀쩡해도 **결제는 안 된다.** 이걸 health에 드러내려면 `HealthIndicator`를 구현한다.

```java
// 강의 코드 - PaymentGatewayHealthIndicator (빈 이름 → 항목 이름 paymentGateway)
@Component
@RequiredArgsConstructor
public class PaymentGatewayHealthIndicator implements HealthIndicator {

    private final PaymentGateway paymentGateway;   // 외부 결제 시스템이라고 가정

    @Override
    public Health health() {
        return paymentGateway.isFailMode()
                ? Health.down().withDetail("message", "결제 시스템이 결제를 거절하고 있다.").build()
                : Health.up().build();
    }
}
```

```mermaid
sequenceDiagram
    participant M as 모니터링 도구
    participant H as /actuator/health
    participant DB as db
    participant PG as paymentGateway
    M->>H: GET (주기적으로)
    H->>DB: UP?
    H->>PG: UP?
    alt 전부 UP
        H-->>M: 200 {status: UP}
    else 하나라도 DOWN
        H-->>M: 503 {status: DOWN, paymentGateway: DOWN}
        Note over M: 503을 보고 알림 발송
    end
```

**하나라도 DOWN이면 전체가 DOWN**이고 상태 코드가 **503**이 된다. 모니터링 도구나 로드 밸런서는 이 503을 보고 알림을 보내거나 트래픽을 빼낸다. (`.http` 시나리오: 결제 시스템 거절 모드를 켜면 503, 끄면 다시 200)

### 4. metrics - 서버 안의 숫자

`GET :8081/actuator/metrics`를 부르면 **코드를 한 줄도 쓰지 않았는데** 60개쯤의 지표 이름이 나온다. Actuator 안의 **Micrometer**가 JVM, Tomcat, HikariCP 등에서 자동으로 모은다.

| 지표 | 의미 | 어떻게 읽나 |
|---|---|---|
| `jvm.memory.used?tag=area:heap` | 지금 쓰는 힙 메모리 | `jvm.memory.max`로 나누면 사용률. **계속 오르기만 하고 안 내려오면 메모리 누수** 의심 |
| `process.cpu.usage` | 이 서버 프로세스의 CPU (0~1) | 0.05 = 5%. `system.cpu.usage`는 PC 전체 |
| `jvm.threads.live` | 살아 있는 스레드 수 | Tomcat, HikariCP, 관리 포트 스레드 등 |
| `process.uptime` | 켜진 지 몇 초 | **갑자기 작아졌다면 서버가 재시작**한 것 |
| `http.server.requests` | API 요청 수와 응답 시간 | `TOTAL_TIME ÷ COUNT` = 평균, `MAX` = 가장 느린 한 번 |
| `executor.active?tag=name:applicationTaskExecutor` | 일하고 있는 `@Async` 스레드 수 | 결제 직후 1, 3초 뒤 0. 결제가 몰리면 큐(20)가 차고 결국 거절된다 |

`?tag=`로 범위를 좁힐 수 있다. 예를 들어 `http.server.requests?tag=uri:/courses`는 강좌 목록 API만, `?tag=status:500`은 서버 에러만 본다.

#### 숫자가 문제를 드러낸다

`.http` 5번은 정원이 가득 찬 3번 강좌에 수강 신청을 보낸다. 실제 실습 기록에도 이렇게 남았다.

```json
{ "status": 500, "error": "Internal Server Error", "message": "정원이 가득 찼습니다. capacity=2", "path": "/enrollments" }
```

그리고 `http.server.requests?tag=status:500`에 이 요청이 **서버 에러로 세어진다.** 정원 초과는 정상적인 거절인데 500으로 세면, 진짜 장애가 났을 때 서버 오류율 숫자에 섞여서 구분이 안 된다. ([REST API 글]({{ site.baseurl }}/2026/12/15/rest-api-responseentity-status-code/)에서 배운 "실패에도 이유가 있다"가 운영 지표에서도 똑같이 중요하다.) 이건 [다음 글]({{ site.baseurl }}/2026/12/22/spring-custom-metrics-interceptor-aop/)에서 409로 고친다.

### 5. loggers - 재시작 없이 로그 레벨 바꾸기

운영 중 결제가 이상하다. 자세한 로그(DEBUG)를 보고 싶은데, 설정을 바꾸고 서버를 재시작하면 **문제 상황 자체가 사라질 수도** 있다.

```http
### 지금 레벨 확인 → {"effectiveLevel":"INFO"}
GET http://localhost:8081/actuator/loggers/com.wanted.lms.payment

### DEBUG로 바꾸기 → 204
POST http://localhost:8081/actuator/loggers/com.wanted.lms.payment
Content-Type: application/json

{"configuredLevel": "DEBUG"}
```

이후 결제를 하면 그동안 안 보이던 `log.debug("[결제 시스템] 승인 응답 - paymentId=..., approved=...")`가 콘솔에 찍힌다. 원인 조사가 끝나면 `{"configuredLevel": null}`로 **반드시 되돌린다.** DEBUG 로그는 양이 많아서 디스크와 성능을 잡아먹는다.

### 6. 다음 단계 - Prometheus와 Grafana

Actuator는 "지금 이 순간의 숫자"를 보여 준다. 하지만 운영에 필요한 건 **시간에 따른 변화**(어제보다 느려졌나? 언제부터 에러가 늘었나?)다. 수업 그림의 구조가 그 다음 단계다.

```mermaid
flowchart LR
    A["App :8080<br/>actuator 활성화<br/>각종 지표들을 추가"] -->|주기적으로 수집| P[(프로메테우스 서버<br/>시간별로 저장)]
    P -->|조회| G[그라파나 서버<br/>대시보드·그래프·알림]
```

| 구성 요소 | 역할 |
|---|---|
| App (Actuator + Micrometer) | 지표를 만들어 내보낸다 |
| **Prometheus** | 앱의 지표를 주기적으로 **가져가서(pull)** 시간순으로 저장하는 시계열 DB |
| **Grafana** | Prometheus의 데이터를 그래프·대시보드로 보여 주고 알림을 건다 |

강의 설정 파일 주석에도 "module03 histogram_quantile", "module05 알람"이 예고되어 있다. 이번 실습 범위는 Actuator와 커스텀 메트릭까지라, Prometheus·Grafana 연동은 직접 해 보지 않았다.

## 결과 (Result)

| 운영 질문 | Before | After (Actuator) |
|---|---|---|
| 서버가 살아 있나? | 직접 API를 호출해 봐야 앎 | `/health` 200/503, 컴포넌트별 상태 |
| 외부 결제 시스템은? | 결제가 실패해야 앎 | `paymentGateway: DOWN` → 503 |
| 메모리·CPU·스레드? | 알 수 없음 | `jvm.memory.used`, `process.cpu.usage`, `jvm.threads.live` |
| API 요청 수·응답 시간? | 알 수 없음 | `http.server.requests` (COUNT, TOTAL_TIME, MAX) |
| 자세한 로그? | 설정 바꾸고 재시작 | `/loggers`로 **재시작 없이** DEBUG |
| 외부 노출 | - | 관리 포트 8081 분리, 필요한 엔드포인트만 공개 |

배운 점

- 운영 위주의 개발자는 **"내 서버가 지금 어떤 상태인지 숫자로 말할 수 있는"** 개발자다.
- Actuator는 의존성 하나로 많은 걸 주지만, **무엇을, 누구에게 열지**는 개발자가 설계해야 한다.
- 지표는 상태 코드 설계가 틀린 것까지 드러낸다. 정원 초과가 500으로 세어지는 걸 숫자로 확인했다.

## 더 학습하면 좋은 개념

- **관측 가능성의 3요소 (Metrics, Logs, Traces)** — 이번 글은 메트릭과 로그 레벨. 요청 하나가 여러 서비스를 거치는 흐름은 트레이스(분산 추적)로 본다.
- **Liveness / Readiness Probe (Kubernetes)** — `livenessState`, `readinessState`가 실제로 쓰이는 곳. 죽은 서버는 재시작, 준비 안 된 서버는 트래픽 제외.
- **Micrometer** — Actuator 지표 뒤에 있는 "메트릭계의 SLF4J". Prometheus, Datadog 등으로 바꿔 내보낼 수 있다.
- **Prometheus 메트릭 타입 (Counter, Gauge, Histogram)** — 다음 단계에서 쿼리(PromQL)를 쓰려면 꼭 알아야 한다.
- **Actuator 보안 (Spring Security와 함께)** — 포트 분리 외에 인증으로 엔드포인트를 지키는 방법.

## 참고 자료

- [Spring Boot - Actuator: Production-ready Features](https://docs.spring.io/spring-boot/reference/actuator/index.html)
- [Spring Boot - Actuator Endpoints (exposure, health)](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
- [Spring Boot - Monitoring and Management over HTTP (management port)](https://docs.spring.io/spring-boot/reference/actuator/monitoring.html)
- [Spring Boot - Loggers endpoint](https://docs.spring.io/spring-boot/reference/actuator/loggers.html)
- [Micrometer Documentation](https://docs.micrometer.io/micrometer/reference/)
- [Prometheus - Overview](https://prometheus.io/docs/introduction/overview/)
