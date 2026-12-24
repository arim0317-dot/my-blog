---
layout: post
title: "화면 없이 API를 테스트하는 3가지 방법 - Swagger, Postman, .http 파일 비교"
date: 2026-12-15 11:00:00 +0900
series: "REST API"
categories: [Spring]
tags: [spring, swagger, springdoc, postman, http-client]
mermaid: true
module: "Module 4"
---

## 들어가며 (Situation)

[앞 글]({{ site.baseurl }}/2026/12/15/rest-api-responseentity-status-code/)에서 예매 API를 만들었다. 그런데 백엔드만 따로 만들면 **화면이 없다.** 브라우저 주소창으로는 GET밖에 못 보내고, POST로 JSON 바디를 보내거나 PUT, DELETE를 보낼 방법이 없다.

강의에서는 API를 테스트하는 방법을 세 가지 배웠다.

1. **Swagger**
2. **Postman**
3. **.http 파일**

## 문제 상황 (Task)

- 프론트 화면이 완성되기 전에 API가 제대로 동작하는지 확인해야 한다.
- 프론트, 기획자, QA가 "어떤 URI에 무엇을 보내면 무엇이 오는지" 알아야 한다. 즉 **API 명세서**가 필요하다.
- 404, 409처럼 실패 응답도 직접 만들어서 확인해야 한다.

## 해결 과정 (Action)

### 한눈에 비교

| 항목 | Swagger (springdoc) | Postman | .http 파일 |
|---|---|---|---|
| 어디서 | 브라우저 (`/swagger-ui/index.html`) | 별도 앱 | IntelliJ 에디터 안 |
| 설치 | 의존성 1줄 | 앱 설치 + 계정 | IntelliJ 내장 |
| 명세서 역할 | ✅ 코드에서 **자동 생성** | 컬렉션을 공유하면 일부 | ❌ |
| 코드와 같이 버전 관리 | 코드 자체가 명세 | 워크스페이스(클라우드)에 저장 | ✅ 프로젝트 폴더의 텍스트 파일 |
| 시나리오 순서대로 실행 | 불편 | 컬렉션 러너 | 위에서부터 차례로 |
| 주 사용자 | 프론트·기획·QA | 백엔드·QA | 백엔드 본인 |

```mermaid
flowchart LR
    Code[Controller 코드<br/>+ @Operation, @Schema] -->|springdoc가 읽음| Spec[OpenAPI 명세 JSON]
    Spec --> UI[Swagger UI<br/>/swagger-ui/index.html]
    UI -->|Try it out| API[예매 API]
    PM[Postman] -->|직접 작성한 요청| API
    HTTP[.http 파일] -->|IntelliJ ▶ 실행| API
```

### 1. Swagger - 코드가 곧 명세서

강의 프로젝트는 `springdoc-openapi-starter-webmvc-ui`를 의존성에 추가했다. Spring Boot 4.2.0 프로젝트라 springdoc **3.x**(3.2.1)를 썼다.

```groovy
// 강의 코드 - build.gradle
implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:3.2.1'
```

명세서 제목 같은 정보는 `OpenAPI` 빈으로 등록한다.

```java
// 강의 코드 - SwaggerConfig
@Bean
public OpenAPI openAPI() {
    return new OpenAPI()
            .components(new Components())
            .info(new Info()
                    .title("예매 API 명세서")
                    .description("기획자, QA, 프론트, 백엔드 개발자들이 확인하는 명세서")
                    .version("v.1.0.0"));
}
```

이제 `http://localhost:8080/swagger-ui/index.html`에 들어가면 컨트롤러를 읽어서 만든 명세서가 보인다. 설명 문구는 어노테이션으로 붙인다.

| 어노테이션 | 붙이는 곳 | 역할 |
|---|---|---|
| `@Tag(name, description)` | 컨트롤러 | API 묶음 이름 ("예매 도메인 API") |
| `@Operation(summary, description)` | 메서드 | API 한 줄 요약 + 설명 |
| `@ApiResponses` / `@ApiResponse` | 메서드 | **가능한 응답 케이스**(200, 404, 409, 500)와 각 응답 모양 |
| `@Parameter(description, example)` | 파라미터 | `{reservationNo}`에 대한 설명과 예시 값 |
| `@Schema(description, example, accessMode)` | DTO 클래스/필드 | 필드 설명, 예시 값, 읽기 전용 여부 |

특히 `@ApiResponses`가 중요하다. 앞 글에서 정한 "실패도 이유별로 다른 코드"를 **명세서에 미리 적어 두는 것**이라, 프론트는 코드를 열어 보지 않고도 409가 올 수 있다는 걸 안다.

```java
// 강의 코드 (일부)
@ApiResponses(value = {
    @ApiResponse(responseCode = "201", description = "예매 성공 (Location 헤더 포함)", content = @Content(schema = @Schema(hidden = true))),
    @ApiResponse(responseCode = "409", description = "이미 예매된 좌석", content = @Content(schema = @Schema(implementation = ResponseMessage.class)))
})
@PostMapping("/reservations")
public ResponseEntity<?> reserve(@RequestBody ReservationDTO newReservation) { ... }
```

`ReservationDTO`의 `no`와 `reservedAt`에는 `accessMode = Schema.AccessMode.READ_ONLY`를 줬다. 이 두 값은 **서버가 채우는 값**이라, Swagger가 만드는 POST 요청 예시에서 빠진다. 프론트가 "예매 번호도 보내야 하나?" 헷갈리지 않게 해 준다.

`application.yaml`로 UI 편의 기능도 켰다.

