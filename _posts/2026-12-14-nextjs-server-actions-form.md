---
layout: post
title: "API 없이 서버 함수를 호출한다 - Next.js Server Actions, useFormStatus, useActionState"
date: 2026-12-14 09:00:00 +0900
series: "Next.js"
categories: [Next.js]
tags: [nextjs, server-actions, use-server, useformstatus, useactionstate]
mermaid: true
module: "Module 3"
---

## 들어가며 (Situation)

모듈3의 큰 주제는 "백엔드와 프론트를 나눠서 개발한다"였다. 그런데 `04_actions` 챕터는 한 걸음 더 나간다. **"API 없이 서버 함수를 바로 호출한다."** 수업 주석이 React 수업과 비교하는 방식이 이 챕터의 요점이다.

| 데이터를 "변경"할 때 | React 수업 방식 | Server Actions |
|------|------|------|
| 서버 쪽 | 백엔드에 `POST`/`DELETE` API를 만든다 (Spring Controller 등) | `'use server'` 함수를 만든다 (`actions.ts`) |
| 입력 관리 | `useState`로 입력값 관리 | 입력값을 state로 두지 않는다 |
| 호출 | `onSubmit`에서 `fetch`로 API 호출, `e.preventDefault()` | `<form action={서버함수}>` |
| 화면 갱신 | 목록을 다시 요청하거나 state를 직접 수정 | 서버 함수 안에서 `revalidatePath` |

이 글은 `04_actions`(할 일 목록, 회원가입 폼)를 **"요청이 어디서 어디로 흐르는가"** 중심으로 정리한다.

> **확인 범위를 먼저 밝힌다.** 이 글에서 직접 확인한 것은 (1) 빌드·타입 검사 통과, (2) `<form action={서버함수}>`로 연결한 폼이 HTML에서 어떤 모양인지, (3) 서버 함수가 **서버 터미널에서** 실행되는 것, (4) 서버 함수 코드가 브라우저용 JS에 포함되지 않는 것까지다. **추가한 할 일이 화면에 반영되는 전체 흐름과 `useActionState` 폼의 동작은 브라우저 없이는 끝까지 확인하지 못했다.** 이 부분은 수업 주석과 설치된 Next.js 문서를 근거로 정리했고, 해당 부분에 표시했다. 수업 폴더의 `04_actions` 파일은 TODO 상태여서, 확인에 필요한 최소한만 복사본에서 채웠다.

## 문제 상황 (Task)

| 질문 | 확인 방법 |
|------|------|
| `'use server'` 함수는 정말 서버에서 실행되나? | 서버 로그 확인 |
| API 주소 없이 폼이 어떻게 서버 함수와 연결되나? | 응답 HTML 확인 |
| 서버 함수의 코드는 브라우저로 가나? | 브라우저용 JS 검색 |
| 처리 중/검증 결과는 화면에 어떻게 보이나? | 코드 구조 정리 |

## 해결 과정 (Action)

### 1. 흐름: 폼 제출 → 서버 함수 → 화면 갱신

```mermaid
sequenceDiagram
    participant U as 사용자
    participant F as form (action=createTodo)
    participant S as 서버 함수 createTodo ('use server')
    participant D as 데이터 (lib/todos.ts)
    U->>F: "추가" 클릭 (input name=title)
    F->>S: FormData 전달 (Next.js가 내부적으로 POST 요청)
    S->>D: addTodo(title)
    S->>S: revalidatePath('/actions')
    S-->>F: 완료
    F->>U: 최신 목록으로 화면 갱신
```

수업 코드의 중심은 두 파일이다.

```ts
// 수업 코드 (actions.ts) - 파일 맨 위에 'use server'
'use server';
import { revalidatePath } from 'next/cache';
import { addTodo, removeTodo } from '@/lib/todos';

export async function createTodo(formData: FormData) {
    console.log('[Server Action] createTodo 실행');       // 서버 터미널에 출력
    // ... formData.get('title') 로 값을 꺼내 addTodo, revalidatePath('/actions')
}
```

