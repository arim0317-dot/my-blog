---
layout: post
title: "HTML을 언제 만들 것인가 - Next.js 렌더링 전략 SSG·SSR·ISR을 빌드해서 확인하고, 스트리밍(Suspense)까지"
date: 2026-12-14 08:50:00 +0900
series: "Next.js"
categories: [Next.js]
tags: [nextjs, ssg, ssr, isr, streaming, suspense]
mermaid: true
module: "Module 3"
---

## 들어가며 (Situation)

[SSR·CSR·SPA 글]({{ site.baseurl }}/2026/11/24/react-ssr-csr-spa-rendering/)에서 "React=CSR, Next=SSR"은 단순화된 표현이고, Next는 **라우트마다 방식이 달라질 수 있다**고 정리했다. 수업의 `03_fetching/strategy`는 그 이야기를 4가지 전략으로 구체화한다. 수업 주석의 질문은 한 줄이다. **"HTML을 언제 만들 것인가?"**

이 글은 SSG/SSR/ISR을 **빌드해서 실제로 요청을 보내며** 확인하고, 이어서 스트리밍(Suspense)을 정리한다. 이 챕터는 수업 주석에도 "!!! 중요 !!! 개발 모드에서는 전략의 차이를 확인할 수 없다. `npm run build` → `npm run start`로 확인한다"고 되어 있다.

> 이 글의 출력은 수업 프로젝트 `next-app-skeleton`(Next.js 16.4.6, React 19.3.1)을 scratchpad에 복사해 TODO(`dynamic`, `revalidate` 설정)만 채운 뒤 `next build` → `next start`로 띄우고 HTTP 요청을 보내 얻은 결과다. 렌더링 시각과 게시글 번호는 실제 서버와 `jsonplaceholder`를 호출한 값이다. 브라우저 화면은 확인하지 못했다.

## 문제 상황 (Task)

| 전략 | 이름 | HTML을 만드는 시점 | 수업이 든 사용 예 |
|------|------|------|------|
| CSR | Client Side Rendering | 브라우저에서 JS 실행 후 | 관리자 화면, 마이페이지 |
| SSR | Server Side Rendering | **요청이 올 때마다** 서버에서 | 실시간 주문 현황, 검색 결과 |
| SSG | Static Site Generation | **빌드할 때 한 번** (이후 재사용) | 회사 소개, 공지, 블로그 글 |
| ISR | Incremental Static Regeneration | SSG + **정해진 시간마다** 다시 | 상품 목록, 뉴스 목록 |

수업은 각 페이지가 "렌더링 시각"과 "1~100번 중 무작위 게시글 번호"를 보여 주도록 만들어, 새로고침했을 때 **값이 바뀌는지 / 그대로인지**로 전략을 구분한다.

## 해결 과정 (Action)

### 1. 전략을 정하는 방법 (복사본에서 채운 코드)

```tsx
// 수업 TODO를 채운 코드 (예시 코드)
export const dynamic = 'force-static';   // SSG   (strategy/ssg/page.tsx)
export const dynamic = 'force-dynamic';  // SSR   (strategy/ssr/page.tsx)
export const revalidate = 10;            // ISR   (strategy/isr/page.tsx)
```

수업 주석은 두 가지 방법을 소개한다. (1) 페이지 파일에서 **라우트 세그먼트 설정 변수**를 export, (2) `fetch`의 옵션(`cache: 'force-cache'`, `cache: 'no-store'`, `next: { revalidate: 10 }`). 이번에는 (1)로 확인했고, (2)는 실행하지 않았다. (설치된 Next.js 16.4.6 문서에서는 `fetch`가 **기본적으로 캐시되지 않는다**고 설명하고 있어서, 옵션 동작은 버전별로 공식 문서를 확인해야 한다.)

빌드가 끝나면 어떤 전략으로 만들어졌는지 표로 알려 준다.

```text
Route (app)                 Revalidate  Expire
├ ○ /fetching/strategy/isr         10s      1y
├ ○ /fetching/strategy/ssg
├ ƒ /fetching/strategy/ssr
├ ƒ /fetching/streaming

○  (Static)   prerendered as static content
ƒ  (Dynamic)  server-rendered on demand
```

SSG와 ISR은 `○`(빌드 때 미리 생성), SSR은 `ƒ`(요청 때 생성)이다. ISR에는 `Revalidate 10s`가 붙는다.

