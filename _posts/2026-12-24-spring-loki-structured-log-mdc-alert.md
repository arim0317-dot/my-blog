---
layout: post
title: "\"안녕\"을 검색하면 \"안녕하세요\"도 나온다 - Loki 구조화 로그, MDC, Grafana 알람으로 로그를 데이터로 쓰기"
date: 2026-12-24 13:00:00 +0900
series: "Observability"
categories: [Spring]
tags: [loki, logback, mdc, grafana-alert, observability]
mermaid: true
module: "Module 4"
---

## 들어가며 (Situation)

Observability 강의 마지막 모듈(`module04-loki-alert`)을 정리한 글이다. [어제는 Prometheus·Grafana·k6로 메트릭을 시간 축에 쌓고 부하 테스트를 했다]({{ site.baseurl }}/2026/12/23/prometheus-grafana-k6-load-test-slo/). 메트릭은 **"어떤 문제가 얼마나"** 생겼는지 알려 준다. 하지만 "결제 성공률이 떨어졌다"는 것만으로는 **어느 결제가, 왜, 누구에게** 실패했는지 알 수 없다. 오늘은 그 빈칸을 **로그**로 채웠다.

수업에서 정리한 세 도구의 역할은 이렇다.

| 도구 | 역할 | 답하는 질문 |
|------|------|-------------|
| Prometheus | 메트릭 수집 및 저장 | 어떤 문제가 **얼마나** 발생했나 |
| **Loki** | **로그 수집 및 저장** | 구체적으로 **무슨 일이** 발생했나 |
| Grafana | 메트릭과 로그를 시각적으로 확인 + 알람 | 한 화면에서 보고, 사람에게 알린다 |

Spring 백엔드가 내보내는 데이터는 세 갈래로 나뉜다.

```mermaid
flowchart LR
    APP["Spring Backend"] -->|비즈니스 로직의 결과물 Data| DB[("MySQL")]
    APP -->|애플리케이션 지표 Metric| PROM["Prometheus"]
    APP -->|애플리케이션 로그 Log| LOKI["Loki"]
    PROM --> GRAF["Grafana<br/>대시보드 · 알람"]
    LOKI --> GRAF
    GRAF -->|알람| SLACK["Slack"]
```

이 글을 쓰는 동안 내 PC의 Prometheus(9090)와 Loki(3100)에 실습 데이터(2026-12-24 11:41 ~ 12:58)가 남아 있어서, **결과 섹션의 숫자는 모두 이 두 서버에 직접 질의해서 얻은 값**이다.

## 문제 상황 (Task)

### 1. 지금까지 로그는 "콘솔을 읽는 행위"였다

API 에러가 나면 지금까지는 이렇게 했다.

- **S)** API 에러 발생?
- **A)** 콘솔창 확인 → 에러 메시지 읽기 → 메시지를 통해서 오류의 원인 파악

`log.info("[Service] 호출됨. 전달 받는 매개변수 : " + a)`처럼 문자열을 이어 붙여 남겼다. 서버 한 대, 요청 몇 개일 때는 괜찮다. 하지만 이 로그를 모아서 **검색**하려는 순간 문제가 생긴다.

### 2. 문자열 로그는 정확히 걸러지지 않는다

강사님이 든 예시다. 로그를 DB 테이블처럼 쌓았다고 하자.

| 로그번호 | 로그내용 |
|----------|----------|
| 1 | 서비스 호출됨 매개변수 : 안녕 |
| 2 | 서비스 호출됨 매개변수 : 안녕 |
| 3 | 서비스 호출됨 매개변수 : 안녕하세요 |

"매개변수가 `안녕`인 로그"를 찾으려고 `안녕`을 검색하면 **3번(`안녕하세요`)도 함께 걸린다.** 값이 문장 속에 섞여 있어서 "매개변수라는 칸의 값이 정확히 `안녕`"이라는 조건을 걸 수 없다. 강좌 ID, 금액처럼 **세고 더해야 하는 값**은 더 심각하다.

### 3. 요청 하나에 로그가 여러 줄 생긴다

결제 요청 하나에는 "결제 시작됨 → 결제 시스템 승인 요청 → 결제 완료됨"처럼 로그가 3줄 생긴다. 게다가 뒤의 두 줄은 `@Async` 스레드에서 찍힌다. 동시 사용자가 5명만 되어도 콘솔에는 남의 로그가 뒤섞인다. **"이 요청의 로그만"** 모을 방법이 필요했다.

