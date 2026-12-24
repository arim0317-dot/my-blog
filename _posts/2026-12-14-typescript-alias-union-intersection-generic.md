---
layout: post
title: "Java의 DTO·null·List<T>를 TypeScript로 - 타입 별칭, 유니온/인터섹션, 제네릭"
date: 2026-12-14 08:10:00 +0900
series: "TypeScript"
categories: [TypeScript]
tags: [typescript, type-alias, union, intersection, generic]
mermaid: true
module: "Module 3"
---

## 들어가며 (Situation)

[앞 글]({{ site.baseurl }}/2026/12/14/typescript-static-type-any-unknown/)에서 기본 타입과 `any`/`unknown`을 봤다. 이번에는 수업의 `02_alias`, `03_union-intersection`, `04_generic` 세 폴더를 정리한다. 수업 주석이 계속 **Java와 비교**하는 것이 특징이다. `type`은 DTO, `| null`은 값이 없을 수 있는 경우, 제네릭은 `List<MemberDTO>`에 해당한다.

> 이 글의 출력은 수업 프로젝트(TypeScript 7.0.2, tsx 4.23)를 scratchpad에 복사해서 `tsx`로 실행하고, 일부러 틀린 코드를 `tsc`로 검사해 얻은 실제 결과다.

## 문제 상황 (Task)

기본 타입만으로는 곧 한계에 부딪힌다.

| 상황 | 기본 타입만 쓰면 생기는 문제 |
|------|------|
| 같은 객체 구조를 여러 곳에서 사용 | 타입을 **매번 반복 작성**, 구조가 바뀌면 모든 곳을 찾아 수정 |
| "로그인했으면 사용자, 아니면 없음" | 값이 `null`일 수 있는데 어떻게 표현하고 안전하게 쓰나? |
| 두 타입의 속성을 모두 가진 값 | 속성을 다시 전부 적어야 함 |
| 담긴 값 타입만 다른 같은 로직 (`getFirst`) | 타입마다 함수를 새로 만들거나 `any`를 써야 함 |

## 해결 과정 (Action)

```mermaid
flowchart TD
    P["문제: 구조 반복 / null / 결합 / 타입만 다른 같은 로직"] --> A["type 별칭: 구조에 이름 붙이기"]
    P --> U["유니온 A | B: 'A이거나 B'"]
    P --> I["인터섹션 A & B: 'A이면서 B'"]
    P --> G["제네릭 &lt;T&gt;: 타입을 매개변수로"]
```

### 1. 타입 별칭 `type`: 구조에 이름 붙이기

```ts
// 수업 코드 (01_type-alias.ts)
type User = { id: number, name: string, age: number }

const user1 : User = {id: 1, name: 'raccoon', age: 20};
const user2 : User = {id: 1, name: 'tiger', age: 40};
```

수업 주석처럼 "여러 곳에서 쓰이는 구조를 미리 `type`으로 선언해 두고 별칭으로 타입 주석을 쓴다" = **Java의 DTO 같은 역할**이다. 구조가 바뀌면 `type User` 한 곳만 고치면 된다. 이 `User` 타입은 Next.js 챕터에서 그대로 쓰인다(`lib/users.ts`의 `export type User`).

### 2. 유니온 `|`: "A이거나 B"

```ts
let id : string | number | boolean;
id = 1;  id = 'user01';  id = true;      // 셋 다 가능
```

가장 많이 쓰는 형태는 **`null`과의 유니온**이다. 수업 예제는 "로그인했으면 이름, 아니면 로그인 요청"이다.

```ts
// 수업 코드 (01_union.ts)
function printUserName(user : User | null) : void {
    if(user === null){ console.log('로그인 해주세요~'); return; }
    console.log(`${user.name} 님 환영합니다~`);
}
```

```text
로그인 해주세요~
raccoon 님 환영합니다~
```

여기서 `if (user === null) return;` 한 줄이 중요하다. 이 줄을 지우고 `user.name`을 바로 쓰면 어떻게 될까?

```text
error TS18047: 'user' is possibly 'null'.
```

TS가 `null`일 가능성을 알려 준다. **`null` 확인을 거친 뒤에는 `user`가 `User`로 좁혀져서** `user.name`을 쓸 수 있다. JS였다면 `null`이 들어오는 순간 `Cannot read properties of null` 에러가 실행 중에 터졌을 부분이다. (이 JS 에러는 실행해 보지 않은 일반 지식이다.)

그 외에 union 범위 밖의 값을 넣으면 이렇게 막힌다.

```text
error TS2322: Type 'null' is not assignable to type 'string | number | boolean'.
```

### 3. 인터섹션 `&`: "A이면서 B"

```ts
// 수업 코드 (02_intersection.ts)
type Person  = { name: string, age: number }
type Student = { school: string, salary: number }
type StudentPerson = Person & Student;

const sp : StudentPerson = {name: "조평훈", age: 20, school: "을지대", salary: 300000};
```

**모든 속성을 다 가진** 새 타입이 만들어진다. 하나라도 빠지면 컴파일 에러다.

```text
error TS2322: Type '{ name: string; age: number; }' is not assignable to type 'Person & Student'.
  Type '{ name: string; age: number; }' is missing the following properties from type 'Student': school, salary
```

| | 유니온 `A \| B` | 인터섹션 `A & B` |
|------|------|------|
| 의미 | A 이거나 B | A 이면서 B |
| 값이 가져야 하는 것 | 둘 중 하나의 구조 | **둘의 속성 전부** |
| 대표 용도 | `User \| null`, 여러 형태 허용 | 여러 타입을 합쳐 새 타입 만들기 |

