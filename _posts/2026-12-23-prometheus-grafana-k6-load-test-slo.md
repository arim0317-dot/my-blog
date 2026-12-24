---
layout: post
title: "\"캐시를 왜 썼어요?\"에 근거로 답하기 - Prometheus, Grafana, k6로 지표를 쌓고 부하 테스트하기"
date: 2026-12-23 12:00:00 +0900
series: "Observability"
categories: [Spring]
tags: [prometheus, grafana, k6, slo, observability]
mermaid: true
module: "Module 4"
---

## 들어가며 (Situation)

Observability 강의 3일차(`module03-prometheus-grafana`)를 정리한 글이다. 지난 두 편에서 [Actuator로 서버 상태를 열었고]({{ site.baseurl }}/2026/12/22/spring-actuator-health-metrics-loggers/), [Interceptor·AOP로 커스텀 메트릭을 만들었다]({{ site.baseurl }}/2026/12/22/spring-custom-metrics-interceptor-aop/). 오늘은 그 지표를 **시간 축에 쌓고(Prometheus), 한 화면에 그리고(Grafana), 가짜 사용자로 부하를 걸어(k6) 몇 명까지 버티는지** 확인했다.

수업은 제품 개발의 다섯 단계를 다시 짚으며 시작했다. Observability가 어디에 속하는지 보면 오늘 배운 내용이 왜 필요한지 보인다.

| 단계 | 하는 일 |
|------|---------|
| 1. 기획 | 문제 정의, 요구사항 정의, PRD 작성 |
| 2. 설계 | DB 설계, 요구사항 명세, 이벤트 스토밍, API 명세 |
| 3. 구현 | API 명세서 기반 구현 (Front, Back) |
| 4. 검증 & QA | 구현 결과 검증, 테스트 코드, **부하 테스트** |
| 5. 운영 & 유지보수 | 실제 유저 활동, **오류 파악** |

지금까지 부트캠프에서는 3단계(구현)에 거의 모든 시간을 썼다. 오늘 배운 것은 4단계와 5단계를 위한 도구다.

## 문제 상황 (Task)

### 1. 엔드포인트로 지표를 보는 것은 한계가 있다

module01~02에서 `/actuator/metrics`로 지표를 확인했다. 그런데 이 방식에는 강사님이 정리한 대로 단점이 있었다.

> 현재까지의 단점: 지표 등을 endpoint로 확인했으나, 가독성이 떨어지며 어떤 식으로 봐야 하는지 판단이 어려움

`/actuator/metrics/lms.api`가 돌려주는 것은 **"지금 이 순간"의 누적 숫자 하나**다. "10분 전보다 느려졌나?", "몇 시부터 오류가 늘었나?"에는 답하지 못한다.

### 2. "캐시를 왜 썼어요?"에 답할 근거가 없다

수업에서 든 예시가 와닿았다. 개인 발표에서 이렇게 말했다고 하자.

> 저는 메뉴 조회 시 Cache를 사용해서 성능을 개선했습니다!

그러면 바로 질문이 돌아온다.

- Q1. 캐시를 도대체 왜 썼어요?
- Q2. 이전 성능이 어땠길래 캐시를 도입한 거예요?

좋은 답은 "일 평균 200회 메뉴 조회 API 호출, 1시간마다 대략 30회, 1회 호출 시 10s의 응답 시간" 같은 **근거**다. 그런데 다시 질문이 온다. **"도대체 저 근거의 데이터는 어떻게 수집하는데요?"**

가장 먼저 떠오르는 답은 "DB에 API 조회 시마다 count 컬럼을 만들어서 +1씩 더했습니다"다. 하지만 이 방법에는 단점이 있다.

| 방법 | 문제 |
|------|------|
| DB count 컬럼 +1 | 조회 카운트를 저장할 테이블이 따로 필요하다 |
| | 100명이 조회하면 100번의 네트워크 왕복(DB 쓰기)이 생긴다. 측정이 성능을 깎는다 |
| | 응답 시간, 오류율처럼 "횟수가 아닌 지표"는 담기 어렵다 |

> **근거를 수집하는 것이 중요하다.**

### 3. 준비는 끝났는데 실제 유저가 없다

지표 수집 서버, 시각화 서버까지 만들어도 부트캠프 프로젝트에는 **실제 사용자가 없다**. 그래프가 움직이지 않으면 병목도 찾을 수 없다.