### 4. 사람이 대시보드를 계속 볼 수는 없다

어제 대시보드를 만들었지만, 장애는 아무도 대시보드를 보지 않을 때 난다. **문제가 생기면 사람에게 먼저 알려 주는** 장치가 필요했다.

## 해결 과정 (Action)

### 1. 로그 설계의 세 가지: 레벨, key, 필터링

강의 코드(`logback-spring.xml`) 맨 위에 적힌 문장이 오늘의 핵심이었다.

> 로그는 쌓는 것보다 다시 찾는 것이 일이다. 찾을 수 있게 세 가지를 정하고 쓴다.

| 설계 | 정하는 것 | 잘못 정하면 |
|------|-----------|-------------|
| ① 레벨 = 중요도 | 누가 움직여야 하나 | 결제 실패를 ERROR로 쓰면 결제사가 거절할 때마다 알람이 울린다 |
| ② key = 거르고 세는 이름 | 값은 문장 속이 아니라 필드로 | courseId를 문장에만 쓰면 강좌별로 셀 수 없다 |
| ③ 필터링 = 라벨로 좁히고 필드로 거른다 | 무엇을 라벨로 둘지 | paymentId를 라벨로 쓰면 Loki가 버티지 못한다 |

"로그 구조를 짜는 게 중요하다"는 말이 이 표 하나로 정리된다.

### 2. 레벨: 로그는 중요도에 따라 나뉜다

슬라이드에는 순서 없이 적혀 있었는데, 실제 순서는 이렇다.

```text
TRACE < DEBUG < INFO < WARN < ERROR
```

| 레벨 | 의미 | 이 프로젝트에서 |
|------|------|----------------|
| TRACE | 프로그램 실행 과정을 하나하나 상세하게 추적 (오류가 아니라 가장 상세한 실행 기록) | 쓰지 않는다 |
| DEBUG | 개발자가 문제를 분석하기 위한 정보 | 개발 PC, 장애 조사 중에만 잠깐 켠다 |
| INFO | 정상 동작과 주요 이벤트 | 강좌 조회됨, 수강 신청됨, 결제 완료됨 |
| WARN | 지금은 괜찮지만 계속되면 문제 | **결제 실패됨** (결제사가 거절한 것이지 우리 코드 오류가 아니다) |
| ERROR | 처리해야 할 요청이 실패해서 조치가 필요 | 5xx 서버 오류만 (서버 전체가 멈춘 것은 아니다) |

레벨을 INFO로 설정하면 INFO, WARN, ERROR만 출력되고 TRACE, DEBUG는 출력되지 않는다. 강의 설정은 이렇다.

```yaml
# application.yaml (강의 코드)
logging:
  level:
    root: warn        # 라이브러리(Spring, Hikari)는 경고 이상만. INFO 까지 열면 우리 로그가 묻힌다.
    com.wanted: info  # 우리 코드는 INFO 부터
```

인상 깊었던 결정은 **결제 실패를 WARN으로 둔 것**이다. 처음엔 "실패니까 ERROR 아닌가?"라고 생각했다. 하지만 ERROR는 "사람이 코드를 고쳐야 하는 일"이다. 결제사가 카드를 거절한 것은 우리가 고칠 수 없다. ERROR로 남기면 ERROR 알람이 매일 울리고, 결국 아무도 알람을 믿지 않게 된다.

`module01`에서 배운 Actuator `loggers`가 여기서 쓰인다. 장애를 조사하는 동안만 재시작 없이 DEBUG를 켜고, 끝나면 되돌린다.

```http
POST http://localhost:8081/actuator/loggers/com.wanted.lms.payment
Content-Type: application/json

{"configuredLevel": "DEBUG"}
```

### 3. key: 값은 문장이 아니라 필드로 (구조화 로그)

"안녕 vs 안녕하세요" 문제의 해결책은 로그를 **JSON 키-값 형식**으로 남기는 것이다. 강사님 판서로는 이런 모양이다.

```text
log.info().key("des").value("서비스").key("parameter").value(a)
→ { "des": "서비스~~~", "parameter": "안녕" }
```

SLF4J 2.x의 fluent API(`addKeyValue`)가 바로 이것이다. 강의 코드의 결제 결과 로그다.

