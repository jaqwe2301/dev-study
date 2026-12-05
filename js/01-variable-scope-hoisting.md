# [JS] 변수 · 스코프 · 호이스팅 다시 보기 (feat. 클로저)

자바스크립트 기초부터 다시 공부하기로 하면서, 가장 먼저 짚고 갈 부분이 변수와 스코프였다.\
매일 쓰는 `let`, `const`지만 그 뒤에 어떤 규칙이 있는지 차근차근 정리해 보려 한다.

이번 글의 흐름은 다음과 같다.

```mermaid
%%{init: {'themeVariables': {'fontSize': '18px'}}}%%
flowchart LR
  S[스코프] --> SC[스코프 체인]
  SC --> C((클로저))
  SC -.갈림길.-> H[호이스팅]
  H -.-> EC[실행 컨텍스트]
  C -.-> EC
  C -.응용.-> R[React useState]

  style C fill:#ffb400,stroke:#7a5200,color:#1a1a1a
```

실선은 이번 글의 흐름, 점선은 연결된 개념이다.

---

> **스코프란 무엇일까?**

**스코프(scope)** 는 변수를 사용할 수 있는 범위다.\
변수를 <ins>어디서 선언했는지</ins>에 따라 <ins>어디까지 쓸 수 있는지</ins>가 정해진다.

```mermaid
%%{init: {'themeVariables': {'fontSize': '18px'}}}%%
flowchart TB
  subgraph G[전역 스코프]
    g1["전역에서 선언 → 어디서든 사용"]
    subgraph F[함수 스코프]
      f1["함수 안에서 선언 → 그 함수 안에서만 사용"]
      subgraph B["블록 스코프 { }"]
        b1["블록 안에서 선언 → 그 블록 안에서만 사용"]
      end
    end
  end
```

- **전역**에서 선언한 변수는 어디서든 쓸 수 있다.
- **함수** 안에서 선언한 변수는 그 함수 안에서만 쓸 수 있다.
- **블록 `{ }`** 안에서 선언한 변수는 그 블록 안에서만 쓸 수 있다.

여기서 중요한 점은 <ins>안쪽에서는 바깥쪽 변수를 쓸 수 있지만, 바깥쪽에서는 안쪽 변수를 쓸 수 없다</ins>는 것이다.

#### ❓ 그럼 `var`는 어떨까?

`let`, `const`는 블록 스코프를 따르지만, `var`는 블록을 무시하고 함수 스코프를 따른다.\
그래서 `if`나 `for` 블록 안에서 선언한 `var`를 블록 밖에서도 쓸 수 있다.

```js
function test() {
  if (true) {
    var a = 1;   // var: 블록을 무시하고 test() 전체에서 사용 가능
    let b = 2;   // let: 이 if 블록 안에서만 사용 가능
  }

  console.log(a); // 1
  console.log(b); // ❌ ReferenceError: b는 블록 밖에서 사용 불가
}
```

#### 🚫 그래서 `var`는 쓰지 않는다

블록 밖으로 새어 나가고, 같은 이름으로 다시 선언해도 에러가 나지 않아서 의도치 않게 값을 덮어쓰기 쉽다.

```js
var user = 'kim';
var user = 'lee'; // 에러 없이 덮어씀
let item = 'a';
let item = 'b';   // ❌ SyntaxError: 이미 선언된 이름
```

그래서 ES6(2015) 이후로는 `let`, `const`를 쓰는 게 일반적인 권고다.