### 2. 실험 1: SSG와 SSR을 3번씩 요청

1.1초 간격으로 3번 요청해서 렌더링 시각과 게시글 번호를 비교했다.

| 요청 | SSG (`force-static`) | SSR (`force-dynamic`) |
|:---:|------|------|
| 1 | 오전 9:25:33 / **42번** | 오전 9:26:59 / **51번** |
| 2 | 오전 9:25:33 / **42번** | 오전 9:27:00 / **77번** |
| 3 | 오전 9:25:33 / **42번** | 오전 9:27:02 / **34번** |
| 응답 헤더 | `x-nextjs-cache: HIT`, `s-maxage=31536000` | `cache-control: private, no-cache, no-store ...` |

- **SSG**: 세 번 모두 **같은 시각, 같은 번호**다. 이 시각(9:25:33)은 **요청 시각이 아니라 빌드 시각**이다. 사용자 요청 때는 만들어 둔 HTML을 그대로 꺼내 준다. 1년(`s-maxage=31536000`) 캐시하는 응답 헤더가 이를 뒷받침한다.
- **SSR**: 요청할 때마다 **시각도, 번호도 달라진다.** `no-store` 헤더로 캐시하지 않는다.

```mermaid
flowchart LR
    subgraph SSG["SSG"]
        B1["빌드 때 1번 생성"] --> C1[("저장된 HTML")]
        C1 --> R1["모든 요청에 재사용"]
    end
    subgraph SSR["SSR"]
        Q2["요청 1"] --> G2["서버가 HTML 생성"]
        Q3["요청 2"] --> G3["서버가 HTML 다시 생성"]
    end
```

### 3. 실험 2: ISR은 "두 번 새로고침해야 바뀐다"

수업 주석이 설명하는 동작 순서(stale-while-revalidate)다.

1. 빌드 때 HTML을 만들어 저장한다 (SSG와 같다).
2. 10초 이내 요청은 저장된 HTML을 그대로 준다.
3. 10초가 지난 **첫 요청**은 이전 HTML을 보여 주고, 뒤에서 새 HTML을 만든다.
4. **그다음 요청**에서 새 HTML이 보인다.

주석이 맞는지 응답 헤더 `x-nextjs-cache`(설치된 문서: `HIT` 캐시에서 제공 / `STALE` 캐시에서 제공하며 뒤에서 재생성 / `MISS` / `REVALIDATED`)로 확인했다.

| 순서 | 상황 | 렌더링 시각 | `x-nextjs-cache` |
|:---:|------|------|:---:|
| 1 | 빌드 후 10초 넘게 지난 뒤 첫 요청 | 9:25:33 (**빌드 시각**) | `STALE` |
| 2 | 1.2초 뒤 요청 | 9:26:09 (새로 만들어짐) | `HIT` |
| 3 | 바로 이어서 요청 | 9:26:09 | `HIT` |
| 4 | **10초 넘게 기다린 뒤** 첫 요청 | 9:26:09 (이전 값) | `STALE` |
| 5 | 1.5초 뒤 요청 | 9:26:23 (새로 만들어짐) | `HIT` |

시간이 지난 뒤 **첫 요청은 항상 옛날 값**(`STALE`)이고, **두 번째 요청에서 새 값**(`HIT`)이 보였다. 수업 주석의 "10초가 지나고 새로고침을 **두 번** 해야 바뀐 값이 보인다"가 그대로 재현됐다. 방문자 입장에서는 항상 빠르게(저장된 HTML) 응답받고, 갱신은 뒤에서 일어나는 방식이다.

| 전략 | 속도 | 최신성 | 서버 부담 |
|------|------|------|------|
| SSG | 가장 빠름 | 빌드 이후 **반영 안 됨** | 거의 없음 |
| SSR | 상대적으로 느림 | **항상 최신** | 요청마다 큼 |
| ISR | 빠름 | 정해진 시간 단위로 갱신 | 시간당 한 번 수준 |
| CSR | HTML은 빠르나 데이터는 JS 실행 후 | 항상 최신 (브라우저가 요청) | 서버는 정적 파일 위주 |

### 4. 아무 설정도 안 했는데 정적이었던 페이지들

수업 주석: "동적 API(`cookies()`, `headers()`, `searchParams`)를 사용하지 않는 페이지는 **아무 설정을 하지 않아도** 정적 페이지(SSG)로 만든다." 실제 빌드가 이를 보여 줬다.