```java
// PaymentService.finish (강의 코드, TODO 5)
String event = approved ? "결제 완료됨" : "결제 실패됨";
log.atLevel(approved ? Level.INFO : Level.WARN)   // 완료는 INFO, 실패는 WARN
        .addKeyValue("event", event)
        .addKeyValue("paymentId", paymentId)
        .addKeyValue("enrollmentId", payment.getEnrollmentId())
        .addKeyValue("courseId", enrollment.getCourseId())
        .addKeyValue("amount", payment.getAmount())
        .log("[결제] {} - paymentId={}", event, paymentId);
```

주석 처리된 이전 코드 `log.info("[결제] {} - paymentId={}", ...)`와 비교하면 차이가 분명하다. 이전에는 paymentId가 **문장 속 글자**였고, 지금은 **필드**다. 실제로 Loki에 쌓인 한 줄은 이렇게 생겼다. (내 PC Loki에서 꺼낸 실제 로그, 12:55:03)

```json
{
  "timestamp_ms": 1798084503358,
  "logger_name": "com.wanted.lms.payment.PaymentService",
  "level": "WARN",
  "thread_name": "lms-async-4",
  "message": "[결제] 결제 실패됨 - paymentId=1229",
  "requestId": "0335b711-fd91-42b6-b0ed-c3621a65bbc4",
  "userId": "user-2",
  "event": "결제 실패됨",
  "paymentId": 1229,
  "enrollmentId": 1233,
  "courseId": 8,
  "amount": 40000
}
```

key를 정할 때의 규칙도 배웠다.

- **같은 뜻은 어디서나 같은 이름**: 어디선 `courseId`, 어디선 `course_id`면 쿼리가 갈라진다.
- **`event` 값은 정해진 몇 개만**: 강좌 조회됨 / 수강 신청됨 / 결제 시작됨 / 결제 완료됨 / 결제 실패됨 / 서버 오류. 대시보드와 알람이 이 글자로 세기 때문에, 값을 바꾸면 패널이 **말없이 0**이 된다.
- **개인정보는 넣지 않는다**: 수강생 이름(`김로그`)은 로그 어디에도 없다. 가명 ID만으로도 "같은 사람의 행동"을 이을 수 있고, 누구인지는 DB에서 찾는다.

### 4. Loki로 보내기: Logback appender와 라벨

자바 코드는 SLF4J에만 의존하므로, Loki로 보내는 것은 **Logback appender 하나를 추가**하는 일이다. 어제 Micrometer가 Prometheus 구현체를 갈아 끼운 것과 같은 구조다.

```groovy
// build.gradle (강의 코드)
runtimeOnly 'com.github.loki4j:loki-logback-appender:2.1.1'
```

```xml
<!-- logback-spring.xml (강의 코드, TODO 1 ~ 3) -->
<appender name="LOKI" class="com.github.loki4j.logback.Loki4jAppender">
    <http>
        <url>http://localhost:3100/loki/api/v1/push</url>
    </http>
    <batch>
        <timeoutMs>1000</timeoutMs> <!-- 1초마다 모아서 보낸다 -->
    </batch>
    <labels>
        app = ${appName}
        instance = localhost:${managementPort}
        level = %level
    </labels>
    <structuredMetadata>off</structuredMetadata>
    <message class="com.github.loki4j.logback.JsonLayout">
        <kvp><noPrefix>true</noPrefix></kvp>   <!-- addKeyValue 가 그대로 필드가 된다 -->
        <mdc><noPrefix>true</noPrefix></mdc>   <!-- MDC 의 requestId, userId 도 필드가 된다 -->
    </message>
</appender>

<root level="INFO">
    <appender-ref ref="CONSOLE"/>
    <appender-ref ref="LOKI"/>
</root>
```

가장 중요한 결정은 **무엇을 라벨로 두느냐**였다.

| 구분 | 라벨 (`app`, `instance`, `level`) | 본문 필드 (`paymentId`, `courseId`, `userId` ...) |
|------|----------------------------------|---------------------------------------------------|
| 역할 | 로그를 찾는 **색인**. 첫 번째 거름망 | 라벨로 좁힌 뒤 `\| json`으로 거른다 |
| 값의 종류 | 적다 (level은 5개뿐) | 많다 (결제마다 다름) |
| 많아지면 | 값마다 스트림이 생겨 Loki가 버티지 못한다 | 상관없다 |

