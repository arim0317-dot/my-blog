---
layout: post
title: "'10 + \"20\"'이 1020이 되는 JS를 컴파일 시점에 막기 - TypeScript 정적 타입, 타입 추론, any와 unknown"
date: 2026-12-14 08:00:00 +0900
series: "TypeScript"
categories: [TypeScript]
tags: [typescript, static-typing, any, unknown, tsc]
mermaid: true
module: "Module 3"
---

## 들어가며 (Situation)

React 다음 챕터인 Next.js는 **TypeScript로** 작성한다. 수업의 `13_Next/01_typescript`는 Next.js에 들어가기 전에 TypeScript를 먼저 배우는 챕터다. 수업 주석의 정의는 한 줄이다. **"JavaScript에 타입 문법을 추가한 언어"** 이고, 브라우저와 Node.js는 TS를 이해하지 못하므로 `tsc`(TypeScript compiler)가 TS → JS로 번역해서 쓴다.

이 글은 수업의 `00_intro`와 `01_type` 두 폴더(타입 주석, 추론, 배열·튜플·객체, `any`/`unknown`, 함수 타입)를 **"어떤 실수를 언제 잡아 주는가"** 중심으로 정리한다.

> 이 글의 출력은 수업 프로젝트(TypeScript 7.0.2, tsx 4.23)를 scratchpad에 복사해서 `tsx`로 실행하고, 일부러 틀린 코드를 `tsc`로 검사해 얻은 실제 결과다.

## 문제 상황 (Task)

JS는 변수에 무엇이든 들어갈 수 있는 **동적 타입** 언어라서, 실수가 **실행해 봐야** 드러난다. 수업의 첫 코드가 그 예다.

```ts
// 수업 코드 (hello.ts)
function js(a: any, b: any) { return a + b; }
console.log('js 방식의 문제: ', js(10, '20'));
```

```text
js 방식의 문제:  1020        ← 30이 아니라 문자열 이어붙이기 "1020"
```

에러도 없이 `1020`이 나온다. 이 글에서 확인하려는 것은 세 가지다.

| 질문 | 확인 방법 |
|------|------|
| 같은 실수를 TS는 언제, 어떤 메시지로 알려 주나? | `tsc`로 틀린 코드 검사 |
| `any`는 정말 "TS를 쓰는 이유를 포기"하는 것인가? | `any`로 작성한 코드를 실제 실행 |
| `unknown`은 `any`와 무엇이 다른가? | 두 코드를 같이 컴파일 |

## 해결 과정 (Action)

### 1. TS가 동작하는 흐름: 실행 전에 검사한다

```mermaid
flowchart LR
    A["코드 작성 (.ts)"] --> B{"tsc 타입 검사"}
    B -->|"타입 오류"| C["컴파일 에러 (실행 전에 발견)"]
    B -->|"통과"| D["JS로 변환 (.js)"]
    D --> E["Node.js / 브라우저에서 실행"]
    E -.->|"타입은 사라짐"| F["실행 시점에는 JS와 동일"]
```

핵심은 **타입 검사가 "컴파일 시점"에 끝난다**는 점이다. 수업 코드의 `ts(a: number, b: number): number`는 Java처럼 변수/매개변수/반환값의 타입을 미리 정해 두고, 틀리면 실행하기 전에 에러를 낸다.

실제로 `ts(10, '20')`을 `tsc`로 검사했다.

```text
error TS2345: Argument of type 'string' is not assignable to parameter of type 'number'.
```

JS에서는 `1020`을 **조용히** 만들던 코드가, TS에서는 **빨간 줄과 에러 메시지**로 드러난다. 수업 주석의 "협업 시 다른 사람이 작성한 코드의 문맥을 이해하기 쉬워진다"는 장점도 같은 이유다. 함수 시그니처만 봐도 무엇을 넣어야 하는지 알 수 있다.

### 2. tsconfig.json: 꼭 필요한 옵션만

수업의 `tsconfig.json`은 `npx tsc --init`이 만드는 수많은 옵션 중 필요한 것만 남겼다.

| 옵션 | 의미 |
|------|------|
| `target: es2022` | 변환 결과 JS의 문법 버전 |
| `module: nodenext` | `import`/`export` 방식 (Node.js 기준) |
| `moduleDetection: force` | 모든 파일을 독립된 모듈로 취급 → 파일끼리 **변수 이름이 겹쳐도 에러 없음** |
| `rootDir` / `outDir` | `.ts` 원본 위치 / 변환 결과 `.js`가 생기는 위치(`dist`) |
| **`strict: true`** | 엄격한 타입 검사 (null 체크, 암묵적 any 금지 등) → **항상 켠다** |
| `skipLibCheck` | `node_modules` 안 타입 파일 검사 생략 (속도) |