정리하면 오늘 풀어야 할 과제는 세 가지다.

1. 지표를 **시간 축으로 쌓는다**
2. 쌓인 지표를 **한눈에 본다**
3. 사용자가 없으니 **부하를 만들어** "몇 명까지 괜찮은가"를 숫자로 답한다

## 해결 과정 (Action)

### 1. 전체 구조: 앱은 내보내고, Prometheus가 가져간다

먼저 전체 흐름을 잡았다. 수업에서 "상세 문법보다 전체적인 흐름이 중요"하다고 강조하셨다.

```mermaid
flowchart LR
    K6["k6<br/>(가상 사용자)"] -->|HTTP 요청| API["Spring 앱<br/>API :8080"]
    API --> DB[("MySQL :3306")]
    MGMT["관리 포트 :8081<br/>/actuator/prometheus"]
    API -.- MGMT
    PROM["Prometheus :9090<br/>(시계열 DB)"] -->|"5초마다 가져감 (pull)"| MGMT
    GRAF["Grafana :3000<br/>(대시보드)"] -->|PromQL 질의| PROM
    K6 -.->|"결과 전송 (remote write)"| PROM
```

| 구성 요소 | 포트 | 역할 |
|-----------|------|------|
| Spring 앱 (API) | 8080 | 수강생이 부르는 API |
| Spring 앱 (관리) | 8081 | `/actuator/prometheus`로 지표를 **내보내기만** 한다 |
| Prometheus | 9090 | 주기적으로 지표를 **가져가서(scrape)** 시간 순서대로 저장한다 |
| Grafana | 3000 | Prometheus에 질의(PromQL)해서 그래프로 그린다 |
| k6 | - | 가상 사용자로 부하를 만든다 |

여기서 중요한 점은 **Prometheus가 앱에 찾아가서 가져가는 pull 방식**이라는 것이다. 앱은 Prometheus가 어디 있는지 몰라도 된다. 지표를 한 페이지에 펼쳐 두기만 하면 된다.

### 2. metric과 Prometheus의 차이

수업 중 화면에 크게 적힌 질문이 "metric과 prometheus의 차이"였다. 내가 이해한 대로 표로 정리했다.

| 구분 | Metric (Micrometer + Actuator) | Prometheus |
|------|-------------------------------|------------|
| 정체 | 앱 안에서 **재는** 값 | 앱 밖에서 **모으고 저장하는** 서버 |
| 시간 | 지금 이 순간의 값 (누적 숫자) | 5초마다 찍어 둔 값의 **시계열** |
| 질문 | "지금까지 몇 번 호출됐나?" | "최근 1분 동안 초당 몇 번이었나?" |
| 위치 | 우리 앱 (`:8081/actuator/prometheus`) | 별도 프로세스 (`:9090`) |

### 3. Micrometer 덕분에 자바 코드는 한 줄도 안 바꾼다

어제 만든 커스텀 메트릭(`lms.api`, `lms.command`, `lms.payment.results`)을 Prometheus로 보내려면 코드를 다시 짜야 할까? 답은 **아니다**.

```mermaid
flowchart LR
    subgraph APP[애플리케이션]
        CPU((CPU)) --> MM[Micrometer<br/>표준 측정 방식]
        JVM((JVM)) --> MM
        CON((커넥션)) --> MM
    end
    MM --> JMX[Micrometer<br/>JMX 구현체] --> T1[JMX 모니터링 툴]
    MM --> PR[Micrometer<br/>Prometheus 구현체] --> T2[Prometheus]
```

Micrometer는 **측정 방식의 표준(파사드)**이다. SLF4J가 로깅 구현체를 갈아 끼우게 해 주듯이, Micrometer는 지표를 받아 갈 모니터링 도구를 갈아 끼우게 해 준다. 그래서 의존성 한 줄과 설정 한 줄이면 끝난다.

```groovy
// build.gradle (강의 코드, TODO 1)
// 코드는 Micrometer 에만 의존하므로 자바 코드는 바꿀 것이 없다.
runtimeOnly 'io.micrometer:micrometer-registry-prometheus'
```

`runtimeOnly`인 것도 같은 이유다. 컴파일할 때 우리 코드는 Prometheus를 전혀 모른다.