어제 메트릭에서 배운 **카디널리티** 교훈과 똑같다. 실제로 내 Loki에 질의해 보니 라벨은 `app`, `instance`, `level`, `service_name` 네 개뿐이었다. (`service_name`은 Loki 3이 `app`을 보고 자동으로 붙인다.) `instance`를 Prometheus와 같은 `localhost:8081`로 맞춘 것은, 메트릭과 로그를 **같은 서버**로 묶어 보기 위해서다.

### 5. MDC: 요청 하나의 로그를 하나로 묶는다

"1 request에 3 log가 생긴다"는 문제의 답이 **MDC(Mapped Diagnostic Context)**다. MDC에 넣은 값은 그 스레드에서 찍히는 **모든 로그에 저절로 붙는다.** 코드마다 `addKeyValue("requestId", ...)`를 반복하지 않아도 된다.

```java
// UserContextInterceptor (강의 코드, TODO 7 · 8)
@Override
public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
    String requestId = UUID.randomUUID().toString();
    MDC.put("requestId", requestId);
    response.setHeader("X-Request-Id", requestId);   // CS 문의 때 이 값으로 로그를 찾는다
    MDC.put("userId", currentUserId(request));
    return true;
}

@Override
public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) {
    MDC.remove("requestId");   // 빼지 않으면 이 스레드의 다음 요청 로그에 남의 ID 가 남는다
    MDC.remove("userId");
}
```

두 식별자를 모두 두는 이유가 명확했다.

| 식별자 | 단위 | 쓰임 | 한계 |
|--------|------|------|------|
| `requestId` | 요청 하나 (UUID) | 장애 조사, "방금 결제가 이상해요" CS 문의 | 요청마다 바뀌어서 어제와 오늘의 행동을 잇지 못한다 |
| `userId` | 사람 한 명 (가명 ID) | 행동 로그, 개인화, 추천 | 요청 하나만 골라내지는 못한다 |

#### 시행착오 포인트: @Async 스레드로 넘어가면 MDC가 비어 있다

MDC는 **ThreadLocal** 기반이라 스레드마다 따로다. 결제 완료 로그는 `lms-async` 스레드에서 찍히므로 그대로 두면 `requestId`가 비어 버린다. 그러면 "이 요청의 결제는 어떻게 됐나"를 requestId로 거를 수 없다. 해결책은 `TaskDecorator`로 작업을 넘길 때 MDC를 복사하는 것이다.

```java
// UserContextInterceptor (강의 코드, TODO 10)
@Bean
public TaskDecorator mdcTaskDecorator() {
    return task -> {
        Map<String, String> mdc = MDC.getCopyOfContextMap();   // 요청 스레드에서 복사
        return () -> {
            if (mdc != null) MDC.setContextMap(mdc);           // @Async 스레드에 넣고
            try {
                task.run();
            } finally {
                MDC.clear();                                   // 끝나면 지운다 (스레드 풀은 재사용된다)
            }
        };
    };
}
```

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant I as UserContextInterceptor
    participant S as PaymentService (http-nio)
    participant A as @Async 스레드 (lms-async)
    participant L as Loki
    C->>I: POST /payments (X-User-Id: user-1)
    I->>I: MDC.put(requestId, userId)
    I->>S: 요청 처리
    S->>L: 결제 시작됨 {requestId, userId}
    S->>A: TaskDecorator 가 MDC 복사해서 전달
    S-->>C: 202 Accepted + X-Request-Id
    A->>L: [결제 시스템] 승인 요청 {같은 requestId}
    A->>L: 결제 완료됨 {같은 requestId}
    I->>I: afterCompletion: MDC.remove