```tsx
// 수업 코드 (page.tsx, TODO 1을 채운 형태)
<form action={createTodo}>
    <input name="title" placeholder="할 일을 입력하세요" required />
    <SubmitButton>추가</SubmitButton>
</form>
```

수업 주석의 규칙:

| 규칙 | 내용 |
|------|------|
| `'use server'` | 파일 맨 위에 쓰면 그 파일이 `export`하는 **모든 async 함수**가 Server Action. 브라우저에서 호출해도 **실행은 서버**에서 |
| async 함수만 export | `'use server'` 파일에서는 타입·상수를 export할 수 없다 (그래서 `types.ts`가 따로 있다) |
| FormData | `<form action={함수}>`로 연결하면 매개변수로 **FormData**(입력값 묶음)가 전달되고, **input의 `name`이 FormData의 키** |
| 보안 | 누구나 호출할 수 있는 **공개 POST API와 같다.** 입력값 검증과 권한 확인은 반드시 서버에서 |
| `revalidatePath` | 데이터가 바뀌었으니 그 경로의 화면을 다시 만들라고 알림. 호출하지 않으면 데이터는 바뀌었는데 화면은 이전 상태로 남을 수 있다 |

> 설치된 Next.js 16.4.6 문서는 이 기능을 **Server Functions**라는 이름으로 설명하고(`use server` 지시어 문서), 수업은 **Server Actions**라고 부른다. 폼의 `action`에 연결된 Server Function이 Server Action이다. 용어가 둘 다 쓰이므로 검색할 때 같이 보면 좋다.

### 2. 실험 1: 서버 함수는 서버에서 실행된다

복사본에서 `createTodo`를 채워 `next build` → `next start`로 띄우고, 폼 제출을 흉내 내는 `POST` 요청을 보냈다. 서버 터미널에는 이렇게 찍혔다.

```text
[Server Action] createTodo 실행
```

브라우저 쪽이 아니라 **서버의 로그**에 찍혔다. 수업 TODO 3("할 일을 추가한 뒤 터미널 로그를 확인하자")과 같은 결과다.

### 3. 실험 2: API 주소 없이 폼이 연결된다

`/actions` 페이지의 응답 HTML에서 폼을 찾았다.

| 확인 | 결과 |
|------|------|
| `<form>` 개수 | 4개 (추가 폼 1 + 삭제 폼 3) |
| 추가 폼 안의 숨은 입력 | `<input type="hidden" name="$ACTION_ID_4019eaf5…">` |

`fetch('/api/...')` 같은 **주소가 코드에 없는데도**, 폼 안에 **서버 함수를 가리키는 ID**가 숨은 필드로 들어 있다. 수업 주석("Next.js가 내부적으로 POST 요청을 만들어 서버의 함수를 호출해준다. 백엔드 API(Controller)를 따로 만들고 `fetch('/api/...', { method: 'POST' })` 하던 과정이 사라진다")의 실체가 이 ID다. 수업 주석은 "JS가 로딩되기 전에도(또는 JS가 꺼져 있어도) 일반 HTML form처럼 동작한다"고도 하는데, 일반 `<form>`에 서버 함수 ID가 들어 있는 구조가 그 근거로 보인다. (JS 없이 제출되는 동작은 직접 확인하지 못했다.)

### 4. 실험 3: 서버 함수 코드는 브라우저로 가지 않는다

빌드된 브라우저용 JS 17개에서 함수 이름을 검색했다.

| 검색어 | 포함된 JS 파일 수 |
|------|:---:|
| `createTodo` | **0** |
| `deleteTodo` | **0** |

`'use server'` 함수의 코드는 브라우저로 전송되지 않는다. 대신 위의 ID로 서버 함수를 가리킨다. 그래서 서버 함수 안에서는 DB와 비밀 키를 안전하게 쓸 수 있다는 수업 설명과 맞는다.

### 5. 삭제: 폼 입력값이 없을 때는 `bind`

삭제에는 입력창이 없고 **어떤 항목인지(`id`)** 가 필요하다. 수업은 `bind`로 id를 미리 넣어서 전달한다.

```tsx
// 수업 TODO 2를 채운 형태
<form action={deleteTodo.bind(null, todo.id)}>
    <button type="submit">삭제</button>
</form>
```