- 홈(`/`)은 `new Date().toLocaleTimeString('ko-KR')`로 "서버에서 `시각`에 HTML로 만들어졌습니다"를 보여 준다. 1.5초 간격으로 두 번 요청했는데 **두 번 모두 같은 시각**(9:25:34)이었고 `x-nextjs-cache: HIT`였다. 이 시각 역시 요청이 아니라 **빌드 시각**이다.
- `/fetching`(1초 지연 + `fetch`)도 `○`(정적)로 빌드됐다. 그래서 `loading.tsx`의 1초 지연은 빌드 때 한 번만 일어나고 사용자 요청에서는 이미 만들어진 HTML이 나갈 수 있다.
- `/routing/search`는 `searchParams`를 써서 `ƒ`(동적)였다. 수업의 SSR 조건("searchParams를 사용할 때 자동으로 SSR")과 일치한다.

> 그래서 "서버에서 만든 HTML"이라는 말은 "요청마다"를 뜻하지 않는다. **언제 만들어졌는지**를 확인하려면 이번처럼 시각을 찍어 봐야 한다.

### 5. 스트리밍(Streaming)과 Suspense

SSR의 단점은 **페이지 안의 데이터를 전부 받아야 HTML을 보낼 수 있다**는 것이다. 가장 느린 API 하나가 페이지 전체를 늦춘다. 스트리밍은 **준비된 부분부터 먼저 보내고**, 느린 부분은 준비되는 대로 이어서 보낸다. 느린 컴포넌트를 `<Suspense fallback={로딩}>`으로 감싸기만 하면 된다.

```tsx
// 수업 TODO 2를 채운 코드 (예시 코드)
export const dynamic = 'force-dynamic';

async function SlowBox({ label, delay }: { label: string; delay: number }) {
    await sleep(delay);
    return <div className="box">{label} 데이터 도착! ({delay / 1000}초 걸림)</div>;
}

<Suspense fallback={<div>1초짜리 로딩...</div>}><SlowBox label="A" delay={1000} /></Suspense>
<Suspense fallback={<div>3초짜리 로딩...</div>}><SlowBox label="B" delay={3000} /></Suspense>
```

응답 본문을 **조각(청크)이 도착하는 시각**과 함께 기록했다.

| 도착 시각 | 청크 크기 | 내용 |
|------:|------:|------|
| 43ms | 2,887B | 페이지 틀 + **A, B의 로딩 문구 둘 다** |
| 44ms | 5,901B | 나머지 틀 |
| **1,034ms** | 156B | **A 데이터 도착** (로딩이 A 결과로 교체) |
| **3,037ms** | 156B | **B 데이터 도착** |

응답 헤더는 `transfer-encoding: chunked`였다. 브라우저는 **0.04초 만에** 페이지의 뼈대와 로딩 문구를 받고, A는 1초, B는 3초에 **각각 따로** 채워진다. 수업 TODO 1은 "Suspense 없이 SlowBox 두 개를 배치해 보면 3초 동안 페이지 전체가 보이지 않는다"고 한다. 이번에는 그 비교 실험은 하지 않았고, Suspense를 적용한 쪽만 측정했다.

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant S as 서버
    B->>S: GET /fetching/streaming
    S-->>B: (43ms) 뼈대 + "로딩..." 두 개
    S-->>B: (1.03초) A 결과 조각
    S-->>B: (3.04초) B 결과 조각
