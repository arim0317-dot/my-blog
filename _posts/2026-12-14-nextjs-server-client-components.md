---
layout: post
title: "컴포넌트가 서버에서 실행된다 - Next.js 서버 컴포넌트와 클라이언트 컴포넌트, 'use client' 경계"
date: 2026-12-14 08:30:00 +0900
series: "Next.js"
categories: [Next.js]
tags: [nextjs, server-component, client-component, use-client, hydration]
mermaid: true
module: "Module 3"
---

## 들어가며 (Situation)

React(Vite) 수업의 모든 컴포넌트는 **브라우저에서** 실행됐다. Next.js App Router의 `02_rsc` 챕터는 이 전제를 뒤집는다. 수업 주석의 첫 문장이다. **"App Router의 모든 컴포넌트는 기본적으로 서버 컴포넌트이다. (아무것도 적지 않으면 서버 컴포넌트)"**

이 글은 "그러면 무엇이 서버에서 실행되고, 무엇이 브라우저로 가며, 그 경계에서 무슨 일이 생기는가"를 **직접 확인한 결과** 중심으로 정리한다.

> 이 글의 출력은 수업 프로젝트 `next-app-skeleton`(Next.js 16.4.6, React 19.3.1)을 scratchpad에 복사해서 `next build`/`next start`로 띄우고 HTTP 요청과 빌드 산출물 검색으로 얻은 결과다. 수업 폴더의 `02_rsc` 파일은 아직 TODO(`___`) 상태여서, 확인에 필요한 부분만 복사본에서 채웠다. 브라우저 화면과 개발자 도구는 직접 확인하지 못했다.

## 문제 상황 (Task)

| 질문 | 확인 방법 |
|------|------|
| 서버 컴포넌트의 코드는 정말 브라우저로 가지 않나? | 빌드한 **브라우저용 JS 파일**에서 코드 검색 |
| `console.log`는 어디에 찍히나? | 빌드/서버 로그 확인 |
| 클라이언트 컴포넌트도 첫 화면은 서버에서 만들어진다는데? | 응답 HTML에서 값 확인 |
| 비밀 값(`SECRET_API_KEY`)은 클라이언트 컴포넌트에서 정말 위험한가? | 실제로 렌더링해서 HTML 확인 |
| 서버/클라이언트를 어떻게 섞어야 하나? | 수업 규칙 정리 |

## 해결 과정 (Action)

### 1. 서버 컴포넌트 vs 클라이언트 컴포넌트

```mermaid
flowchart LR
    subgraph S["서버"]
        SC["서버 컴포넌트 (기본)"]
    end
    subgraph B["브라우저"]
        CC["클라이언트 컴포넌트 ('use client')"]
    end
    SC -->|"완성된 결과(HTML 등)만 전달"| B
    SC -.->|"JS 코드는 전송하지 않음"| X["❌"]
    SC --> DB[("DB / 파일 / 비밀 환경 변수")]
```

수업의 비교표를 그대로 옮겼다.

| 필요한 기능 | 서버 컴포넌트 | 클라이언트 컴포넌트 |
|------|:---:|:---:|
| 데이터 가져오기 (DB, API) | O | △ (`useEffect`) |
| 비밀 값 사용 (API 키, 토큰) | O | **X** |
| `useState`, `useEffect` 등 훅 | X | O |
| `onClick`, `onChange` 등 이벤트 | X | O |
| 브라우저 API (`window`, `localStorage`) | X | O |

서버 컴포넌트는 `async`로 만들어 `await`로 DB/API/파일 데이터를 바로 가져올 수 있고, 파일 시스템(`fs`)과 비밀 환경 변수를 쓸 수 있다. 수업 코드는 서버에서 `package.json`을 직접 읽는 예제를 둔다.

```tsx
// 수업 코드 (rsc/page.tsx 일부, TODO 3을 채운 예시)
import { readFile } from 'node:fs/promises';
export default async function ServerComponentPage() {
    const pkg = JSON.parse(await readFile('package.json', 'utf8'));
    return <p>프로젝트 이름 : {pkg.name}</p>;
}
```