- [ESLint `no-var`](https://eslint.org/docs/latest/rules/no-var): `var` 사용 자체를 경고하는 규칙
- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript#references): 기본은 `const`, 재할당이 필요할 때만 `let`, `var`는 사용하지 않기

---

> **변수는 어떤 순서로 찾을까?**

#### 🔗 스코프 체인(scope chain)

변수를 사용하면 자바스크립트는 `가장 안쪽 스코프부터 바깥쪽으로` 한 칸씩 올라가며 그 변수를 찾는다.\
이렇게 이어진 스코프의 경로를 **스코프 체인**이라고 한다. 끝까지 없으면 `ReferenceError`가 난다.

```mermaid
%%{init: {'themeVariables': {'fontSize': '18px'}}}%%
flowchart LR
  B[블록 스코프] --> F[함수 스코프] --> G[전역 스코프] --> X[없으면 ReferenceError]
```

코드로 보면 다음과 같다.

```js
const globalVar = '전역'; // 전역 스코프: 어디서든 사용 가능

function outer() {
  const funcVar = '함수'; // 함수 스코프: outer() 안에서만

  if (true) {
    const blockVar = '블록'; // 블록 스코프: 이 { } 안에서만

    // blockVar → 블록에서 찾음
    // funcVar → 블록에 없으니 함수에서 찾음
    // globalVar → 함수에도 없으니 전역에서 찾음
    console.log(globalVar, funcVar, blockVar); // 전역 함수 블록
  }

  console.log(blockVar); // ❌ ReferenceError: 블록 밖에서는 찾을 수 없음
}
```

---

> **끝난 함수의 변수가 살아 있다고?**

#### 🎒 클로저(closure)

보통 함수 안에서 선언한 변수는 <ins>함수 실행이 끝나면 사라진다.</ins>\
그런데 함수 안에서 또 다른 함수를 만들어 반환하면 이야기가 달라진다.

```js
function makeCounter() {
  let count = 0; // makeCounter() 안에서 선언한 변수

  // 안쪽 함수: 바깥 함수의 count를 사용한다
  return () => ++count;
}

const a = makeCounter(); // makeCounter()는 여기서 실행이 끝난다
a(); // 1
a(); // 2  ← 끝난 함수의 count가 사라지지 않았다
```

`makeCounter()`는 이미 끝났는데, `a()`를 부를 때마다 `count`가 계속 올라간다.\
반환된 안쪽 함수가 아직 `count`를 쓰고 있기 때문에, 자바스크립트가 `count`를 지우지 않고 남겨 둔 것이다.

이처럼 **함수가 선언될 때 주변에 있던 변수를 기억해서, 바깥 함수가 끝난 뒤에도 계속 쓸 수 있는 것**을 **클로저**라고 한다.

#### ❓ 여러 번 만들면 같은 `count`를 쓸까?

아니다. `makeCounter()`를 부를 때마다 새로운 `count`가 만들어지고, 각 함수는 자기 `count`만 기억한다.

```js
const a = makeCounter();
const b = makeCounter();

a(); // 1
a(); // 2
b(); // 1  ← a와는 별개의 count
```

#### 💡 클로저는 어디에 쓸까?

1️⃣ **값 숨기기**: `count`는 바깥에서 직접 바꿀 수 없고, 반환된 함수로만 바꿀 수 있다.\
2️⃣ **상태 유지**: 함수가 끝나도 값을 기억해야 할 때 쓴다.\
3️⃣ **React**: `useState`, 이벤트 핸들러, `useEffect` 안의 함수도 선언될 때의 값을 기억하는 클로저다.

```js
function Counter() {
  const [count, setCount] = useState(0);

  // handleClick은 Counter가 렌더링될 때의 count 값을 기억하는 클로저
  const handleClick = () => setCount(count + 1);

  return <button onClick={handleClick}>{count}</button>;
}
```

---

> **선언보다 먼저 쓰면 어떻게 될까?**

#### ⬆️ 호이스팅(hoisting)

아래 코드는 변수를 선언하기 <ins>전에</ins> 사용했다. 에러가 날 것 같은데, 결과는 `undefined`다.

```js
console.log(x); // undefined (에러가 아님)
var x = 1;
```

자바스크립트는 코드를 실행하기 전에 **선언만 먼저 쭉 읽어서 저장**해 두기 때문이다.\
자바스크립트 입장에서 보면 아래 순서로 처리된다.

```js
var x;          // 1단계: 실행 전에 선언만 먼저 읽어서 저장 (값은 undefined)
console.log(x); // 2단계: 위에서부터 실행 → undefined
x = 1;          // 이 줄에서 값이 들어감
```

정리하면, <ins>**호이스팅은 코드를 실행하기 전에 선언을 먼저 쭉 읽어서 저장해 두는 것**</ins>이다.\
그래서 `console.log(x)` 줄을 실행할 때 자바스크립트는 이미 `x`를 저장해 둔 상태라, 에러 대신 저장해 둔 값 `undefined`를 꺼내 준다.

```mermaid
%%{init: {'themeVariables': {'fontSize': '18px'}}}%%
flowchart LR
  A["1단계 준비<br/>선언만 먼저 읽어서 저장"] --> B["2단계 실행<br/>위에서부터 한 줄씩"]
```

선언 방식마다 1단계에서 하는 일이 다르다.

| 선언 | 1단계에서 | 선언 전에 쓰면 |
| --- | --- | --- |
| `var` | `undefined`로 채워 둔다 | `undefined` |
| `let` · `const` | 이름만 저장하고 값은 비워 둔다 | `ReferenceError` |
| 함수 선언문 | 함수 전체를 저장한다 | 호출 가능 |

```js
console.log(y); // ❌ ReferenceError: let은 이름만 저장하고 값은 비워 둠
let y = 2;

hello(); // '안녕': 함수 선언문은 통째로 저장되어 있음
function hello() { console.log('안녕'); }
```

#### ❓ `let`은 호이스팅이 안 되는 걸까?

아니다. `let`, `const`도 호이스팅은 된다.\
다만 값이 비어 있는 구간, **TDZ(Temporal Dead Zone)** 에 놓이기 때문에 선언 전에 접근하면 에러가 난다.

---

> **실습**

읽기만 하면 금방 잊어버리니, 코드를 직접 실행해서 확인해 보자.

#### 🛠️ 실행하기

1. `practice.js` 파일을 만든다.
2. 코드를 붙여 넣고 저장한 뒤, 터미널을 열어 `node practice.js`를 실행한다.

#### 1️⃣ 스코프 체인: 어떤 값이 찍힐까?

**① 실행하기 전에 각 줄에 무엇이 찍힐지 먼저 적어 본다**

```js
const name = '전역';

function outer() {
  const name = '함수';

  if (true) {
    const name = '블록';
    console.log(name); // ?
  }

  console.log(name); // ?
}

outer();
console.log(name); // ?
```

**② 실행해서 예상과 비교한다**

**③ `if` 블록 안의 `const name = '블록';` 줄을 지우고 다시 실행한다**

첫 번째 `console.log(name)`이 무엇으로 바뀌는지, 스코프 체인 순서로 설명해 본다.

<details>
<summary>정답 보기</summary>

- ② `블록` → `함수` → `전역`. 각 `console.log`는 가장 가까운 스코프의 `name`을 쓴다.
- ③ 첫 번째가 `함수`로 바뀐다. 블록에 `name`이 없으니 한 칸 바깥인 함수 스코프에서 찾는다.
</details>

#### 2️⃣ 호이스팅: 선언 전에 부르면 어떻게 될까?

**① 아래 코드를 실행한다**

```js
sayHello();

function sayHello() {
  console.log('안녕');
}
```

**② 함수 선언문을 화살표 함수로 바꿔서 다시 실행한다**

```js
sayHello();

const sayHello = () => {
  console.log('안녕');
};
```

**③ 두 결과가 왜 다른지 호이스팅 표를 보며 설명해 본다**

<details>
<summary>정답 보기</summary>

- ① `안녕`이 찍힌다. 함수 선언문은 1단계에서 함수 전체가 저장되어 있다.
- ② `ReferenceError`가 난다. `const`로 선언한 화살표 함수는 이름만 저장되고 값이 비어 있는 TDZ 상태라서, 선언 줄 전에 부를 수 없다.
</details>

#### 3️⃣ 클로저: 바깥에서 바꿀 수 없는 카운터 만들기

**① 아래 조건을 만족하는 `makeCounter`를 작성한다**

- `increase()`: `count`를 1 올리고 그 값을 반환
- `decrease()`: `count`를 1 내리고 그 값을 반환
- `reset()`: `count`를 0으로 되돌리고 그 값을 반환
- 바깥에서 `count`에 직접 접근할 수 없어야 한다

```js
function makeCounter() {
  let count = 0;

  return {
    // 여기에 increase, decrease, reset을 작성
  };
}
```

**② 아래 코드를 파일 맨 아래에 붙여 넣고 실행해서 확인한다**

```js
const counter = makeCounter();

console.log(counter.increase()); // 1
console.log(counter.increase()); // 2
console.log(counter.decrease()); // 1
console.log(counter.reset());    // 0
console.log(counter.count);      // undefined (바깥에서 접근 불가)
```

<details>
<summary>정답 보기</summary>

```js
function makeCounter() {
  let count = 0;

  return {
    increase: () => ++count,
    decrease: () => --count,
    reset: () => (count = 0),
  };
}
```

반환된 세 함수가 모두 같은 `count`를 기억하는 클로저다. `count`는 객체의 속성이 아니라 `makeCounter()` 안의 변수라서, `counter.count`로는 접근할 수 없다.
</details>

---

> **다음 글: 실행 컨텍스트**

호이스팅의 '1단계 준비', 스코프 체인의 '바깥쪽', 클로저의 '기억'은 모두 **실행 컨텍스트**라는 하나의 개념에서 나온다.\
다음 글에서는 이 셋이 왜 그렇게 동작하는지 실행 컨텍스트로 묶어서 정리해 보자.

공부하다 막힌 부분은 [아직 모르는 것](../BACKLOG.md)에 모아 두었다.

---

> **한 번 더 짚어 보기**

<details>
<summary>let도 호이스팅될까? 그런데 왜 선언 전에 쓰면 에러가 날까?</summary>

호이스팅은 된다. 1단계에서 저장되지만 값이 비어 있는 TDZ에 놓여서, 선언 줄에 도달하기 전에 접근하면 `ReferenceError`가 난다.
</details>

<details>
<summary>const로 선언한 배열에 push가 되는 이유는?</summary>

`const`가 막는 건 재할당이지, 가리키는 배열의 내부를 바꾸는 게 아니기 때문이다.
</details>

<details>
<summary>클로저란 무엇일까?</summary>

함수가 선언될 때 주변에 있던 변수를 기억해서, 바깥 함수가 끝난 뒤에도 그 변수를 계속 쓸 수 있는 것이다. 값을 바깥에서 직접 바꾸지 못하게 숨기거나 상태를 유지할 때 쓰고, React의 이벤트 핸들러도 클로저로 동작한다.
</details>