```ts
export async function deleteTodo(id: number) { removeTodo(id); revalidatePath('/actions'); }
```

`deleteTodo.bind(null, todo.id)`는 "`id`가 이미 들어 있는 새 함수"를 만들어서, 폼이 호출하면 `deleteTodo(todo.id)`가 실행된다. 항목마다 폼이 있어서 각각 자기 `id`를 가진다. (앞에서 `<form>`이 4개였던 이유가 이것이다.)

### 6. 처리 중 표시: useFormStatus

```tsx
// 수업 코드 (SubmitButton.tsx)
'use client';
import { useFormStatus } from 'react-dom';

export default function SubmitButton({ children }: { children: ReactNode }) {
    const { pending } = useFormStatus();
    return <button type="submit" disabled={pending}>{pending ? '처리 중...' : children}</button>;
}
```

| 포인트 | 설명 |
|------|------|
| `pending` | 이 버튼을 감싼 `<form>`이 제출 중(Server Action 실행 중)이면 `true` |
| 위치 | **`<form>` 안쪽의 컴포넌트에서** 호출해야 한다 |
| 클라이언트 컴포넌트 | 훅이므로 `'use client'` → **폼은 서버 컴포넌트, 버튼만 클라이언트 컴포넌트**로 분리 |

이것은 [서버/클라이언트 컴포넌트 글]({{ site.baseurl }}/2026/12/14/nextjs-server-client-components/)의 "`'use client'`는 최대한 작은 부분에" 원칙이 적용된 예다. 수업의 `createTodo`는 `pending` 상태를 눈으로 보려고 0.5초 지연을 넣는다("실제 코드에서는 사용하지 않는다").

### 7. 서버가 검증하고 결과를 돌려준다: useActionState (회원가입)

할 일 목록은 "화면을 다시 그리는 것"으로 충분했다. 회원가입처럼 **서버의 처리 결과(검증 에러, 성공 메시지)를 화면에 보여야** 하면 `useActionState`를 쓴다. 이 흐름은 코드 구조로만 정리했고 **실행해서 확인하지는 않았다.** (수업 폴더의 `form` 관련 파일은 TODO 상태다.)

```tsx
// 수업 주석 (SignupForm.tsx)
const [state, formAction, isPending] = useActionState(서버함수, 초기상태);
```

| 값 | 의미 |
|------|------|
| `state` | Server Action이 **반환한 값**(에러 메시지, 성공 메시지) |
| `formAction` | `<form action={formAction}>`에 연결할 함수 |
| `isPending` | Server Action 실행 중이면 `true` → 버튼 비활성화, 로딩 문구 |

```ts
// 수업 주석 (form/actions.ts): useActionState와 함께 쓰는 Server Action은 매개변수가 두 개
export async function signup(prevState: SignupState, formData: FormData): Promise<SignupState> {
    const username = String(formData.get('username') ?? '').trim();
    ...
}
```

React 수업의 회원가입 폼(`useState` + `onChange`)과 비교하면 입력값을 **state로 관리하지 않는다.** 제출할 때 `FormData`로 한 번에 서버에 전달된다. 입력값 검증은 반드시 서버에서 한다("브라우저의 검증(`required`, `type="email"`)은 개발자 도구로 쉽게 우회할 수 있기 때문"이라는 수업 주석).

여기서 [TypeScript 글]({{ site.baseurl }}/2026/12/14/typescript-static-type-any-unknown/)의 개념이 쓰인다. `formData.get()`의 반환 타입은 `FormDataEntryValue | null`(= `string | File | null`)이라서, **타입 좁히기**로 문자열인지 확인해야 한다. 수업 코드의 `String(formData.get('username') ?? '')`가 그 처리다.

### 8. 시행착오