복사본에서 실제로 렌더링하니 `프로젝트 이름 : next-app-skeleton`이 응답 HTML에 들어 있었다. 브라우저에는 `fs`가 없으므로 이 코드는 **서버에서만** 가능하다.

### 2. 실험 1: 서버 컴포넌트 코드는 브라우저로 가지 않는다

수업 TODO 5("Network 탭에서 JS 파일을 확인해 보자")를, 빌드한 **브라우저용 JS 17개(614 KB)** 에서 문자열을 검색하는 방식으로 확인했다.

| 검색한 문자열 | 어디에 있는 코드인가 | 브라우저용 JS에 포함된 파일 수 |
|------|------|:---:|
| `ServerComponentPage` | 서버 컴포넌트 | **0** |
| `readFile` | 서버 컴포넌트 | **0** |
| `PostList` | 서버 컴포넌트 | **0** |
| `[클라이언트 컴포넌트] Counter` (로그 문구) | 클라이언트 컴포넌트 | **1** |

서버 컴포넌트의 함수 이름도, `readFile`도, 컴포넌트 안의 문구도 브라우저로 전송되는 JS에서 찾을 수 없었다. 반대로 클라이언트 컴포넌트(`Counter`)의 코드는 들어 있었다. 수업 주석의 "컴포넌트의 JS 코드는 브라우저로 전송되지 않는다 → JS 용량 감소"를 파일 검색으로 확인한 셈이다.

### 3. 실험 2: console.log는 어디에 찍히나

수업 TODO 1은 "브라우저 콘솔과 터미널 중 어디에 출력되는지 확인"하라고 한다. 서버 컴포넌트의 `console.log`는 **브라우저가 아니라 서버(터미널)** 에 찍힌다. 그런데 `next build`를 했을 때 재미있는 점을 발견했다.

```text
Generating static pages using 21 workers (0/18) ...
[서버 컴포넌트] ClientComponentPage 렌더링!
[클라이언트 컴포넌트] Counter 렌더링! count : 3
[서버 컴포넌트] ServerComponentPage 렌더링!
```

이 로그들은 **요청이 올 때가 아니라 빌드 중에** 찍혔다. `/rsc`, `/rsc/client` 페이지가 빌드 결과에서 `○`(Static, 빌드 때 미리 생성)였기 때문이다. 즉 **서버 컴포넌트가 "서버에서 실행된다"는 말은 두 가지 시점이 있다.**

| 시점 | 언제 서버 컴포넌트가 실행되나 |
|------|------|
| 정적(`○`) 페이지 | **빌드할 때** 한 번 (이후 요청에서는 만들어 둔 HTML 재사용) |
| 동적(`ƒ`) 페이지 | **요청이 올 때마다** |

수업에서 `npm run dev`로 확인하면 매 요청마다 로그가 찍히는 것은 개발 모드가 모든 페이지를 요청마다 새로 만들기 때문이다. (개발 모드 동작은 [렌더링 전략 글]({{ site.baseurl }}/2026/12/14/nextjs-rendering-strategy-ssg-ssr-isr-streaming/)에서 이어진다.)

또 하나, 빌드 로그에 **클라이언트 컴포넌트의 `console.log`도 서버(빌드)에 찍혔다.** 수업 주석이 이유를 설명한다. "클라이언트 컴포넌트도 처음 접속할 때는 서버에서 한 번 HTML로 만들어진다(첫 화면을 빠르게 보여주기 위해). 그 후 브라우저에서 JS가 연결(Hydration)되어 버튼 클릭 등이 동작한다."

```mermaid
sequenceDiagram
    participant S as 서버
    participant B as 브라우저
    S->>S: 클라이언트 컴포넌트도 1차로 HTML 렌더링
    S-->>B: HTML (내용 포함) + JS
    B->>B: 화면 표시 (아직 클릭 안 됨)
    B->>B: Hydration: HTML에 JS를 연결
    B->>B: 이제 onClick 등 동작
```

### 4. 실험 3: 비밀 값을 클라이언트 컴포넌트에서 렌더링하면?

수업 `.env`에는 가짜 값 두 개가 있다.

```text
SECRET_API_KEY=my-secret-key-1234              ← 서버에서만 읽을 수 있음
NEXT_PUBLIC_APP_NAME=Next.js 수업 예제         ← NEXT_PUBLIC_ 으로 시작하면 브라우저에서도 읽을 수 있음
```

