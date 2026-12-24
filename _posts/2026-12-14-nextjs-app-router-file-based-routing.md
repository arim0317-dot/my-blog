---
layout: post
title: "라우터 설정 코드가 사라졌다 - Next.js App Router, 폴더가 곧 URL이 되는 파일 기반 라우팅"
date: 2026-12-14 08:20:00 +0900
series: "Next.js"
categories: [Next.js]
tags: [nextjs, app-router, routing, dynamic-route, typescript]
mermaid: true
module: "Module 3"
---

## 들어가며 (Situation)

React(Vite) 수업에서는 `App.jsx`에 `<Route path="..." element={...}/>`를 하나하나 등록했다. Next.js 챕터(`13_Next/02_next/next-app-skeleton`)는 첫 줄부터 다르다. **라우터 설정 코드가 없다.** 수업 주석의 정의는 이렇다.

- React: 화면(UI)을 컴포넌트로 만드는 **라이브러리**. 라우팅(`react-router-dom`), 데이터 요청(`useEffect + fetch`)은 직접 골라서 조합했다.
- Next.js: React로 웹 서비스를 만들 때 필요한 기능을 갖춘 **프레임워크**. 파일 기반 라우팅, 서버 컴포넌트, 데이터 페칭, Server Actions를 제공한다.

이 글은 그중 첫 번째, **`01_routing` 챕터**(파일 기반 라우팅, 중첩 레이아웃, 동적 라우트, `searchParams`)를 "폴더 구조가 URL이 되는 과정" 중심으로 정리한다. SSR/CSR의 개념 차이는 [앞선 글]({{ site.baseurl }}/2026/11/24/react-ssr-csr-spa-rendering/)에서 정리했다.

> 이 글의 출력은 수업 프로젝트 `next-app-skeleton`(Next.js 16.4.6, React 19.3.1, TypeScript 7.0.2)을 scratchpad에 복사해서 `next build`/`next start`로 띄우고 HTTP 요청을 보내 얻은 결과다. 수업 폴더의 일부 파일은 아직 TODO 상태여서, 확인에 필요한 최소한만 복사본에서 채웠다. 브라우저 화면을 직접 확인한 것은 아니다.

## 문제 상황 (Task)

| React(Vite) 수업에서 직접 하던 일 | Next.js에서는? |
|------|------|
| `App.jsx`에 `Route`를 하나씩 등록 | ? |
| 공통 틀은 `Layout.jsx` + `<Outlet/>` | ? |
| `path="posts/:id"` + `useParams()` | ? |
| `path="*"`로 404 화면 | ? |
| 검색어는 `useState`로 관리 | ? |

## 해결 과정 (Action)

### 1. React 프로젝트와 1:1로 대응시키기

수업의 `app/layout.tsx` 주석이 직접 정리해 둔 대응표다.

| React(Vite) | Next.js |
|------|------|
| `index.html` | `app/layout.tsx`의 `<html>`, `<body>` (index.html 파일이 없다) |
| `main.jsx` (`createRoot`) | Next.js가 알아서 처리 |
| `App.jsx` (`BrowserRouter`, `Routes`, `Route`) | **폴더 구조가 곧 라우팅** |
| `Layout.jsx` (`<Outlet/>`) | `layout.tsx`의 `{children}` |
| `Main.jsx` | `app/page.tsx` (주소 `/`) |
| `Error404.jsx` + `path="*"` | `app/not-found.tsx` |

루트 레이아웃의 규칙은 세 가지다. (1) `app` 폴더 최상위에 **반드시 하나**, (2) `<html>`, `<body>`를 **직접 작성**, (3) 페이지를 이동해도 레이아웃은 다시 렌더링되지 않고 `children`만 교체된다.

### 2. 폴더 → URL 변환 규칙

```text
app/page.tsx                                   →  /
app/(01_routing)/routing/page.tsx              →  /routing
app/(01_routing)/routing/about/page.tsx        →  /routing/about
app/(01_routing)/routing/posts/[id]/page.tsx   →  /routing/posts/1, /routing/posts/2 ...
```

```mermaid
flowchart LR
    F["폴더 경로"] --> R{"page.tsx 가 있나?"}
    R -->|"있음"| U["그 폴더 경로 = URL"]
    R -->|"없음"| N["URL로 접근 불가 (컴포넌트를 같이 둬도 안전)"]
```

| 특수 폴더 | 의미 | 예 |
|------|------|------|
| `_폴더` | **프라이빗 폴더**. 라우팅에서 제외 | `app/_components` |
| `(폴더)` | **라우트 그룹**. URL에 포함되지 않고 폴더 정리용 | `app/(01_routing)/routing` → `/routing` |
| `[폴더]` | **동적 라우트**. 주소의 값을 변수로 받음 | `app/posts/[id]` |

`(01_routing)`처럼 괄호 폴더가 URL에서 빠지는 것을 실제 빌드 결과로 확인했다.

```text
Route (app)
├ ○ /routing
├ ○ /routing/about
├ ○ /routing/posts
├ ƒ /routing/posts/[id]
├ ƒ /routing/search
```