`moduleDetection: force`는 수업 폴더 구조와 직결된다. `01_type/01_basic-type.ts`의 `let name`과 `03_union-intersection/01_union.ts`의 `type User`처럼 파일마다 같은 이름이 나오는데, 이 옵션 덕분에 충돌하지 않는다.

> TS 7.0.2에서는 한 가지가 달랐다. 파일 이름을 명령줄에 직접 넘기면서 `tsconfig.json`이 있으면 `error TS5112: tsconfig.json is present but will not be loaded ... Use '--ignoreConfig'`라는 에러가 났다. 옵션을 직접 줄 때는 `--ignoreConfig`가 필요했고, 프로젝트 전체 검사(`npx tsc --noEmit`)는 에러 없이 통과(exit 0)했다.

### 3. 타입 주석과 타입 추론

수업 주석: "변수명 뒤에 `: 타입`을 지정한다(타입 주석). 초기값을 할당하면 TS가 알아서 타입을 정한다(타입 추론)."

```ts
// 수업 코드 (01_basic-type.ts)
let name : string = 'raccoon';   // 타입 주석
let age = 20;                    // 타입 추론 → number
```

| 종류 | 문법 | 설명 |
|------|------|------|
| 배열 | `number[]` / `Array<number>` | 앞의 `타입[]`이 가장 많이 쓰임. 뒤는 **제네릭** 형태 |
| 튜플 | `[string, number]` | **길이와 각 위치의 타입이 고정**된 배열 |
| 객체 | `{ readonly id: number, name: string, email?: string }` | `readonly`는 읽기 전용, `?`는 있어도 없어도 되는 선택 속성 |

이 규칙을 일부러 어겨서 `tsc`가 뭐라고 하는지 확인했다.

| 잘못된 코드 | 실제 에러 메시지 |
|------|------|
| `menu.id = 2;` (readonly) | `TS2540: Cannot assign to 'id' because it is a read-only property.` |
| `menu.price = 2000;` (없는 속성) | `TS2339: Property 'price' does not exist on type '{ readonly id: number; name: string; email?: string \| undefined; }'.` |
| `['raccoon', 20, 'x']` (튜플 길이) | `TS2322: Type '[string, number, string]' is not assignable to type '[string, number]'. Source has 3 element(s) but target allows only 2.` |

에러 메시지가 "무엇이 왜 안 되는지"까지 말해 준다. 특히 마지막 줄 "Source has 3 element(s) but target allows only 2."는 그대로 읽으면 원인이 나온다.

### 4. any: 컴파일은 통과하고, 실행에서 터진다

수업 주석: "`any`는 타입 검사를 포기한다. TS를 사용하는 이유를 포기한다." 실제로 그런지 수업 코드를 `tsx`로 실행했다.

```ts
// 수업 코드 (01_basic-type.ts)
let test : any = 'hi';
test = 20;                       // any라서 어떤 값이든 들어간다
console.log(test.toUpperCase()); // 컴파일은 통과
```

```text
TypeError: test.toUpperCase is not a function      ← 컴파일이 아니라 "실행" 시점의 에러
```

`tsc`는 통과시키고, 실행하는 순간 `number`에는 `toUpperCase`가 없다는 JS 에러가 났다. 수업 주석("컴파일 시점에는 에러가 발생하지 않지만 런타임 시점에 에러가 발생")이 그대로 재현된다. `any`를 쓴 순간 그 변수는 **JS처럼 동작**한다.

### 5. unknown: "안전한 any"

```ts
// 수업 코드 (01_basic-type.ts)
let test2 : unknown = 'hi';
if (typeof test2 === 'string') {
    console.log(test2.toUpperCase());   // 이 블록 안에서는 string이 확실하다
}
```

`unknown`도 어떤 값이든 **넣을 수는** 있다. 차이는 **꺼내 쓸 때**다. 타입 확인 없이 쓰면 컴파일에서 막힌다.

```text
error TS18046: 't2' is of type 'unknown'.        ← t2.toUpperCase() 를 바로 호출했을 때
```

| 구분 | `any` | `unknown` |
|------|------|------|
| 값 넣기 | 무엇이든 | 무엇이든 |
| 쓰기 전 타입 확인 | **불필요** (그냥 사용 가능) | **필요** (`typeof` 등으로 좁혀야 함) |
| 잘못 쓰면 | 컴파일 통과 → **실행 중 에러** | **컴파일 에러** |
| 어울리는 곳 | 가급적 쓰지 않음 | 외부 API 응답, `json()` 결과 등 타입을 미리 알 수 없는 값 |