- **끝까지 확인하지 못한 부분이 있다.** 서버에서 `createTodo`가 실행되는 것까지는 로그로 확인했지만, 추가한 할 일이 `/actions` 화면에 나타나는지는 확인하지 못했다. 제 요청 형식이 Next.js가 폼 제출을 보낼 때의 형식과 맞지 않아서, 응답이 74바이트로 짧고 값이 반영되지 않았다. 브라우저에서 눌러 보는 것이 가장 확실한 확인 방법이라서, 이 글에서는 반영 여부를 "확인함"으로 쓰지 않았다.
- `/actions`가 빌드 결과에서 `○`(정적)였다. 정적 페이지에서 `revalidatePath`로 갱신이 일어나는 과정은 이전 글의 ISR 동작과 연결되는 부분인데, 이번 실험에서는 그 연결을 직접 확인하지 못했다. 수업 주석의 설명과 `revalidatePath` 공식 문서("특정 경로의 캐시된 데이터를 필요할 때 무효화")를 참고해야 한다.
- 처음 `POST` 요청을 폼 필드만 담아 보냈더니 `405`가 나왔다. Server Action 요청에는 액션을 식별하는 별도 형식(헤더/필드)이 필요하다는 것을 알게 됐다. 이 형식은 Next.js가 내부적으로 만들어 주는 것이라, 직접 흉내 내지 말고 브라우저에서 확인하는 편이 낫다.

## 결과 (Result)

| 확인한 것 | 결과 |
|------|------|
| `'use server'` 함수의 실행 위치 | 서버 터미널에 `[Server Action] createTodo 실행` 출력 |
| `<form action={서버함수}>` 의 HTML | 폼 안에 `$ACTION_ID_…` 숨은 입력 (API 주소 없음) |
| 서버 함수 코드(`createTodo`, `deleteTodo`) | 브라우저용 JS에 **0개** 포함 |
| 할 일 추가 후 화면 반영 | **직접 확인하지 못함** (수업 주석 기준 정리) |
| `useActionState` 회원가입 폼 | **실행 확인 안 함** (구조만 정리) |

- Server Actions의 핵심은 **"서버 함수를 폼에 연결하면, 호출·FormData 전달·화면 갱신까지 Next.js가 이어 준다"** 는 것이다. 그래서 `fetch`, `useState`, `onSubmit`, `e.preventDefault()`가 줄어든다.
- 대신 서버 함수는 **공개 POST 엔드포인트와 같다**는 점을 기억해야 한다. 입력값 검증과 권한 확인은 서버 함수 안에서 해야 한다.

## 더 학습하면 좋은 개념

- **서버 함수 보안 (인증/권한, 입력 검증, Zod 등 스키마 검증)** — 수업이 반복해서 강조한 "서버에서 검증"을 실제 라이브러리와 함께 구현하는 방법이다. Server Actions를 서비스에 쓰기 전 필수다.
- **`revalidatePath` / `revalidateTag`와 캐시 무효화** — 이번에 확인하지 못한 "화면 갱신" 부분의 원리다. 이전 글의 ISR과 이어서 보면 이해가 쉽다.
- **낙관적 업데이트 (`useOptimistic`)** — 서버 응답을 기다리지 않고 화면을 먼저 바꾸는 패턴이다. `pending` 표시 다음 단계의 사용자 경험 개선이다.
- **Route Handler (`route.ts`)와의 비교** — 외부(모바일 앱 등)에서 호출할 API가 필요하면 Server Actions 대신 Route Handler를 쓴다. 두 방식의 선택 기준을 알아 두면 좋다.
- **프로그레시브 인핸스먼트** — JS 없이도 폼이 동작하는 설계 개념이다. 수업 주석이 언급한 "JS가 꺼져 있어도 일반 HTML form처럼 동작" 부분의 원리다.

## 참고 자료

- [Next.js 공식 문서 - Mutating Data](https://nextjs.org/docs/app/getting-started/mutating-data)
- [Next.js 공식 문서 - use server](https://nextjs.org/docs/app/api-reference/directives/use-server)
- [Next.js 공식 문서 - revalidatePath](https://nextjs.org/docs/app/api-reference/functions/revalidatePath)
- [React 공식 문서 - Server Functions](https://react.dev/reference/rsc/server-functions)
- [React 공식 문서 - useActionState](https://react.dev/reference/react/useActionState)
- [React 공식 문서 - useFormStatus](https://react.dev/reference/react-dom/hooks/useFormStatus)
- [MDN - FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData)
