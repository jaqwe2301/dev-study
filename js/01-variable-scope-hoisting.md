# 변수 · 스코프 · 호이스팅

> 함수는 태어난 곳을 기억한다.

## 개념 지도

```mermaid
flowchart LR
  S[스코프] --> SC[스코프 체인]
  SC --> L[렉시컬 스코프]
  L --> C((클로저))
  SC -.갈림길.-> H[호이스팅]
  H -.-> EC[실행 컨텍스트]
  L -.-> EC
  C -.-> R[React useState]

  style C fill:#ffb400,stroke:#333
```

## 스코프: 변수가 보이는 범위

```mermaid
flowchart TB
  subgraph G[전역 스코프 = 거실]
    g1["const living"]
    subgraph F[함수 스코프 = 방]
      f1["const desk / var memo"]
      subgraph B["블록 스코프 { } = 서랍"]
        b1["const drawer"]
      end
    end
  end
  b1 -. 스코프 체인: 안에서 바깥으로 .-> f1 -.-> g1
```

- 안에서는 바깥이 보이고, 바깥에서는 안이 보이지 않는다.
- `var`는 블록을 무시하고 함수 전체에 놓인다.

## 호이스팅: 코드를 두 번 훑는다

```mermaid
flowchart LR
  A[1단계 준비<br/>선언만 목록에 등록] --> B[2단계 실행<br/>한 줄씩 값 넣기]
```

| 선언 | 1단계에서 | 선언 전에 쓰면 |
| --- | --- | --- |
| `var` | undefined로 채움 | undefined |
| `let` · `const` | 등록만 (TDZ) | ReferenceError |
| 함수 선언문 | 함수 전체 등록 | 호출 가능 |

## 클로저

```js
function makeCounter() {
  let count = 0;
  return () => ++count;
}
const a = makeCounter();
a(); // 1
a(); // 2  ← 끝난 함수의 count가 살아 있음
```

## 관련 개념

- 다음: 실행 컨텍스트
- 응용: React `useState`
