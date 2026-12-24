---
layout: post
title: "실패에도 이유가 있다 - REST API 설계와 ResponseEntity로 상태 코드 골라 보내기"
date: 2026-12-15 10:00:00 +0900
series: "REST API"
categories: [Spring]
tags: [spring, rest-api, responseentity, http-status, restcontroller]
mermaid: true
module: "Module 4"
---

## 들어가며 (Situation)

모듈 2에서는 `@Controller`가 Thymeleaf 화면(HTML)을 직접 만들어 돌려줬다. 모듈 3에서는 프론트(React, Next.js)와 백엔드를 나누기 때문에, 백엔드는 화면 대신 **JSON 데이터와 상태 코드**만 돌려준다. ([프론트·백엔드 분리 글]({{ site.baseurl }}/2026/11/25/react-frontend-backend-separation-props/) 참고)

이번 강의(`14_RestAPI/module01-rest-api`)의 실습 주제는 **공연 티켓 예매 API**다. 시나리오는 이렇다.

> 20시 정각 티켓 오픈. A-1 좌석을 수만 명이 동시에 누른다. 성공하는 사람은 단 한 명이다.

DB 없이 컨트롤러 안의 `List<ReservationDTO>`가 DB 역할을 한다. "DB가 없어도 API는 먼저 만들 수 있다"는 것이 강의 코드의 첫 메시지다.

## 문제 상황 (Task)

화면을 서버가 그리지 않으면, 프론트는 **응답만 보고** 다음 화면을 정해야 한다. 그런데 처음 코드는 이랬다.

- 없는 예매 번호(999)로 조회 → `.toList().get(0)`에서 `IndexOutOfBoundsException` → Spring이 **500**을 보냄
- 프론트는 500을 받으면 "서버 점검 중입니다"를 띄운다. 하지만 진짜 상황은 "그런 예매는 없다"이다.

강의 코드 주석에 적힌 버그 제보가 핵심을 정리한다.

> "없는 예매 번호(999)로 조회했더니 500이 와요. 서버가 고장 난 건가요?"

정리하면 과제는 두 가지다.

1. URI와 HTTP 메서드를 **REST 규칙**대로 설계한다.
2. 성공과 실패를 **이유별로 다른 상태 코드**로 알려서, 프론트가 알맞은 화면을 고를 수 있게 한다.

## 해결 과정 (Action)

### 1. REST 설계 규칙 - URI는 명사, 메서드는 동사

`/getReservation`, `/doReserve`, `/cancelReservation`처럼 URI에 동사를 넣지 않는다. **URI는 "무엇을"(자원)**, **HTTP 메서드는 "어떻게"(행위)**를 맡는다.

| 하고 싶은 일 | 메서드 | URI | 성공 시 | 실패 시 |
|---|---|---|---|---|
| 예매 목록 | GET | `/entity/reservations` | 200 OK | - |
| 예매 상세 | GET | `/entity/reservations/{no}` | 200 OK | 404 Not Found |
| 예매하기 | POST | `/entity/reservations` | 201 Created + Location | 409 Conflict |
| 좌석 변경 | PUT | `/entity/reservations/{no}` | 200 OK | 404, 409 |
| 예매 취소 | DELETE | `/entity/reservations/{no}` | 204 No Content | 404 |

같은 URI(`/entity/reservations/{no}`)가 메서드에 따라 조회·변경·취소로 갈린다. 이게 REST가 말하는 "자원 중심" 설계다.

### 2. 전체 흐름

```mermaid
sequenceDiagram
    participant F as 프론트 (React)
    participant C as ResponseController
    participant L as List (DB 역할)
    F->>C: POST /entity/reservations {seat:"A-1", ...}
    C->>L: isSeatTaken("A-1")?
    alt 이미 팔린 좌석
        C-->>F: 409 Conflict + ResponseMessage
        Note over F: "이미 선택된 좌석입니다" + 배치도 새로고침
    else 빈 좌석
        C->>L: add(no, reservedAt 채워서)
        C-->>F: 201 Created, Location: /entity/reservations/5
        Note over F: Location 주소로 예매 완료 화면 이동
    end
```

### 3. ResponseEntity - 상태 코드·헤더·바디를 직접 고른다

`@RestController` 메서드가 객체를 그냥 반환하면 항상 200이다. 실패 이유를 상태 코드로 표현하려면 **`ResponseEntity`**로 응답 전체를 제어해야 한다. 강의 코드에는 만드는 방법이 세 가지 나온다.