```

그래서 `{app="lms"} | json | requestId="..."` 하나로 **스레드가 달라도** 그 요청의 3줄이 모인다.

`currentUserId()`에서 하나 더 배웠다. 수업에서는 로그인이 없어 `X-User-Id` 헤더로 흉내 냈지만, 실제로는 **클라이언트가 보낸 userId를 믿으면 안 된다.** 누구나 남의 ID로 기록할 수 있기 때문이다. Spring Security가 토큰을 검증한 뒤의 인증 정보에서 꺼내야 한다.

### 6. LogQL: 찾고, 따라가고, 세고

Loki의 질의 언어는 LogQL이다. PromQL과 모양이 비슷해서 어제 배운 것이 그대로 이어졌다.

| 목적 | LogQL |
|------|-------|
| ERROR만 보기 (라벨) | `{app="lms", level="ERROR"}` |
| 본문에 "실패"가 든 줄 (줄 필터) | `{app="lms"} \|= "실패"` |
| 정확히 결제 실패만 (JSON 필드) | `{app="lms"} \| json \| event="결제 실패됨"` |
| 한 사람 따라가기 | `{app="lms"} \| json \| userId="user-1"` |
| 퍼널 세기 | `sum by (event) (count_over_time({app="lms"} \| json \| event=~"강좌 조회됨\|수강 신청됨\|결제 완료됨" [1h]))` |
| 놓친 금액 | `sum(sum_over_time({app="lms"} \| json \| event="결제 실패됨" \| unwrap amount [1h]))` |

`|= "실패"`는 처음에 겪은 "안녕 vs 안녕하세요" 방식이고, `| json | event="결제 실패됨"`은 필드로 정확히 거르는 방식이다. 두 쿼리를 나란히 놓으니 구조화 로그가 왜 필요한지 바로 보였다. `unwrap amount`는 로그의 숫자 필드를 값으로 꺼내 **더할 수 있게** 한다. "결제가 좀 실패했다"가 아니라 "몇 원을 놓쳤다"로 말할 수 있다.

강의 주석에 균형 잡힌 조언도 있었다. **로그로 세는 쿼리는 매번 로그를 다 읽는다.** 자주 보는 숫자는 메트릭으로 옮기고, 로그는 새로 생긴 질문에 쓴다.

### 7. 알람: 메트릭과 로그에 임계값을 걸어 Slack으로

마지막은 Grafana 알람이다. 알람마다 **임계점을 어디서 가져왔는지**가 달랐다.

| 알람 | 보는 값 | 임계점 | 근거 |
|------|---------|--------|------|
| ① 결제 성공률 하락 | `sum(rate(lms_payment_results_total{result="completed"}[5m])) / sum(rate(lms_payment_results_total[5m]))` | 90% 아래 1분 | 약속 (SLO) |
| ② 결제가 밀린다 | `max(executor_queued_tasks{name="applicationTaskExecutor"})` | 10 초과 1분 | 한계 (어제 k6로 잰 용량) |
| ③ 서버 오류 로그 | `sum(count_over_time({app="lms", level="ERROR"} [5m]))` (Loki) | 0이 아니면 | 평소 (기준선 0) |
| ④ 서버 무응답 | `up{job="lms"}` | 1 미만 1분, 데이터 없음 = Alerting | 상태 |
| ⑤ API 응답 느림 | API p95 | 0.3초 | 약속 (SLO) |

여기서 레벨 설계가 다시 빛났다. ③은 "ERROR가 한 줄이라도 있으면" 울린다. 결제 실패를 WARN으로 둔 덕분에 결제사 거절로는 ③이 울리지 않고, 성공률 알람(①)만 울린다. **레벨을 잘못 정하면 알람이 망가진다.**

④도 흥미로웠다. 앱이 꺼지면 ①, ②의 값은 0이 아니라 **"데이터 없음"**이 되고, 데이터 없음은 Normal로 정했기 때문에 울리지 않는다. 그래서 "죽었는지"는 따로 알람을 만든다.

알람은 장애보다 **늦다**는 것도 배웠다. ① 기준으로 장애가 나고 Slack이 오기까지 약 1분 40초(0.9 아래로 30초 + Pending 1분 + 묶기 10초)가 걸린다고 강의 자료에 적혀 있다.

```mermaid
flowchart LR
    N[Normal] -->|임계값을 넘음| P[Pending<br/>1분 지켜봄]
    P -->|계속 넘음| F[Firing]
    P -->|돌아옴| N
    F -->|Slack 장애 알림| S1[Slack]
    F -->|값이 돌아옴| R[Normal]
    R -->|Slack 해결 알림| S1