```yaml
# application.yaml (강의 코드, TODO 2)
management:
  server:
    port: 8081   # 관리 포트: 사내망(모니터링 도구)에만 연다
  endpoints:
    web:
      exposure:
        include: health, metrics, loggers, prometheus
  metrics:
    distribution:
      percentiles-histogram:   # p95 를 Prometheus 에서 계산하려면 구간(bucket)별 개수가 필요하다
        lms.api: true
        lms.external: true
```

`/actuator/prometheus`를 열면 Prometheus가 읽는 텍스트 형식이 나온다. 강의 `.http` 파일에 적힌 기대 결과를 보면 이름 규칙이 보인다.

```text
lms_api_seconds_count{api="GET /courses",domain="course",status="200"} 3
lms_api_seconds_bucket{...,le="0.111848106"} ...
lms_api_errors_total{domain="enrollment",exception="IllegalStateException",status="409"} 1.0
jvm_memory_used_bytes{area="heap",id="G1 Eden Space"} ...
```

| Micrometer 이름 | Prometheus 이름 | 규칙 |
|-----------------|-----------------|------|
| `lms.api` (Timer) | `lms_api_seconds_count` / `_sum` / `_max` / `_bucket` | `.` → `_`, 단위 `seconds`가 붙는다 |
| `lms.api.errors` (Counter) | `lms_api_errors_total` | Counter 에는 `_total`이 붙는다 |

### 4. Prometheus 설정: 어디서 가져갈지 알려 준다

Prometheus는 `prometheus.yml`에 적힌 대상(target)만 가져간다. 아래는 강의 TODO 3의 지시(`job_name: lms`, `metrics_path: /actuator/prometheus`, `targets: localhost:8081`)대로 채운 **예시 코드**다.

```yaml
# prometheus.yml (예시 코드 - TODO 3 을 채운 모습)
global:
  scrape_interval: 5s      # 수업용. 운영에서는 15초 ~ 1분
  evaluation_interval: 5s

scrape_configs:
  - job_name: lms
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["localhost:8081"]   # API 포트(8080)가 아니라 관리 포트
```

> 시행착오 메모: 내 모듈 폴더의 `prometheus.yml`을 다시 열어 보니 TODO 3 아래가 **비어 있었다**. 이 상태로 실행하면 Prometheus는 아무것도 가져가지 않는다. `http://localhost:9090/targets`에서 `lms`가 **UP**인지 먼저 확인하는 습관이 필요하다.

실행은 모듈 폴더에서 한다. `--web.enable-remote-write-receiver`는 k6가 결과를 Prometheus로 밀어 넣을 수 있게 하는 옵션이다.

```bash
C:\observability\prometheus\prometheus.exe --config.file=prometheus.yml --storage.tsdb.path=C:\observability\data\prometheus --web.enable-remote-write-receiver
```

### 5. PromQL: Counter는 그대로 보지 않는다

Prometheus에 질의하는 언어가 PromQL이다. 강의 `.http`에 있던 질의를 정리했다.

| 질문 | PromQL |
|------|--------|
| 앱이 살아 있나? | `up{job="lms"}` (1이면 UP) |
| 최근 1분 초당 결제 결과 수 | `sum by (result) (rate(lms_payment_results_total[1m]))` |
| 결제 시스템 응답 시간 p95 | `histogram_quantile(0.95, sum by (le) (rate(lms_external_seconds_bucket{system="payment-gateway"}[1m])))` |

처음에 헷갈린 것은 **Counter를 왜 `rate()`로 감싸는가**였다. Counter는 서버가 켜진 뒤로 계속 늘어나기만 하는 값이다. 그래프로 그리면 그냥 오른쪽 위로 올라가는 선이라 아무 정보가 없다. `rate()`로 "초당 얼마나 늘었나"를 봐야 트래픽의 변화가 보인다.

p95도 한 가지 함정이 있었다. 결제 시스템은 실제로 3.0초인데 p95가 **3.2초**로 나온다고 강의 자료에 적혀 있다. `histogram_quantile`은 원래 값이 아니라 **구간(bucket) 2.86 ~ 3.22초 안에서 비율로 어림**하기 때문이다. 정확한 평균은 `_sum ÷ _count`로 따로 본다.

### 6. Grafana: 한 화면에서 "지금 괜찮은가"를 본다