```java
// 강의 코드 - 방법 1. 생성자 : (바디, 헤더, 상태코드)
return new ResponseEntity<>(responseMessage, headers, HttpStatus.OK);

// 방법 2. 메서드 체이닝 (가장 많이 쓰인다)
return ResponseEntity.ok().headers(headers).body(new ResponseMessage(200, "조회 성공~~", responseMap));

// 방법 3. status()로 상태 코드 직접 지정 - 실패 응답에 사용
return ResponseEntity.status(HttpStatus.NOT_FOUND)
        .body(new ResponseMessage(404, reservationNo + "번 예매 내역은 존재하지 않습니다.", null));
```

| 방법 | 장점 | 언제 |
|---|---|---|
| `new ResponseEntity<>(body, headers, status)` | 세 요소가 한눈에 보인다 | 헤더를 직접 만들 때 |
| `ResponseEntity.ok()...body()` | 읽기 쉽고 짧다 | 대부분의 성공 응답 |
| `ResponseEntity.status(...).body()` | 어떤 코드든 지정 | 404, 409 같은 실패 응답 |

헤더의 `Content-Type: application/json; charset=UTF-8`은 직접 설정했지만, 강의 주석대로 JSON 응답이면 Spring이 알아서 넣어 준다. 직접 다룰 일은 이미지처럼 JSON이 아닌 응답을 보낼 때 정도다.

### 4. 500 → 404 : "없다"는 고장이 아니다

`get(0)` 대신 `Optional`로 꺼내고, 비어 있으면 404를 보낸다.

```java
// 강의 코드
Optional<ReservationDTO> foundReservation = findReservation(reservationNo);
if (foundReservation.isEmpty()) {
    return ResponseEntity.status(HttpStatus.NOT_FOUND)
            .body(new ResponseMessage(404, reservationNo + "번 예매 내역은 존재하지 않습니다.", null));
}
```

핵심은 **실패도 약속한 모양(`ResponseMessage`)으로 보낸다**는 점이다. 프론트는 성공이든 실패든 `message`를 꺼내 바로 띄울 수 있다.

### 5. 409 Conflict : 같은 "실패"라도 이유가 다르다

A-1을 놓친 수만 명에게 어떤 코드를 보낼지가 이번 강의의 하이라이트였다.

| 보낸 코드 | 프론트가 띄우는 안내 | 맞는가? |
|---|---|---|
| 500 Internal Server Error | "서버 점검 중입니다" | ❌ 서버는 멀쩡하다 |
| 404 Not Found | "없는 좌석입니다" | ❌ 좌석은 분명 있다 |
| **409 Conflict** | "이미 선택된 좌석입니다" + 배치도 새로고침 | ✅ |