`/(01_routing)/routing`이 아니라 `/routing`으로 나온다. 수업 프로젝트는 챕터 순서대로 폴더를 정렬하려고 이 그룹을 쓴다. 표의 `○`(Static)와 `ƒ`(Dynamic)는 다음 글들에서 다룬다.

### 3. 특수 파일: 이름이 역할이다

| 파일 | 역할 | 챕터 |
|------|------|------|
| `page.tsx` | 해당 주소의 화면 | 01 |
| `layout.tsx` | 하위 페이지를 감싸는 공통 레이아웃 | 01 |
| `not-found.tsx` | 404 화면 | 01 |
| `loading.tsx` | 준비 중 보여줄 로딩 화면 | 03 |
| `error.tsx` | 에러 시 보여줄 화면 | 03 |

### 4. 중첩 레이아웃: Outlet 대신 파일 위치

```mermaid
flowchart TD
    L1["app/layout.tsx : Navbar + main"] --> L2["routing/layout.tsx : 챕터 제목 + 탭 메뉴"]
    L2 --> P["routing/page.tsx : 실제 내용"]
```

`layout.tsx`는 **해당 폴더와 모든 하위 폴더**의 페이지에 적용되고, 바깥에서 안쪽으로 겹겹이 감싼다. React 수업의 "중첩 Route + Outlet"을 **파일 위치만으로** 처리하는 셈이다. 탭을 이동해도 이 레이아웃은 유지되고 `{children}`만 바뀐다. (수업 파일에서 탭 메뉴를 `Link`로 작성하는 부분은 아직 TODO로 비어 있다.)

### 5. Link: `<a>`와의 차이

`<a href>`는 페이지 전체를 새로 불러오지만 `Link`는 새로고침 없이 필요한 부분만 교체한다. react-router-dom의 `<Link to="/about">`이 Next.js에서는 `<Link href="/about">`이다.

수업 코드에서 눈에 띄는 한 줄이 있다.

```tsx
<Link href="/routing/abc" prefetch={false}>없는 페이지로 이동</Link>
```

수업 주석: 배포(build) 환경의 `Link`는 화면에 보이는 링크의 페이지를 **미리 불러온다(prefetch)**. 없는 주소를 미리 불러오면 404 에러가 콘솔에 찍히므로 `prefetch={false}`로 끈다. (브라우저에서 prefetch를 확인하지는 못했고, 주석 내용을 정리했다.)

### 6. 동적 라우트 `[id]`: params는 Promise다

```tsx
// 수업 코드 (posts/[id]/page.tsx)
type Props = { params : Promise<{id : string}> }

export default async function PostDetailPage({params} : Props) {
    const {id} = await params;               // 주소의 값은 항상 문자열
    const post = getPost(Number(id));         // 숫자로 변환해서 조회
    if(!post) notFound();                     // 없으면 404 화면
    return (<>...{post.title}...</>);
}
```

| React Router | Next.js |
|------|------|
| `<Route path="posts/:id"/>` | `posts/[id]/` 폴더 |
| `const { id } = useParams();` | `const { id } = await params;` |

수업 주석의 주의점 두 가지: (1) `params`는 **Promise**라서 컴포넌트를 `async`로 만들고 `await`로 꺼낸다. (2) 주소에서 온 값은 **항상 문자열**이라 숫자로 쓰려면 `Number()`로 변환한다.

`notFound()` 아래에서 `post`가 `Post | undefined`가 아니라 `Post`로 **좁혀지는 이유**는 TS 때문이다. 수업 주석대로 `notFound()`의 반환 타입이 `never`(절대 돌아오지 않음)라서, TS가 "이 줄을 지나면 `post`는 있다"고 판단한다. 앞 글의 `null` 좁히기와 같은 원리다.

**주소는 사용자가 조작할 수 있다**는 점이 중요하다. 수업 주석("`posts/dkajhsdkljaskdljas`처럼 우리가 가진 데이터가 아닌 요청이 올 수 있다")대로 실제로 여러 주소를 요청해 봤다.

| 요청 | 상태 코드 | 이유 |
|------|:---:|------|
| `/routing/posts/3` | **200** | 3번 게시글 존재 |
| `/routing/posts/100` | **404** | `getPost(100)`이 `undefined` → `notFound()` |
| `/routing/posts/abc` | **404** | `Number('abc')`가 `NaN` → 조회 실패 → `notFound()` |
| `/routing/abc` | **404** | 그런 폴더가 없음 → `not-found.tsx` |

`/routing/posts/abc`도 에러가 아니라 **깔끔한 404**가 되는 것은, `NaN`으로 조회하면 어차피 못 찾기 때문이다. 검증을 따로 쓰지 않아도 되지만, 이것을 의도한 동작으로 만들려면 `notFound()` 호출이 꼭 있어야 한다. 404 화면 본문과 `noindex` 메타 태그가 함께 내려오는 것도 확인했다.

### 7. searchParams: URL이 곧 state다