강의에서 준 `lms-dashboard.json`을 Grafana에 Import하면 "LMS 운영 대시보드"가 생긴다. 패널을 읽어 보니 위에서 아래로 질문 순서대로 배치되어 있었다.

| 줄 | 주제 | 대표 패널 | 답하는 질문 |
|----|------|-----------|-------------|
| 1 | 한눈에 보기 (SLO) | 서버 UP, 초당 요청, 5xx 오류율, API p95, 결제 성공률, 결제 대기 | 지금 괜찮은가? |
| 2 | API (RED) | API별 초당 요청, 평균 vs p50/p95/p99, 분당 오류 | 수강생이 느끼는 속도는? |
| 3 | 결제 (비즈니스) | 수강 신청 → 결제하기 → 결제 완료 | 수강생이 어디까지 가나? |
| 4 | 시간은 어디서 쓰나 | Command 평균, 외부 시스템 응답, HikariCP | 우리 코드 / 외부 / DB 중 어디가 느린가? |
| 5 | 자원 (USE) | @Async 스레드와 큐, 힙 메모리 | 무엇이 먼저 차는가? |

인상 깊었던 패널 설명이 두 개 있다.

- **"응답 시간: 평균은 꼬리를 숨긴다"**: 평균과 p50은 낮은데 p99만 튀면 일부 수강생만 느린 것이다. 평균만 보면 놓친다.
- **"5xx 오류율"**: 정원 초과 409는 정책이 막은 **정상적인 거절**이라 섞지 않는다. 어제 `RestControllerAdvice`로 상태 코드를 제대로 나눈 것이 여기서 쓰인다.

### 7. 사용자가 없으면 만든다: k6 부하 테스트

실제 사용자가 없다는 문제의 해결책은 **"실제 유저가 있다는 가정하에 가상의 시나리오 바탕으로 부하 테스트를 진행한다"**였다.

| 도구 | 시나리오 작성 언어 | 비고 |
|------|-------------------|------|
| JMeter | Java (GUI 중심) | 오래된 표준 |
| **k6** | **JavaScript** | 현업에서 제일 많이 쓴다고 하셨다. Grafana Labs가 만들어 Grafana와 잘 붙는다 |
| Locust | Python | 파이썬 팀에 익숙 |

k6를 고른 이유는 세 가지다. 시나리오를 이미 배운 JavaScript로 쓸 수 있고, 같은 회사 도구라 결과를 Grafana에서 바로 볼 수 있고, 수업 표준이다.

#### 시나리오: 가상 사용자 한 명 = 수강생 한 명

```mermaid
sequenceDiagram
    participant V as k6 가상 사용자
    participant A as Spring API
    participant Q as @Async 스레드 풀
    participant G as 결제 시스템 (3초)
    V->>A: GET /courses (목록)
    V->>A: GET /courses/{id} (둘러보기, 신청할 강좌)
    V->>A: POST /enrollments
    A-->>V: 201
    V->>A: POST /payments
    A->>Q: 결제 작업 제출
    A-->>V: 202 Accepted (접수만)
    Q->>G: 결제 요청
    loop 1초마다 (최대 60초)
        V->>A: GET /payments/{id}
        A-->>V: REQUESTED / COMPLETED
    end
```

강의 코드의 핵심만 옮기면 이렇다.

```javascript
// k6/lms.js (강의 코드 일부)
const STEPS = [5, 10, 20, 40];   // 동시 사용자 5 → 10 → 20 → 40명
const RAMP = '30s';              // 다음 단계로 늘리는 시간
const HOLD = '1m30s';            // 유지하는 시간. 이 동안의 값으로 판정한다.

const SLO = {
  payment: 5000,   // 결제하기 → 결과 확인 p95 5초 (수강생이 기다리는 시간)
  failed: 0.01,    // 실패한 요청 1% 미만
  list: 300,       // 강좌 목록 p95 0.3초
};

// k6 가 기본으로 재지 않는 "결제 결과까지 걸린 시간" 을 직접 잰다
const paymentResultTime = new Trend('lms_payment_result_time', true);
```

