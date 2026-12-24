---
layout: post
title: "useEffect 없이 데이터를 가져온다 - Next.js 서버 컴포넌트 fetch vs CSR, loading·error, 포켓몬 도감"
date: 2026-12-14 08:40:00 +0900
series: "Next.js"
categories: [Next.js]
tags: [nextjs, data-fetching, async-component, loading, error-boundary]
mermaid: true
module: "Module 3"
---

## 들어가며 (Situation)

React 수업의 `06_fetch.jsx`는 데이터를 가져오려고 `useState([])` + `useEffect(..., [])` + `if (users.length === 0) return <h3>불러오는 중...</h3>`을 썼다. ([React fetch 글]({{ site.baseurl }}/2026/11/26/react-fetch-useeffect-api-call-flow/)) Next.js 챕터 `03_fetching`은 같은 화면을 **훨씬 짧은 코드**로 만든다.

```tsx
// Next.js 서버 컴포넌트의 방식 (수업 주석)
export default async function Page() {
    const res = await fetch(url);
    const users: User[] = await res.json();
    return ...
}
```

이 글은 **"같은 회원 목록 화면인데, 브라우저가 받는 HTML이 어떻게 다른가"** 를 직접 확인하고, `loading.tsx`/`error.tsx`, 그리고 React 포켓몬 도감을 Next.js로 옮기는 부분을 정리한다.

> 이 글의 출력은 수업 프로젝트 `next-app-skeleton`(Next.js 16.4.6, React 19.3.1, TypeScript 7.0.2)을 scratchpad에 복사해 `next build`/`next start`로 띄우고 HTTP 요청을 보내 얻은 결과다. 수업 폴더의 `fetching/page.tsx`와 `pokemon/[id]/page.tsx`는 TODO 상태여서, 확인에 필요한 코드만 복사본에서 채웠다. 회원 목록과 포켓몬 데이터는 실제 `jsonplaceholder`, `PokeAPI`를 호출했다. 브라우저 화면은 확인하지 못했다.

## 문제 상황 (Task)

| 질문 | 확인 방법 |
|------|------|
| 서버 컴포넌트 fetch와 CSR(`useEffect`) 페이지의 응답 HTML은 어떻게 다른가? | 두 페이지의 HTML에서 회원 이름 검색 |
| `loading.tsx`는 어떤 역할을 하나? | 코드 구조와 응답 확인 |
| `fetch`는 404/500에도 에러를 던지지 않는다는데? | `res.ok` 확인 코드 작성 |
| `useState([])`를 TS에서 쓰면? | `tsc`로 타입 검사 |
| 없는 포켓몬 번호는 404가 되나? | 실제 요청 |

## 해결 과정 (Action)

### 1. 실험: 같은 화면, 다른 HTML

`/fetching`(서버 컴포넌트에서 `await fetch`)과 `/fetching/csr`(`'use client'` + `useState` + `useEffect`)의 응답 HTML을 비교했다.

| | `/fetching` (서버 fetch) | `/fetching/csr` (CSR) |
|------|------|------|
| HTML에 `Leanne Graham` (첫 회원 이름) | **있음** | **없음** |
| 회원 카드(`class="card"`) 수 | **10개** | 0개 |
| HTML 속 문구 | 회원 정보 | `불러오는 중... (useEffect 방식)` |

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant S as Next 서버
    participant A as jsonplaceholder
    Note over B,A: /fetching (서버 컴포넌트)
    B->>S: GET /fetching
    S->>A: fetch(/users)
    A-->>S: 회원 10명
    S-->>B: 회원이 채워진 HTML
    Note over B,A: /fetching/csr (클라이언트 컴포넌트)
    B->>S: GET /fetching/csr
    S-->>B: "불러오는 중..." HTML + JS
    B->>A: fetch(/users) (브라우저가 직접)
    A-->>B: 회원 10명
    B->>B: 상태 변경 → 리렌더링