```

### 8. 운영을 위한 습관: 로그는 주기적으로 지운다

로그는 수집 → 삭제 → 수집 → 삭제를 반복해야 한다고 하셨다. Loki는 운영 로그 저장소라 오래 두지 않는다. 그래서 **추천 시스템의 학습 데이터**처럼 오래 써야 하는 행동 데이터는 Loki가 아니라 따로 둔 이벤트 저장소로 옮겨야 한다고 강의 자료에 정리되어 있다. 수업에서는 개념을 보려고 Loki에서 바로 뽑았다.

```text
{app="lms"} | json | event=~"강좌 조회됨|수강 신청됨|결제 완료됨" | keep userId, event, courseId
```

`keep`으로 학습에 필요한 필드만 남긴다. 금액, 스레드 이름, requestId는 넣지 않는다.

## 결과 (Result)

아래는 모두 **내 PC의 Loki·Prometheus에 직접 질의한 실제 값**이다. (2026-12-24 11:41 ~ 12:58 실습 로그, k6 가상 사용자로 만든 트래픽)

### 1. 퍼널: 로그를 세면 비즈니스 흐름이 보인다

| 단계 | 건수 (Loki `count_over_time`) |
|------|------------------------------|
| 강좌 조회됨 | 851 |
| 수강 신청됨 | 287 |
| 결제 시작됨 | 287 |
| 결제 완료됨 | 156 |
| 결제 실패됨 | 131 |

신청 대비 결제 완료 = 156 / 287 ≈ **54%**. 거절 모드 실습이 포함된 숫자라 낮다.

### 2. 강좌별 전환율: 메트릭으로는 안 보이던 것

| 강좌 | 조회 | 신청 | 조회 → 신청 |
|------|------|------|-------------|
| 6. 자바 기초 (온라인) | 141 | 60 | 42.6% |
| 7. 스프링 부트 입문 (온라인) | 181 | 99 | 54.7% |
| 8. SQL 첫걸음 (온라인) | 132 | 59 | 44.7% |
| **9. Git 과 협업 (온라인)** | **269** | **6** | **2.2%** |
| 10. 알고리즘 기초 (온라인) | 127 | 63 | 49.6% |

9번 강좌는 **조회가 가장 많은데 신청은 거의 없다.** k6 시나리오에서 9번은 "메인 배너에 걸려 있어 많이 보지만 보고 나서 대부분 나가는 강좌"로 설계되어 있다. 초당 요청 같은 메트릭으로는 "9번이 잘 나간다"로 보일 뿐이고, **행동 로그를 강좌별로 세야** "소개 페이지·가격을 점검하자"는 결정이 나온다. "로그를 통한 데이터 기반 의사결정"이 이런 모습이라는 것을 숫자로 확인했다.

### 3. 장애 훈련: 결제 시스템 거절 모드

거절 모드를 켰다 끈 구간의 Prometheus 결제 성공률(최근 5분 기준)이다.

| 시각 | 12:52 | 12:53 | 12:54 | 12:55 | 12:56 | 12:57 | 12:58 | 12:59 | 13:00 |
|------|-------|-------|-------|-------|-------|-------|-------|-------|-------|
| 성공률 | 13% | 6% | **4%** | 25% | 40% | 57% | 75% | 97% | 100% |

| 지표 | 값 | 출처 |
|------|-----|------|
| 실패한 결제 | 131건 (12:53 ~ 12:55, 분당 40 ~ 47건) | Prometheus / Loki |
| **놓친 금액** | **7,510,000원** | Loki `unwrap amount` |
| ERROR 로그 | 0건 | Loki (결제 실패는 WARN이라 서버 오류 알람이 울리지 않았다) |
| @Async 큐 최대 | 1 | Prometheus (평소 트래픽이라 ② 알람 조건 10에 한참 못 미침) |

거절 모드를 끈 뒤에도 성공률이 90%를 넘기까지 4분쯤 걸렸다. 실패가 **"최근 5분" 창에서 빠져나가야** 돌아오기 때문이다. 알람의 "[해결]"이 장애 해결보다 늦게 오는 이유를 그래프로 이해했다. 수업 Slack 채널에도 "[해결] 결제 성공률 90% 하락" 알림이 실제로 도착했다.

| Before (콘솔 로그) | After (구조화 로그 + Loki + 알람) |
|--------------------|-----------------------------------|
| 대시보드를 보고 있어야 장애를 안다 | Slack이 먼저 알려 준다 |
| "결제가 좀 실패했어요" | "12:53 ~ 12:55에 131건, 7,510,000원을 놓쳤습니다" |
| 콘솔에서 눈으로 에러 찾기 | `requestId` 하나로 스레드가 달라도 요청의 로그 전체를 모은다 |
| "안녕" 검색에 "안녕하세요"도 걸림 | `\| json \| event="결제 실패됨"`으로 정확히 거른다 |

### 확인하지 못한 것

- 글을 쓰는 시점에 Grafana(3000)와 앱은 꺼져 있어서, 대시보드 화면과 알람 규칙의 상태(Normal → Pending → Firing)는 직접 다시 열어 보지 못했다.
- 과부하(`CASE=overload`) 실습은 내 로그에 ERROR가 0건이라 실행되지 않았다. 다음에 40명으로 돌려 ③ 서버 오류 알람과 `TaskRejectedException` 로그를 확인할 예정이다.

### 배운 점

수업 마지막에 던져진 질문들에 내 답을 적어 본다.

| 질문 | 내 답 |
|------|-------|
| 우리 프로젝트에서 어떤 로그를 수집할까? | 사용자 행동(조회·신청·결제)을 `event` 몇 개로 정해서 남긴다 |
| 어떤 Level로 수집할까? | 우리가 고칠 일만 ERROR, 외부 거절·정책 거절은 WARN/INFO |
| 수집하면 나중에 어떻게 쓸까? | 장애 추적(requestId), 행동 분석(userId), 추천 학습 데이터 |
| 데이터 기반 의사결정은 어떻게? | 퍼널·전환율·놓친 금액처럼 **돈과 비율**로 말한다 |

그리고 지난 수업의 질문 "AOP를 왜 따로 분리하나요?"에 대한 답도 다시 정리됐다. 성능 향상이 목적이 아니다. 프록시를 거치는 단계가 추가되어 오히려 미세한 오버헤드가 생긴다. **관심사 분리, 코드 중복 제거, 유지보수성**을 위해 쓴다. 오늘의 `UserContextInterceptor`도 같은 이유로 MDC 코드를 한곳에 모았다.

## 더 학습하면 좋은 개념

- **OpenTelemetry와 분산 추적(Tracing)** — 오늘의 `requestId`는 서버 하나 안에서만 이어진다. Spring → FastAPI(AI 서버)처럼 서버를 넘나들면 traceId를 헤더로 전파해야 한다. Grafana Tempo와 함께 보면 메트릭·로그·트레이스 세 축이 완성된다.
- **Micrometer Tracing / Context Propagation** — 오늘 직접 만든 `TaskDecorator`의 MDC 복사를 라이브러리 수준에서 해 주는 방법. 리액티브·가상 스레드 환경에서는 ThreadLocal 전파가 더 까다롭다.
- **Loki 카디널리티와 Structured Metadata** — 라벨로 두기엔 값이 많고 본문 파싱은 느린 값(traceId 등)을 위한 Loki 3의 중간 지대. 오늘 설정에서 `off`로 둔 옵션이다.
- **로그 보존 정책과 개인정보 (Retention, 가명처리)** — "로그는 주기적으로 지운다"의 구체적인 설정(Loki retention)과, 로그에 개인정보를 남기면 안 되는 법적 이유.
- **알람 피로(Alert Fatigue)와 SLO 기반 알람(Burn Rate)** — 알람이 너무 자주 울리면 아무도 믿지 않는다. 에러 버짓을 얼마나 빨리 태우는지로 알람을 거는 방법이 있다.

## 참고 자료

- [Grafana Loki 공식 문서](https://grafana.com/docs/loki/latest/)
- [Grafana Loki 공식 문서 - LogQL](https://grafana.com/docs/loki/latest/query/)
- [Grafana Loki 공식 문서 - Label best practices (카디널리티)](https://grafana.com/docs/loki/latest/get-started/labels/bp-labels/)
- [Grafana 공식 문서 - Alerting](https://grafana.com/docs/grafana/latest/alerting/)
- [loki4j - Loki Logback Appender](https://loki4j.github.io/loki-logback-appender/)
- [SLF4J 공식 매뉴얼 - Fluent Logging API](https://www.slf4j.org/manual.html#fluent)
- [Logback 공식 매뉴얼 - MDC](https://logback.qos.ch/manual/mdc.html)
- [Spring Boot 공식 문서 - Logging](https://docs.spring.io/spring-boot/reference/features/logging.html)
- [Spring Framework 공식 문서 - TaskDecorator (Javadoc)](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/task/TaskDecorator.html)