409는 "요청 자체는 올바르지만, **지금 서버의 상태와 충돌**해서 처리할 수 없다"는 뜻이다. ([RFC 9110 - 409 Conflict](https://www.rfc-editor.org/rfc/rfc9110.html#name-409-conflict)) 좌석 변경(PUT)에서도 같은 함수를 재사용하는데, 이때는 **자기 자신의 예매는 빼고** 검사한다.

```java
// 강의 코드 - exceptNo : 좌석 변경 시 자기 자신은 제외
private boolean isSeatTaken(String seat, int exceptNo) {
    return seat != null && reservations.stream()
            .anyMatch(r -> r.getNo() != exceptNo && seat.equals(r.getSeat()));
}
```

A-1 예매자가 A-1로 "변경" 요청을 보냈는데 409가 나면 이상하니까, 이 `exceptNo`가 필요하다.

### 6. 201 Created + Location, 204 No Content

생성·수정·삭제는 성공 코드도 다르다.

| 코드 | 의미 | 바디 | 강의 코드 |
|---|---|---|---|
| 200 OK | 성공, 결과를 돌려준다 | 있음 | 조회, 좌석 변경 |
| 201 Created | **새 자원이 생겼다** | 없어도 됨 | `ResponseEntity.created(URI).build()` |
| 204 No Content | 성공, 더 돌려줄 게 없다 | 없음 | `ResponseEntity.noContent().build()` |

201은 `Location` 헤더에 **새로 만든 자원의 주소**(`/entity/reservations/5`)를 담는다. 프론트는 그 주소로 바로 조회하거나 완료 화면으로 이동할 수 있다. 수정에는 201을 쓰지 않는다(새로 생긴 게 아니니까).

바디가 있을 수도 없을 수도 있어서, POST/PUT/DELETE의 반환 타입은 `ResponseEntity<?>`(와일드카드)로 열어 두었다.

### 7. @RequestBody와 "key 이름 약속"

```java
public ResponseEntity<?> reserve(@RequestBody ReservationDTO newReservation)
```

JSON 바디는 Jackson이 DTO로 바꿔 준다. 이때 **JSON key와 DTO 필드명이 다르면 에러 없이 `null`이 들어온다.** 조용히 틀리기 때문에, 프론트와 key 이름을 먼저 약속하는 게 중요하다. 이 약속을 문서로 만든 것이 다음 글의 Swagger다.

### 8. 공통 응답 템플릿 - ResponseMessage

```java
// 강의 코드
public class ResponseMessage {
    private int httpStatusCode;
    private String message;
    private Map<String, Object> data;   // 실패 시 null
}
```

여러 개발자가 API를 각자 만들면 응답 모양이 제각각이 된다. 공통 템플릿을 두면 프론트는 **모든 API를 같은 방식으로 파싱**할 수 있다.

### 시행착오 / 짚고 갈 점

- **`.get(0)`의 함정**: 데이터가 있을 때만 테스트하면 안 보인다. "없는 번호"로 꼭 호출해 봐야 500이 드러난다.
- **비밀번호가 목록에 그대로 나간다**: `ReservationDTO`의 `pwd`(비회원 확인용)가 `GET /entity/reservations` 응답에 그대로 포함된다. 요청 DTO와 응답 DTO를 나누거나 `@JsonIgnore` 등으로 숨기는 게 맞다. (강의 범위 밖이라 코드엔 반영 안 됨)
- **동시성은 아직 아님**: `ArrayList`는 여러 요청이 동시에 쓰면 안전하지 않다. 강의 주석대로 진짜 티켓팅은 DB 잠금(Lock) 등으로 "한 명만 성공"을 보장한다. 이번엔 "실패를 어떤 코드로 알릴지"에 집중했다.

## 결과 (Result)

| 상황 | Before | After |
|---|---|---|
| 없는 예매 조회 | 500 (`IndexOutOfBoundsException`) | **404** + "N번 예매 내역은 존재하지 않습니다." |
| 이미 팔린 좌석 예매 | (검사 없음) | **409** + "A-1 좌석은 이미 예매되었습니다." |
| 예매 성공 | - | **201** + `Location` 헤더 |
| 예매 취소 | - | **204** (바디 없음) |
| 응답 모양 | API마다 다름 | `ResponseMessage` 하나로 통일 |

배운 점

- **상태 코드는 프론트가 "어떤 화면을 보여줄지" 정하는 신호**다. 500을 남발하면 프론트는 사용자에게 거짓말을 하게 된다.
- 같은 실패라도 "없다(404)"와 "충돌(409)"은 다르다.
- 성공도 200 하나가 아니다. 생성은 201, 바디 없는 성공은 204.

## 더 학습하면 좋은 개념

- **`@RestControllerAdvice` + `@ExceptionHandler`** — 지금은 메서드마다 404를 직접 만든다. 예외를 던지고 한곳에서 상태 코드로 바꾸면 중복이 사라진다. ([모듈 2 예외 처리 글]({{ site.baseurl }}/2026/11/02/spring-mvc-exception-handler-interceptor/)의 REST 버전)
- **RFC 9457 Problem Details (`ProblemDetail`)** — Spring이 지원하는 표준 에러 응답 형식. 직접 만든 `ResponseMessage`와 비교해 보면 좋다.
- **PUT vs PATCH와 멱등성** — PUT은 전체 교체, PATCH는 일부 변경. 같은 요청을 여러 번 보내도 결과가 같은지(멱등) 메서드별로 정리해 두면 재시도 설계에 쓰인다.
- **비관적/낙관적 락** — 20시 정각 A-1 경쟁을 진짜로 한 명만 성공시키는 방법.
- **요청/응답 DTO 분리** — `pwd` 노출 같은 문제를 구조적으로 막는다.

## 참고 자료

- [Spring Framework - ResponseEntity](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/responseentity.html)
- [Spring Framework - @RequestBody](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/requestbody.html)
- [RFC 9110 - HTTP Semantics (Status Codes)](https://www.rfc-editor.org/rfc/rfc9110.html#name-status-codes)
- [MDN - HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status)