```

수업 주석이 정리한 서버 fetch의 장점 세 가지가 이 결과와 연결된다.

1. **데이터가 채워진 HTML이 브라우저에 도착** → 페이지 소스 보기로 확인 가능, SEO에 유리
2. API 주소, 인증 키 등이 **브라우저에 노출되지 않음**
3. 데이터 요청 코드가 브라우저로 전송되지 않음 → JS 용량 감소

세 번째를 빌드된 브라우저용 JS 17개에서 `jsonplaceholder.typicode.com/users`를 검색해서 확인했다. **딱 1개 파일**에만 있었고, 그것이 CSR 페이지다. 서버 컴포넌트가 하는 같은 호출은 브라우저 JS에 없다. (같은 검색을 `createTodo`로 했을 때도 0개였다. 서버에서만 쓰이는 코드는 브라우저로 가지 않는다.)

수업의 코드 비교는 이렇다.

| React(`06_fetch.jsx`) | Next.js 서버 컴포넌트 |
|------|------|
| `useState([])` 로 빈 값 시작 | 필요 없음 |
| `useEffect(..., [])` 마운트 때 요청 | 필요 없음 (`await`로 바로) |
| 의존성 배열, 무한 요청 주의 | 필요 없음 |
| `if (users.length === 0) return 로딩` | `loading.tsx`가 대신 |

CSR이 쓸모없다는 뜻은 아니다. 수업 주석은 CSR이 어울리는 경우를 **로그인한 사용자만 보는 화면, 실시간으로 자주 바뀌는 데이터, 검색엔진 노출이 필요 없는 관리자 화면**이라고 정리한다.

### 2. fetch는 404, 500에도 에러를 던지지 않는다

수업 TODO 2: "`fetch`는 404, 500 응답에도 에러를 던지지 않는다. `res.ok`로 확인해서 직접 `throw`하자."

```tsx
// 예시 코드 (수업 TODO를 채운 복사본)
const res = await fetch('https://jsonplaceholder.typicode.com/users');
if (!res.ok) throw new Error('회원 목록 요청 실패: ' + res.status);
const users: User[] = await res.json();
```

`fetch`는 네트워크가 끊기는 등 **통신 자체가 실패**해야 에러를 던지고, 서버가 404/500을 응답하는 것은 "응답이 왔다"로 취급한다. 그래서 `res.ok`(상태 코드 200~299) 확인이 필요하다. 이 `throw`가 곧 `error.tsx`를 띄우는 신호다. (JS fetch 글에서 같은 내용을 다뤘다.)

### 3. loading.tsx와 error.tsx: 파일 하나가 한 가지 상태를 맡는다

| 파일 | 역할 | 규칙 |
|------|------|------|
| `loading.tsx` | `page.tsx`가 `await`로 기다리는 동안 보여줄 화면 | 하위 폴더의 페이지에도 적용 |
| `error.tsx` | 에러가 `throw`되면 페이지 대신 보여줄 화면 | **반드시 클라이언트 컴포넌트** (`'use client'`), props로 `error`, `reset` |

`loading.tsx`는 내부적으로 `page.tsx`를 `<Suspense fallback={<Loading/>}>`으로 감싼 것과 같다. React 수업의 `if (users.length === 0) return ...` 한 줄이 **파일 하나**로 바뀐 셈이다. `error.tsx`는 에러가 나도 앱 전체가 멈추지 않고 **그 영역만 에러 화면**으로 바뀌며(Navbar는 그대로), `reset()`으로 다시 시도한다. 클라이언트 컴포넌트여야 하는 이유는 "다시 시도" 버튼 같은 상호작용 때문이다.

수업 코드는 `loading.tsx`를 확인하려고 페이지에 `await new Promise(r => setTimeout(r, 1000))`로 1초 지연을 일부러 넣는다. ("실제 코드에서는 사용하지 않는다"고 주석에 있다.)

### 4. TypeScript가 바꾼 부분: `useState([])`는 `never[]`

수업의 CSR 페이지는 `useState([])`로 시작하는데, TS 환경에서는 `tsc`가 에러를 낸다. 수업 TODO 1의 상황을 그대로 검사했다.

```text
csr/page.tsx(31,22): error TS2345: Argument of type 'User[]' is not assignable to parameter of type 'SetStateAction<never[]>'.
  Type 'User' is not assignable to type 'never'.