수업 주석의 경고("비밀 값은 클라이언트 컴포넌트에서 절대 사용하지 않는다. 첫 화면은 서버에서 HTML로 만들어지기 때문에 렌더링에 사용하면 서버의 비밀 값이 HTML에 그대로 찍힌다")가 사실인지, 복사본의 `Counter`(클라이언트 컴포넌트)에 두 값을 **일부러 렌더링해서** 확인했다.

```tsx
// 실험 코드 (예시 코드, 복사본의 Counter.tsx)
'use client';
<p>NEXT_PUBLIC_APP_NAME : {process.env.NEXT_PUBLIC_APP_NAME}</p>
<p>SECRET : {String(process.env.SECRET_API_KEY)}</p>
```

| 확인 대상 | 결과 |
|------|------|
| 응답 HTML에 `my-secret-key-1234` | **노출됨 (true)** ❌ |
| 응답 HTML에 `Next.js 수업 예제` | 노출됨 (true) — 공개 값이라 괜찮음 |
| 빌드된 **브라우저용 JS**에 `my-secret-key-1234` | 포함 안 됨 (0개 파일) |
| 빌드된 **브라우저용 JS**에 `Next.js 수업 예제` | 포함됨 (1개 파일) |

흥미로운 결과다. **브라우저로 가는 JS 파일에는 비밀 값이 없는데, 1차 렌더링된 HTML에는 그대로 찍혀 있었다.** 서버에서 HTML을 만드는 순간에는 `process.env.SECRET_API_KEY`를 읽을 수 있기 때문이다. 수업 주석이 경고한 그대로, "페이지 소스 보기"를 하면 비밀 값이 보이는 상황이다. `NEXT_PUBLIC_`이 붙은 값만 의도적으로 공개해야 한다.

### 5. 서버/클라이언트 조합 규칙 (`composition`)

수업 주석(`composition/page.tsx`)을 표로 정리했다. 이 규칙들은 이번에 **에러를 직접 일으켜 보지는 않았고**, 주석 설명과 구조를 정리한 것이다.

| 규칙 | 내용 |
|------|------|
| 서버 → 클라이언트 props | **직렬화 가능한 값**(문자열, 숫자, boolean, 배열, 일반 객체)만 가능. **함수는 불가** (서버의 함수를 브라우저로 보낼 수 없음. 예외: Server Actions) |
| 클라이언트 안에 서버 컴포넌트 | 클라이언트 파일에서 서버 컴포넌트를 `import`하면 그 컴포넌트도 클라이언트로 바뀜 → 대신 **서버 쪽에서 `children`으로 넣는다** |
| `'use client'` 위치 | **최대한 아래(작은 컴포넌트)에** 둔다. 페이지 전체를 클라이언트로 만들면 서버 컴포넌트의 장점이 사라짐 |

```tsx
// 서버 컴포넌트(page.tsx)에서
<Toggle>          {/* ← 클라이언트 컴포넌트 */}
    <PostList/>   {/* ← 서버 컴포넌트가 children 으로 들어감 */}
</Toggle>
```

`Toggle`은 열기/닫기 **state만** 관리하고, 보여줄 내용은 `children`으로 받는다. 그래서 `children` 자리에 서버 컴포넌트를 넣을 수 있다. 이것은 React 수업의 `children` props 개념 그대로다. `'use client'`는 **경계(boundary)** 라서, 그 파일이 `import`하는 다른 컴포넌트·모듈도 모두 브라우저로 가는 JS에 포함된다.

게시글 목록(서버)과 좋아요 버튼(클라이언트)을 나눈 `LikeButton`이 이 원칙의 예다. "게시글 목록은 서버에서, 좋아요 버튼만 클라이언트로!"

### 6. 같은 컴포넌트를 양쪽에서

`UserCard`처럼 훅·서버 전용 기능을 쓰지 않는 단순한 컴포넌트는 `'use client'`가 없어도 된다.

| 어디서 import 하나 | 어떻게 동작하나 |
|------|------|
| 서버 컴포넌트에서 | 서버 컴포넌트 |
| 클라이언트 컴포넌트에서 | 클라이언트 컴포넌트 |