```yaml
# 강의 코드
springdoc:
  swagger-ui:
    filter: true                   # 상단 검색창 (태그 이름으로 API 찾기)
    display-request-duration: true # Execute 후 응답까지 걸린 시간 표시
    doc-expansion: list            # 처음 열 때 API 목록만 펼쳐서 보여준다
```

#### 덤: Swagger UI 디자인 바꾸기

Swagger UI 화면은 라이브러리(jar) 안에 있어서 직접 고칠 수 없다. 강의 프로젝트는 그 화면이 불러오는 **`index.css` 요청만 가로채서** 프로젝트의 CSS로 바꿨다.

```java
// 강의 코드 - WebConfig
registry.addResourceHandler("/swagger-ui/index.css")
        .addResourceLocations("classpath:/static/");
```

`/swagger-ui/**`(springdoc 매핑)보다 `/swagger-ui/index.css`가 **더 구체적인 패턴**이라 Spring이 이쪽을 먼저 고른다. GET은 파랑, POST는 초록, PUT은 주황, DELETE는 빨강처럼 메서드별 색을 CSS 변수로 정해 두었다.

### 2. Postman - 별도 앱의 API 클라이언트

Postman은 메서드, URL, 헤더, 바디를 입력해서 요청을 보내는 데스크톱 앱이다. 강의 폴더에는 `postman/` 폴더와 `.postman/resources.yaml`(워크스페이스 연결 파일)이 생겨 있었다. 요청들을 **컬렉션**으로 묶어 저장하고, 팀 워크스페이스로 공유할 수 있다.

Swagger와 다른 점은 **명세서가 아니라 "요청 보관함"**이라는 것이다. 코드가 바뀌어도 Postman 요청은 자동으로 바뀌지 않는다.

### 3. .http 파일 - 코드 옆에 두는 요청 스크립트

IntelliJ에는 HTTP Client가 내장되어 있다. `.http` 파일에 요청을 적고 옆의 ▶ 버튼을 누르면 된다. 15강(Spring Event/Async) 프로젝트는 아예 실습 순서를 `.http` 파일로 줬다.

{% raw %}
```http
### 1. 결제하기 -> 202 Accepted
POST http://localhost:8080/payments?enrollmentId=1&amount=100000

> {% client.global.set("paymentId", response.body.paymentId); %}

### 2. 3초 뒤 결제 조회
GET http://localhost:8080/payments/{{paymentId}}
```

- `###`로 요청을 구분한다.
- `> {% ... %}` 응답 핸들러로 응답 값(`paymentId`)을 변수에 저장하고, 다음 요청에서 `{{paymentId}}`로 꺼내 쓴다.
{% endraw %}
- 텍스트 파일이라 **git에 코드와 함께 올라간다.** 실행 결과는 `.idea/httpRequests/`에 시각별 파일로 남는다.

마지막 특징 덕분에, 15강 글에서는 내가 실제로 보낸 요청의 응답 시간 기록을 그대로 근거로 쓸 수 있었다.

### 어떤 걸 언제 쓰나

```mermaid
flowchart TD
    Q{누가 보나?} -->|프론트·기획·QA에게 명세 공유| S[Swagger]
    Q -->|나 혼자 개발 중 확인| R{시나리오가 순서대로 이어지나?}
    R -->|예: 결제 → 조회 → 장애 모드 → 재결제| H[.http 파일]
    R -->|요청을 모아 팀과 공유, 반복 실행| P[Postman]
```

## 결과 (Result)

| 확인하고 싶은 것 | Swagger | Postman | .http |
|---|---|---|---|
| 409 (이미 팔린 좌석) 재현 | A-1로 Try it out | Body에 A-1 | 요청 2개를 연달아 |
| 201의 `Location` 헤더 확인 | 응답 헤더 영역 | Headers 탭 | 응답 패널 |
| 명세서 공유 | URL 하나 | 컬렉션 공유 | 파일 공유 |

배운 점

- **Swagger는 테스트 도구이자 명세서**다. `@ApiResponses`에 실패 케이스까지 적어 두면 프론트와의 약속이 문서로 남는다.
- **.http 파일은 시나리오를 코드처럼 관리**한다. 앞 요청의 응답을 변수로 넘길 수 있어 "결제 → 조회" 같은 흐름 실습에 잘 맞는다.
- 셋은 경쟁 관계가 아니라 **보는 사람이 다르다.**

## 더 학습하면 좋은 개념

- **OpenAPI Specification** — Swagger UI가 보여 주는 JSON(`/v3/api-docs`)의 표준. 이 파일로 프론트용 클라이언트 코드를 자동 생성할 수도 있다.
- **Spring REST Docs** — 테스트가 통과해야 문서가 만들어지는 방식. 어노테이션 기반 Swagger와 장단점이 반대다.
- **운영 환경에서 Swagger 끄기** — `springdoc.api-docs.enabled=false` 등. 명세가 공개되면 공격 표면이 된다.
- **HTTP Client 환경 파일(`http-client.env.json`)** — 로컬/개발 서버 주소를 바꿔 가며 같은 `.http` 파일을 재사용하는 방법.

## 참고 자료

- [springdoc-openapi 공식 문서](https://springdoc.org/)
- [Swagger Core - Annotations](https://github.com/swagger-api/swagger-core/wiki/Swagger-2.X---Annotations)
- [OpenAPI Specification](https://spec.openapis.org/oas/latest.html)
- [IntelliJ IDEA - HTTP Client](https://www.jetbrains.com/help/idea/http-client-in-product-code-editor.html)
- [Postman Docs](https://learning.postman.com/docs/introduction/overview/)