`typeof test2 === 'string'`처럼 조건문으로 타입을 확인하면 그 블록 안에서는 타입이 좁혀진다(타입 좁히기). 이 개념은 다음 글의 `null` 처리와 Next.js의 `FormData` 처리에서 계속 나온다.

### 6. 함수 타입

```ts
// 수업 코드 (02_function-type.ts)
function add(a: number, b: number): string { return " a+b 의 결과 : " + (a + b); }
const multiply = (a: number, b: number): void => console.log(a * b);
```

`function 함수명(매개변수: 타입): 반환타입` 형태이고, 반환값이 없으면 `void`다. 실행 결과는 `a+b 의 결과 : 30`, `200`이다. `add`가 숫자가 아니라 **문자열을 반환하도록** 선언된 것이 눈에 띄는데, 반환 타입을 `number`로 바꾸면 `return` 문에서 컴파일 에러가 난다. (이 변경은 실행해 보지 않은 설명이다.) 반환 타입도 "약속"이라는 점을 보여 주는 예제다.

### 7. 시행착오

- 처음에는 틀린 코드를 `tsc 파일명`으로 검사했다가 앞에서 본 `TS5112`가 나서 멈췄다. 에러 메시지가 해결책(`--ignoreConfig`)까지 알려 줘서 바로 해결했지만, **TS 버전이 바뀌면 CLI 동작도 달라진다**는 것을 알게 됐다.
- `any` 실험은 `tsc --noEmit`만 돌렸다면 "통과"라는 결과만 보고 문제없다고 착각했을 것이다. `tsx`로 **실제 실행**까지 해야 `TypeError`가 보였다. "컴파일 통과 ≠ 안전"이라는 `any`의 함정을 직접 겪은 셈이다.

## 결과 (Result)

| 확인한 것 | 결과 |
|------|------|
| `js(10, '20')` | 에러 없이 `1020` 출력 (실행 시점에도 조용히 틀림) |
| `ts(10, '20')` | 컴파일 에러 `TS2345` (실행 전 발견) |
| `readonly` 수정 / 없는 속성 / 튜플 길이 | 각각 `TS2540` / `TS2339` / `TS2322` |
| `any` + `toUpperCase()` | 컴파일 통과, **실행 중** `TypeError` |
| `unknown` + 직접 사용 | 컴파일 에러 `TS18046` |
| 수업 프로젝트 전체 `tsc --noEmit` | 에러 0개 (exit 0) |

- TS의 가치는 **"실수를 실행 전에, 읽기 쉬운 메시지로 알려 주는 것"** 이다.
- `any`는 그 가치를 꺼 버리는 스위치이고, 타입을 모를 땐 `unknown` + 타입 좁히기를 쓴다.

## 더 학습하면 좋은 개념

- **타입 좁히기 (Narrowing)** — `typeof`, `=== null`, `in` 등으로 블록 안의 타입을 확정하는 방법이다. `unknown`, `null` 유니온, 외부 데이터 처리에서 반복해서 쓰인다.
- **`strict` 옵션의 세부 항목 (`strictNullChecks`, `noImplicitAny`)** — `strict: true`가 실제로 켜는 규칙들이다. 이 글의 `null`·암묵적 `any` 에러가 어느 옵션에서 나오는지 알면 설정을 이해하게 된다.
- **구조적 타이핑 (Structural Typing)** — TS는 이름이 아니라 "모양"이 같으면 같은 타입으로 취급한다. Java와 가장 크게 다른 점이라 알아 두면 에러 메시지가 읽힌다.
- **`as const`와 리터럴 타입** — `readonly`의 확장으로, 값 자체를 타입으로 고정한다. Next.js 코드에서 자주 만난다.
- **`.d.ts` 타입 선언 파일 (`@types/*`)** — 수업의 `@types/node`, `@types/react`가 하는 일이다. JS 라이브러리에 타입을 입히는 방식을 이해하게 된다.

## 참고 자료

- [TypeScript 공식 문서 - Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript 공식 문서 - Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [TypeScript 공식 문서 - More on Functions](https://www.typescriptlang.org/docs/handbook/2/functions.html)
- [TypeScript 공식 문서 - TSConfig Reference](https://www.typescriptlang.org/tsconfig/)
- [TypeScript 공식 문서 - The Basics (static type-checking)](https://www.typescriptlang.org/docs/handbook/2/basic-types.html)