### 7. 시행착오

- 수업 폴더의 `02_rsc` 파일들은 TODO가 많이 비어 있었다(`Counter`는 state가 없고 `___` 자리가 남아 있었다). 그래서 이번 글의 실험은 복사본에서 **필요한 부분만 채워서** 진행했고, 서버 컴포넌트에서 `useState`를 쓰면 나는 에러나 함수 props 전달 에러는 재현하지 않았다. 이 에러들은 수업 주석의 메시지를 근거로만 정리했다.
- "서버 컴포넌트의 `console.log`는 터미널에 찍힌다"를 확인하려다가, 프로덕션 빌드에서는 **빌드 로그에 찍힌다**는 사실을 알게 됐다. 수업의 설명(개발 모드 기준)과 실제 배포 동작이 다를 수 있다는 점을 배웠다.
- 비밀 값 실험은 처음에 "브라우저용 JS만 검색하면 되겠다"고 생각했다. 그 결과가 `0개`로 나와서 안전하다고 결론 내릴 뻔했는데, **응답 HTML을 확인하니 노출**되어 있었다. 검사 대상이 하나만이면 틀린 결론에 도달할 수 있다.

## 결과 (Result)

| 확인한 것 | 결과 |
|------|------|
| 서버 컴포넌트 코드(`ServerComponentPage`, `readFile`, `PostList`)가 브라우저용 JS에 포함? | **0개** (포함 안 됨) |
| 정적(`○`) 페이지의 서버 컴포넌트 `console.log` | 요청이 아니라 **빌드할 때** 한 번 |
| 클라이언트 컴포넌트의 첫 화면 | 서버에서 HTML로 먼저 만들어짐 → 이후 Hydration |
| `SECRET_API_KEY`를 클라이언트 컴포넌트에서 렌더링 | **HTML에 그대로 노출** (JS 파일에는 없음) |
| `NEXT_PUBLIC_` 값 | HTML과 브라우저용 JS 모두에 포함 |

- **기본은 서버 컴포넌트로, 상호작용이 필요한 작은 부분만 `'use client'`** 로 분리하는 것이 수업의 결론이다.
- 비밀 값은 서버 컴포넌트/서버 코드에서만 쓰고, 클라이언트로 갈 값에는 `NEXT_PUBLIC_`만 허용한다.

## 더 학습하면 좋은 개념

- **React Server Components (RSC) 페이로드** — 서버 컴포넌트의 결과가 브라우저로 어떤 형태로 전달되는지에 대한 개념이다. "코드는 안 보내고 결과만 보낸다"의 구체적인 구현을 이해하게 된다.
- **Hydration과 Hydration 에러** — 서버 HTML과 브라우저 첫 렌더링 결과가 다르면 생기는 오류다. `new Date()`처럼 서버/브라우저에서 값이 달라지는 코드를 클라이언트 컴포넌트에 쓸 때 조심해야 한다.
- **`server-only` 패키지** — 서버 전용 코드를 실수로 클라이언트에서 import하면 빌드 에러가 나게 해 주는 장치다. 비밀 값 노출 같은 실수를 도구로 막는 방법이다.
- **환경 변수 관리 (`.env.local`, 배포 환경 설정)** — 수업에서는 연습용 가짜 값을 `.env`에 두었지만, 실제 서비스에서는 `.env.local`에 쓰고 git에 올리지 않는다.
- **Context와 서버 컴포넌트** — React Context는 클라이언트 컴포넌트에서만 동작한다. 전역 상태/테마를 서버 컴포넌트 구조에서 어떻게 두는지 알아 두면 실무 코드가 읽힌다.

## 참고 자료

- [Next.js 공식 문서 - Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [React 공식 문서 - Server Components](https://react.dev/reference/rsc/server-components)
- [React 공식 문서 - 'use client'](https://react.dev/reference/rsc/use-client)
- [Next.js 공식 문서 - 환경 변수](https://nextjs.org/docs/app/guides/environment-variables)
- [Next.js 공식 문서 - Server and Client Components 가이드(boundary)](https://nextjs.org/docs/app/guides/server-and-client-boundary)