csr/page.tsx(44,41): error TS2339: Property 'id' does not exist on type 'never'.
```

TS는 `[]`만 보고 "아무것도 넣을 수 없는 배열(`never[]`)"로 추론한다. **제네릭으로 타입을 알려줘야** 한다.

```tsx
const [users, setUsers] = useState<User[]>([]);   // 수업 TODO 1의 정답
```

고친 뒤 `tsc --noEmit`이 에러 없이 통과했다. [TypeScript 제네릭 글]({{ site.baseurl }}/2026/12/14/typescript-alias-union-intersection-generic/)에서 배운 `<T>`가 `useState<User[]>`로 바로 쓰이는 지점이다. 또 `lib/users.ts`는 API 응답 전체가 아니라 **화면에서 쓰는 속성만** 타입으로 정의한다(수업 주석 "화면에서 사용하는 속성만 타입으로 정의해도 된다").

### 5. 포켓몬 도감: "state"가 "URL"이 된다

React의 포켓몬 도감과 Next.js 버전을 수업 주석이 비교해 둔다.

| React (`07_pokemon.jsx`) | Next.js (`pokemon/[id]/page.tsx`) |
|------|------|
| `const [id, setId] = useState(1)` | **URL이 상태**이다 (`/fetching/pokemon/[id]`) |
| `useEffect(() => { fetch... }, [id])` | 서버 컴포넌트에서 `await fetch` |
| 이전/다음 버튼 `onClick` → `setId` | `Link`로 주소 이동 |
| `ignore` 플래그로 이전 요청 결과 무시 | **필요 없다** (서버에서 완성된 화면만 전달) |
| 새로고침하면 다시 1번부터 | 주소가 남아 있으므로 그대로, 링크 공유 가능 |

[React 경쟁 상태 글]({{ site.baseurl }}/2026/11/26/react-pokedex-race-condition/)에서 문제였던 "느린 응답이 나중에 도착해 덮어쓰는" 현상이, 번호가 **URL에 들어가서** 요청마다 독립된 페이지가 되기 때문에 자연스럽게 사라진다. `/fetching/pokemon/25`를 요청하면 응답에 `pikachu`가 들어 있었다(200). 코드는 동적 라우트 글의 `params` 패턴과 같다.

```tsx
const { id } = await params;
const res = await fetch('https://pokeapi.co/api/v2/pokemon/' + id);
if (res.status === 404) notFound();              // 없는 번호는 404 화면
const pokemon: Pokemon = await res.json();
```

### 6. 함정: 없는 번호가 "404"인데 상태 코드는 200이다

앞 글에서 `/routing/posts/100`은 상태 코드까지 **404**였다. 그런데 포켓몬 페이지에서 없는 번호를 요청한 결과는 달랐다.

| 요청 | 상태 코드 | 본문의 `404 NOT FOUND` | `noindex` 메타 |
|------|:---:|:---:|:---:|
| `/routing/posts/100` | **404** | 있음 | 있음 |
| `/fetching/pokemon/99999` | **200** | 있음 | 있음 |

두 경로 모두 `notFound()`를 호출하는데 포켓몬 쪽만 **상태 코드가 200**이다. 원인은 같은 폴더(`/fetching`)에 있는 **`loading.tsx`** 였다. 설치된 Next.js 공식 문서(`loading.js` → "Status codes")의 설명은 이렇다. *"스트리밍 페이지 응답은 `200` 상태 코드로 시작한다. 초기 응답 헤더가 나머지 응답의 상태를 정한다."* 그리고 404 페이지가 스트리밍되는 경우 `<meta name="robots" content="noindex">`를 함께 내려 검색엔진이 그 URL을 색인하지 않게 한다. 실제로 본문에 `noindex`가 들어 있었다.

즉 `loading.tsx`로 먼저 로딩 화면을 보내기 시작한 뒤에는 `notFound()`가 나와도 **상태 코드를 바꿀 수 없다.** 화면은 404인데 HTTP 상태는 200인 이 상황은 모니터링이나 SEO에서 혼란을 줄 수 있다. 사용자 화면에는 문제가 없지만, 알고 있어야 하는 차이다.

### 7. 시행착오

- 수업 폴더의 `fetching/page.tsx`는 `const users: User[] = [];`로 비어 있었다. 수업에서 이 부분을 채우는 시간이라서, 확인용으로 복사본에서만 채웠다. 수업 폴더의 파일은 수정하지 않았다.
- 포켓몬 페이지의 404를 처음에는 "당연히 404 상태 코드"라고 예상했다. 실제로 요청해 보니 200이어서 이유를 찾았다. `/routing/posts/100`과 비교해서 `loading.tsx`가 원인이라는 가설을 세웠고, 공식 문서에서 같은 설명을 확인했다.
- `fetch`가 서버에서 캐시되는지가 궁금했다. 설치된 문서에는 "`fetch` 요청은 **기본적으로 캐시되지 않으며** 완료될 때까지 페이지 렌더링을 막는다"고 되어 있었다. 수업의 `cache: 'force-cache'` 같은 옵션은 다음 글(렌더링 전략)에서 다룬다.

## 결과 (Result)

| 확인한 것 | 서버 fetch (`/fetching`) | CSR (`/fetching/csr`) |
|------|------|------|
| 응답 HTML에 회원 이름 | **있음 (카드 10개)** | 없음 (`불러오는 중...`) |
| 브라우저용 JS에 API 주소 | 없음 | **있음** (1개 파일) |
| 필요한 React 훅 | 없음 | `useState`, `useEffect` |

| 그 밖의 확인 | 결과 |
|------|------|
| `useState([])` | `never[]` 에러 → `useState<User[]>([])`로 해결 |
| `/fetching/pokemon/25` | 200, `pikachu` |
| `/fetching/pokemon/99999` | **상태 코드 200** + 본문은 404 화면 (`loading.tsx`로 스트리밍이 시작됐기 때문) |

- Next.js의 서버 컴포넌트 fetch는 **코드는 짧고, 브라우저가 받는 HTML은 완성본**이다.
- 로딩·에러 처리는 `if`가 아니라 **`loading.tsx` / `error.tsx` 파일**이 맡는다.

## 더 학습하면 좋은 개념

- **`Suspense`와 스트리밍** — `loading.tsx`가 내부적으로 쓰는 장치다. 다음 글에서 직접 사용해 본다.
- **Next.js 캐싱 (`use cache`, `revalidate`)** — 설치된 문서는 `fetch`가 기본으로 캐시되지 않는다고 설명한다. 이전 버전 설명과 다르다는 점을 확인하며 학습하면 좋다.
- **`next/image`** — 수업의 `PokemonCard`는 일반 `<img>`를 쓴다. 이미지 최적화를 제공하는 `Image` 컴포넌트와 비교해 볼 만하다.
- **데이터 계층 분리 (`lib/` 함수화)** — `fetch` 코드를 `lib`의 함수로 빼면 여러 페이지에서 재사용하고 타입도 한 곳에서 관리한다. 실무 구조의 기본이다.
- **HTTP 상태 코드와 SEO** — 200 상태에 404 화면이 나오는 것을 "소프트 404"라고 부른다. 검색엔진이 이를 어떻게 다루는지 알면 `noindex` 메타의 의미가 이해된다.

## 참고 자료

- [Next.js 공식 문서 - Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [Next.js 공식 문서 - loading.js (Status codes)](https://nextjs.org/docs/app/api-reference/file-conventions/loading)
- [Next.js 공식 문서 - Error Handling](https://nextjs.org/docs/app/getting-started/error-handling)
- [Next.js 공식 문서 - not-found()](https://nextjs.org/docs/app/api-reference/functions/not-found)
- [React 공식 문서 - Suspense](https://react.dev/reference/react/Suspense)
- [MDN - Response.ok](https://developer.mozilla.org/en-US/docs/Web/API/Response/ok)
- [PokeAPI 문서](https://pokeapi.co/docs/v2)