```tsx
// 수업 코드 (search/page.tsx)
type Props = { searchParams: Promise<{ keyword?: string }> }

export default async function SearchPage({ searchParams }: Props) {
    const { keyword = '' } = await searchParams;
    const result = posts.filter(post => post.title.includes(keyword));
    ...
    <Form action="/routing/search">
        <input name="keyword" defaultValue={keyword} placeholder="제목 검색" />
```

`/routing/search?keyword=Next` 요청의 결과는 이렇다.

```text
검색어 : Next / 결과 1 건       (제목에 "Next"가 있는 "Next.js 시작하기" 1건)
cache-control: private, no-cache, no-store, max-age=0, must-revalidate
```

- `next/form`의 `Form`은 GET으로 제출하면 입력값이 쿼리 스트링(`?keyword=입력값`)으로 붙는다. **검색어를 `useState`로 관리하지 않는다.** URL 자체가 상태이고, 주소를 복사해 보내면 같은 결과가 보인다. `input`의 **`name` 속성이 쿼리 스트링의 키**가 된다는 수업 주석(`!!!! name !!!!`)이 중요한 이유다.
- 응답 헤더가 `no-store`이고, 빌드 결과에서 `/routing/search`가 `ƒ`(Dynamic)였다. 요청마다 달라지는 값(`searchParams`)을 쓰면 **그 요청 시점에 만들어지는** 페이지가 된다. 수업 주석이 말한 "searchParams를 사용하면 자동으로 SSR"과 같다. 렌더링 전략은 [렌더링 전략 글]({{ site.baseurl }}/2026/12/14/nextjs-rendering-strategy-ssg-ssr-isr-streaming/)에서 자세히 본다.

### 8. 시행착오

- 수업 폴더의 일부 파일(예: 라우팅 레이아웃의 탭 메뉴)은 아직 TODO로 비어 있어서, 글은 **완성된 부분**(`about`, `posts`, `[id]`, `search`)과 **주석의 설명**을 중심으로 썼다. 레이아웃 탭 메뉴를 클릭해서 확인하지는 못했다.
- Next.js 16은 제 이전 지식과 다른 점이 있을 수 있어서, 설치된 Next 패키지 안에 들어 있는 공식 문서(`node_modules/next/dist/docs`)에서 상태 코드와 캐시 동작을 확인했다. 수업 폴더의 `test-app`(create-next-app 기본 프로젝트)에 있던 `AGENTS.md`도 같은 안내(이 버전의 문서를 읽고 작업하라)를 하고 있었다.

## 결과 (Result)

| 확인한 것 | 결과 |
|------|------|
| `(01_routing)` 그룹 폴더 | URL에서 제외되어 `/routing`으로 빌드됨 |
| `/routing/posts/[id]` | 빌드 결과 `ƒ`(동적) |
| 존재하는 게시글 / 없는 번호 / 문자열 | 200 / 404 / 404 |
| 없는 주소 `/routing/abc` | 404 (`not-found.tsx`) |
| `?keyword=Next` 검색 | 1건, 응답 `no-store`, `ƒ` |

- Next.js에서는 **폴더를 만드는 것이 라우트 등록**이다. 별도 설정 파일을 만들지 않아도 된다.
- 주소에서 온 값(`params`, `searchParams`)은 **Promise이고 문자열이며 믿으면 안 된다.** 변환과 `notFound()`가 짝이다.

## 더 학습하면 좋은 개념

- **`generateStaticParams`** — `[id]` 같은 동적 라우트를 빌드 시점에 미리 만들어 둘 수 있게 하는 함수다. 이번에는 `/routing/posts/[id]`가 `ƒ`(요청마다)로 나왔는데, 이 함수를 쓰면 정적 페이지로 바꿀 수 있는지가 다음 단계의 질문이다.
- **병렬·인터셉팅 라우트, 라우트 핸들러(`route.ts`)** — 파일 기반 라우팅의 확장이다. 백엔드 API를 Next.js 안에 만들 때(`route.ts`) 필요하다.
- **Pages Router (`pages` 폴더, `getServerSideProps`)** — 수업 주석이 "기존 프로젝트에서 보게 될 예전 방식"이라고 언급한다. 이직·유지보수 시 마주칠 수 있어서 개념만 알아 두면 좋다.
- **메타데이터 API (`metadata`, `generateMetadata`)** — 루트 레이아웃의 `export const metadata`가 `<title>`, `<meta>`를 만든다. 페이지별 SEO에서 필수다.
- **타입 안전한 params (`PageProps`)** — 설치된 Next 문서에는 `PageProps<'/posts/[id]'>` 형태가 소개되어 있다. 수업은 `Props` 타입을 직접 선언했는데, 두 방식의 차이를 비교해 보면 좋다.

## 참고 자료

- [Next.js 공식 문서 - Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
- [Next.js 공식 문서 - Linking and Navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
- [Next.js 공식 문서 - Project Structure](https://nextjs.org/docs/app/getting-started/project-structure)
- [Next.js 공식 문서 - not-found()](https://nextjs.org/docs/app/api-reference/functions/not-found)
- [Next.js 공식 문서 - loading.js (Status codes)](https://nextjs.org/docs/app/api-reference/file-conventions/loading)
- [React Router 공식 문서](https://reactrouter.com/)