여기서 **SLO(Service Level Objective)**가 나온다. 수업에서는 "목표"라고 짧게 설명하셨다. "빠르면 좋다"가 아니라 **"결제 결과는 95%가 5초 안에"처럼 숫자로 정한 목표**를 두고, 단계마다 지켰는지 판정한다. "한계점을 부하 서비스로 대체, 포기하지 말자. 얼마나 목표에 도달하는지 단계별로 해결"이라는 말이 이 구조를 가리킨다.

`thresholds`에 SLO를 걸어 두면 어긴 단계가 있을 때 k6가 종료 코드 99로 끝난다. 강의 코드 주석대로, **과부하 단계에서 어기는 것은 정상**이다. "몇 명까지 지키나"를 보려고 돌리는 테스트다.

#### 실행

```bash
k6 run k6\lms.js
```

모두 8분 30초가 걸리고, 끝나면 `k6\results\lms.html`에 한글 보고서가 생긴다.

### 8. 프로젝트에 붙일 때: 포트 충돌

수업 마지막에 팀 프로젝트 구조에 대입해 봤다. 바로 문제가 보였다.

| 서버 | 기본 포트 |
|------|-----------|
| Next.js (Front) | **3000** |
| React (Vite) | 5173 |
| Spring (Back) | 8080 |
| MySQL | 3306 |
| Prometheus | 9090 |
| Grafana | **3000** |
| FastAPI (AI 서버) | Spring 에서 HTTP 요청으로 호출 |

Next.js와 Grafana가 둘 다 3000을 쓴다. 강사님은 **Grafana는 그대로 두고 Next의 포트를 바꾸는 것**을 추천하셨다. Next는 `next dev -p 3001`처럼 실행 옵션 하나로 바꿀 수 있지만, Grafana 포트를 바꾸면 팀원 모두가 문서와 북마크의 주소를 기억해서 고쳐야 하기 때문이라고 이해했다.

## 결과 (Result)

### 내 PC에서 돌린 k6 결과

2026-12-23 11:36에 끝난 내 실행 결과다. (8분 35초, 보낸 요청 12,312건, 평균 초당 23.9건)

| 동시 사용자 | 결제 결과 p95 (< 5초) | 실패율 (< 1%) | 강좌 목록 p95 (< 300ms) | 판정 |
|-------------|----------------------|---------------|------------------------|------|
| 5명 | ✓ 4.04초 | ✓ 0.0% | ✓ 11ms | **SLO 지킴** |
| 10명 | ✗ 6.07초 | ✓ 0.0% | ✓ 10ms | SLO 어김 |
| 20명 | ✗ 13.14초 | ✓ 0.0% | ✓ 9ms | SLO 어김 |
| 40명 | ✗ 11.11초 | ✗ 5.4% | ✓ 8ms | SLO 어김 |

| 확인(check) | 성공 | 실패 |
|-------------|------|------|
| 강좌 목록 200 | 1,087 | 0 |
| 수강 신청 201 | 1,087 | 0 |
| 결제하기 202 | 774 | **313** |
| 결제 완료 | 774 | 0 |

슬랙에 공유된 결과도 "5명까지 SLO를 지켰다. 10명에서 처음 어겼다 (결제 결과 p95 7.03초)"였다. 다른 PC에서 돌려도 **같은 지점(10명)에서 무너진다**는 점이 오히려 믿음을 줬다.

### 결과 읽기: 병목은 서버 전체가 아니라 결제 스레드 풀이다

| 관찰 | 해석 |
|------|------|
| 강좌 목록 p95는 40명에서도 8ms | 서버 전체, DB가 느린 게 아니다 |
| 결제 결과만 10명부터 5초를 넘는다 | 결제를 처리하는 `@Async` 스레드 풀이 병목이다 |
| 40명에서 결제하기 313건이 500 | 스레드 8개와 큐 20이 모두 차서 거절(`TaskRejectedException`)됐다 |

숫자로 계산해 보면 설명이 맞아떨어진다. (아래는 강의 코드 주석과 설정값을 바탕으로 한 내 계산이다.)