### 4. 제네릭 `<T>`: 타입을 매개변수로

```ts
// 수업 코드 (01_generic.ts)
function test<T>(value : T) : T { return value; }

const num = test<number>(10);   // 타입 주석으로 명시
const str = test('raccoon');    // 타입 추론: T = string
```

`T`는 **함수를 호출할 때 전달된 값에 따라 정해지는** 타입이다. 수업의 `getFirst`가 실용적인 예다.

```ts
function getFirst<T>(list : T[]) : T { return list[0]; }
console.log(getFirst<Member>(memberList));
```

```text
{ id: 1, name: 'raccoon' }
```

`memberList`가 `Member[]`이면 `T`는 `Member`가 되고, 결과도 `Member`로 나온다. 수업 주석대로 **Java의 `List<MemberDTO>`와 같은 의미**다. 제네릭이 없다면 `any`를 써서 타입을 잃거나, 타입마다 함수를 따로 만들어야 한다.

결과 타입이 정확히 유지되는지도 확인했다.

```ts
const n: string = getFirst<number>([1, 2]);   // number를 string에 넣으려는 실수
```

```text
error TS2322: Type 'number' is not assignable to type 'string'.
```

`getFirst<number>`의 반환값이 `number`로 **정확히 추적**되기 때문에 잘못된 대입을 잡는다. `any`를 썼다면 이 실수는 조용히 통과했을 것이다.

### 5. 한눈에 정리

| 문법 | 한 줄 요약 | Java 비교 |
|------|------|------|
| `type X = {...}` | 구조에 이름 붙이기 | DTO / 클래스 |
| `A \| B`, `User \| null` | 둘 중 하나, 값이 없을 수도 있음 | `Optional` 비슷한 쓰임 |
| `A & B` | 둘의 속성 전부 | 다중 구현(인터페이스 합치기) 비슷한 느낌 |
| `<T>` | 호출 시 타입이 정해짐 | `List<MemberDTO>` |

### 6. 시행착오

- `User | null` 예제를 처음 읽을 때 `if (user === null)` 줄을 **"형식적인 검사"** 로 생각했다. 그 줄을 지워서 `TS18047`을 직접 보고 나서야, 이 줄이 **타입을 `User | null`에서 `User`로 좁혀 주는** 역할이라는 것을 이해했다.
- 제네릭의 `T`를 "아무 타입"으로만 이해하면 `any`와 같다고 착각하기 쉽다. `getFirst<number>`의 결과를 `string`에 넣어 보니, `T`는 **호출마다 하나로 고정되어 추적되는** 타입이라는 차이가 보였다. 같은 실수를 `any`로 쓰면 잡히지 않는다.
- 수업 프로젝트에는 `interface`가 나오지 않는다. `type`만 배우고 `interface`와의 차이는 다루지 않아서, 아래 "더 학습" 항목으로 남겼다.

## 결과 (Result)

| 확인한 것 | 결과 |
|------|------|
| `User` 타입 별칭 재사용 | `user1`, `user2` 같은 구조를 한 곳에서 관리 |
| `printUserName(null)` / `(user)` | `로그인 해주세요~` / `raccoon 님 환영합니다~` |
| `null` 확인 없이 `user.name` | `TS18047: 'user' is possibly 'null'` |
| 인터섹션에서 속성 누락 | `school, salary` 누락을 정확히 지적 |
| `getFirst<Member>(memberList)` | `{ id: 1, name: 'raccoon' }` |
| `getFirst<number>` 결과를 `string`에 대입 | `TS2322` 에러 |

- `type`은 **구조 반복을 없애고**, `|`는 **null 가능성을 타입에 드러내고**, `&`는 **타입을 합치고**, `<T>`는 **타입을 잃지 않으면서 재사용**하게 해 준다.
- 이 네 가지는 다음 글(Next.js)에서 그대로 쓰인다. `User | undefined`(게시글 조회), `Promise<{ id: string }>`(params), `useState<User[]>`(제네릭).

## 더 학습하면 좋은 개념

- **`interface`와 `type`의 차이** — 둘 다 객체 구조를 표현하는데 확장 방식과 선언 병합이 다르다. 실제 코드에서 두 가지를 모두 만나므로 선택 기준을 알아 두면 좋다.
- **판별 유니온 (Discriminated Union)** — `{ type: 'success' } | { type: 'error' }`처럼 공통 속성으로 유니온을 안전하게 구분하는 패턴이다. 성공/실패 상태를 다루는 코드에서 자주 쓴다.
- **제네릭 제약 (`<T extends ...>`)** — `T`가 아무 타입이나 될 수 있는 것을 제한하는 방법이다. 제네릭 함수에서 속성에 접근하려면 필요해진다.
- **유틸리티 타입 (`Partial`, `Pick`, `Omit`, `Record`)** — 기존 타입을 변형해 새 타입을 만든다. 수업 Next.js 코드에도 `Record<string, string>`이 등장한다.
- **옵셔널 체이닝 `?.`과 널 병합 `??`** — `null` 가능성을 코드에서 간결하게 다루는 JS/TS 문법이다. Next.js 수업 코드의 `usePathname() ?? ''`에서 바로 쓰인다.

## 참고 자료

- [TypeScript 공식 문서 - Everyday Types (Type Aliases, Union Types)](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript 공식 문서 - Object Types (Intersection Types)](https://www.typescriptlang.org/docs/handbook/2/objects.html#intersection-types)
- [TypeScript 공식 문서 - Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [TypeScript 공식 문서 - Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [TypeScript 공식 문서 - Utility Types](https://www.typescriptlang.org/docs/handbook/utility-types.html)