```

`loading.tsx`는 **페이지 전체**를 Suspense로 감싼 것이고, `<Suspense>`를 직접 쓰면 **원하는 부분만** 따로 로딩 처리할 수 있다. 다만 [앞 글]({{ site.baseurl }}/2026/12/14/nextjs-data-fetching-server-vs-csr/)에서 본 것처럼, 스트리밍이 시작된 뒤에는 HTTP 상태 코드를 바꿀 수 없다.

### 6. 개발 모드(`npm run dev`)에서는 왜 확인이 안 되나

수업 주석: "개발 모드에서는 코드 수정을 바로 반영하기 위해 **모든 페이지를 요청마다 새로** 만든다." 이번에는 개발 서버 동작을 따로 실행하지 않았다. 대신 빌드 결과(`○`/`ƒ`)와 실제 요청으로 전략 차이를 확인했다. 정적/동적 구분이 보이려면 반드시 `build` → `start`를 거쳐야 한다.

### 7. 시행착오

- 처음 응답에서 "게시글 번호"가 비어 `undefined`로 나왔다. 응답 HTML 안에서 `게시글`과 번호 사이에 React가 넣는 구분용 주석(`<!-- -->`)이 있어서, 정규식이 번호를 못 찾았던 것이다. 태그를 공백으로 바꾸고 공백 허용 정규식(`게시글\s*(\d+)\s*번`)으로 고쳐서 `42번`, `51번` 같은 값을 얻었다. 눈에 보이는 문장과 HTML 속 문자열이 다를 수 있다.
- ISR 실험을 처음에는 "10초 뒤 새로고침 한 번이면 바뀐다"고 생각하고 코드를 짰다. 첫 결과가 `STALE`인데 시각이 그대로여서 이상했는데, 수업 주석을 다시 읽고 `STALE`이 "옛 HTML을 주면서 뒤에서 갱신 중"이라는 뜻임을 알았다. 두 번째 요청에서 `HIT`와 새 시각이 나와서 해결됐다.
- 서버를 켜 둔 채 실험을 끝내면 포트가 남기 때문에, 실험 스크립트가 서버를 직접 띄우고 끝날 때 자기가 띄운 프로세스만 종료하게 했다.

## 결과 (Result)

| 확인한 것 | 결과 |
|------|------|
| SSG 페이지 3회 요청 | 시각 9:25:33, 번호 42번 **모두 동일** (빌드 시각) |
| SSR 페이지 3회 요청 | 번호 51 → 77 → 34, 시각도 매번 변경 |
| ISR (revalidate 10) | 시간이 지난 첫 요청 `STALE`(옛 값), 다음 요청 `HIT`(새 값) |
| 설정 없는 홈(`/`), `/fetching` | 빌드 때 만들어진 정적 페이지(`○`) |
| 스트리밍 | 43ms에 뼈대 + 로딩, 1.03초에 A, 3.04초에 B 도착 (`chunked`) |

- **"서버에서 렌더링"이라도 언제 만들었는지**(빌드 때 / 요청마다 / 일정 주기)가 중요하다.
- 자주 안 바뀌면 SSG, 항상 최신이어야 하면 SSR, 그 사이는 ISR, 느린 일부만 따로 보내려면 스트리밍이 선택지다.

## 더 학습하면 좋은 개념

- **Next.js 캐싱 계층과 `use cache`** — 설치된 문서는 `fetch`가 기본으로 캐시되지 않고 `use cache`로 캐시를 켠다고 설명한다. 수업 주석의 `force-cache`, `no-store` 옵션과 어떻게 대응되는지 정리해 보면 좋다.
- **온디맨드 재검증 (`revalidatePath`, `revalidateTag`)** — 시간이 아니라 **데이터가 바뀐 순간** 캐시를 무효화한다. 다음 글(Server Actions)에서 `revalidatePath`를 만난다.
- **`generateStaticParams`** — 동적 라우트(`[id]`)를 빌드 때 미리 만드는 방법이다. SSG를 동적 주소에서 쓰려면 필요하다.
- **CDN 캐시와 `s-maxage`, `stale-while-revalidate`** — 실험에서 본 응답 헤더 값의 의미다. ISR이 HTTP 캐시 개념 위에 있다는 것을 알게 된다.
- **Core Web Vitals (LCP, TTFB)** — 전략별 "얼마나 빠른가"를 수치로 비교하는 기준이다. 이번 글에서는 시간 측정(스트리밍)만 했으므로 다음 단계로 좋다.

## 참고 자료

- [Next.js 공식 문서 - Caching](https://nextjs.org/docs/app/getting-started/caching)
- [Next.js 공식 문서 - Incremental Static Regeneration](https://nextjs.org/docs/app/guides/incremental-static-regeneration)
- [Next.js 공식 문서 - Streaming](https://nextjs.org/docs/app/guides/streaming)
- [Next.js 공식 문서 - Revalidating](https://nextjs.org/docs/app/getting-started/revalidating)
- [Next.js 공식 문서 - loading.js](https://nextjs.org/docs/app/api-reference/file-conventions/loading)
- [React 공식 문서 - Suspense](https://react.dev/reference/react/Suspense)
- [MDN - HTTP 캐싱](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)