- 결제 시스템 응답이 3초이므로 스레드 4개(core)는 **초당 약 1.3건**을 처리한다.
- 수강생 한 명이 한 바퀴에 6초쯤 쓰므로 10명이면 초당 약 1.7건의 결제가 들어온다. **처리량보다 많아서 큐가 쌓이기 시작한다.** 그래서 10명에서 처음 무너진다.
- 이상한 점은 **20명(13.14초)보다 40명(11.11초)이 더 빠르다**는 것이었다. `ThreadPoolTaskExecutor`는 큐가 가득 찬 뒤에야 스레드를 core(4) 이상으로 늘린다. 20명에서는 큐가 차기 직전까지 스레드 4개로 버티며 오래 기다리고, 40명에서는 큐가 차서 스레드가 8개로 늘어나 남은 요청은 더 빨리 빠진다. 대신 넘친 요청은 거절된다. 즉, 40명의 p95가 낮은 것은 **좋아진 게 아니라 못 들어온 요청이 통계에서 빠졌기 때문**이다. p95 하나만 보면 안 되고 실패율을 같이 봐야 하는 이유다.

### 이제 "캐시를 왜 썼어요?"에 이렇게 답할 수 있다

| Before | After |
|--------|-------|
| "캐시를 써서 성능을 개선했습니다" | "k6로 동시 사용자를 늘려 보니 10명부터 결제 결과 p95가 6.07초로 SLO 5초를 넘었습니다. 조회 API는 8~11ms로 정상이라 결제 스레드 풀이 병목이었습니다" |
| DB count 컬럼으로 근거 수집 | 코드 변경 없이 Micrometer → Prometheus가 5초마다 수집 |

### 배운 점

- **측정은 앱이, 저장은 Prometheus가, 보기는 Grafana가** 한다. 역할을 나눈 덕분에 앱 코드는 Prometheus를 몰라도 된다.
- **Counter는 `rate()`로, 응답 시간은 평균이 아니라 p95로** 본다.
- **SLO를 먼저 정해야 "느리다"가 판정이 된다.** 숫자 목표가 없으면 13초도 "좀 느리네"로 끝난다.
- 부하 테스트는 통과하려고 하는 게 아니라 **어디서 무너지는지 찾으려고** 한다.
- 아직 Grafana 대시보드 화면을 내 PC에서 끝까지 확인하지 못했다. `prometheus.yml`의 scrape 설정부터 채우고 4줄(부하 테스트) 패널에서 "몇 분째부터 느려졌나"를 다시 볼 예정이다.

## 더 학습하면 좋은 개념

- **SLI / SLO / SLA와 에러 버짓(Error Budget)** — 오늘 쓴 SLO의 바탕이 되는 SRE 개념. "99.9%를 지키면 한 달에 몇 분까지 실패해도 되나"를 계산하면 배포 속도와 안정성 사이의 균형을 숫자로 정할 수 있다.
- **RED / USE 방법론** — 대시보드 2줄(RED: Rate, Errors, Duration)과 5줄(USE: Utilization, Saturation, Errors)의 이름이 여기서 왔다. 무엇을 그릴지 정하는 기준이 된다.
- **Prometheus 히스토그램과 `histogram_quantile`의 오차** — p95가 3.0이 아니라 3.2로 나온 이유. bucket 경계를 어떻게 잡느냐에 따라 정확도가 달라진다. 최근에는 native histogram도 나왔다.
- **ThreadPoolTaskExecutor의 core / queue / max 동작 순서** — 20명보다 40명이 빨랐던 이유의 핵심. 큐 크기와 max 스레드를 바꿔 다시 재 보면 (`k6 run -e REPORT=max16 ...`) 설정의 효과를 숫자로 확인할 수 있다.
- **Pull vs Push 모니터링** — Prometheus는 pull, k6의 remote write는 push다. 짧게 끝나는 배치 작업은 pull로 잡기 어려워 Pushgateway를 쓰는 이유와 연결된다.

## 참고 자료

- [Prometheus 공식 문서 - Overview](https://prometheus.io/docs/introduction/overview/)
- [Prometheus 공식 문서 - Querying basics (PromQL)](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Prometheus 공식 문서 - Query functions (rate, histogram_quantile)](https://prometheus.io/docs/prometheus/latest/querying/functions/)
- [Micrometer 공식 문서 - Prometheus](https://docs.micrometer.io/micrometer/reference/implementations/prometheus.html)
- [Spring Boot 공식 문서 - Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
- [Grafana k6 공식 문서](https://grafana.com/docs/k6/latest/)
- [Grafana k6 공식 문서 - Thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/)
- [Grafana 공식 문서](https://grafana.com/docs/grafana/latest/)
- [Google SRE Book - Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
