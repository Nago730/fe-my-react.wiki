함수형 컴포넌트에서 `children` 으로 함수(즉, Function-as-Child)를 넘겼을 때, 그 함수가 **언제** 호출되어 실제 버튼 VNode가 만들어지고 최종적으로 DOM 으로 렌더링되는지, 순서를 단계별로 정리해 보겠습니다.

---

## 1. JSX → VNode 생성 단계 (`createElement` 혹은 `jsx` 헬퍼)

예를 들어 이 JSX가 있다고 할 때:

```tsx
<Toggle>
  {({ on, toggle }) => (
    <button onClick={toggle}>
      {on ? '켜짐' : '꺼짐'}
    </button>
  )}
</Toggle>
```

트랜스파일러(Automatic Runtime 기준)는 내부적으로 이렇게 바꿉니다:

```js
jsx(
  Toggle,
  {
    children: ({
      on,
      toggle
    }) => jsx(
      "button",
      { onClick: toggle },
      on ? '켜짐' : '꺼짐'
    )
  }
)
```

* **무슨 일이 일어나나?**

  * `jsx`(혹은 `createElement`) 호출 시점:

    * `type: Toggle`
    * `props.children` 에 **함수 레퍼런스**가 그대로 담깁니다.
  * 이때는 **아직 함수가 실행되지 않습니다**. 단지 VNode 트리에 함수 참조가 들어가 있을 뿐이죠.

---

## 2. `render()` 시작: 최상위 VNode 처리

```ts
render(rootVNode, container)
```

* `rootVNode.type === Toggle` 이니까, 렌더러가 컴포넌트 호출 단계로 들어갑니다.
* 예시 render 함수 (단순화):

  ```ts
  function render(vNode, container) {
    if (typeof vNode.type === 'function') {
      // Function component 호출
      const nextVNode = vNode.type(vNode.props);
      return render(nextVNode, container);
    }
    // ... DOM 엘리먼트 생성 로직 ...
  }
  ```

---

## 3. `Toggle` 컴포넌트 내부에서 `children` 호출

`Toggle` 함수가 실행되는 순간:

```ts
function Toggle({ children }) {
  const [on, setOn] = useState(false);
  const toggle = () => setOn(o => !o);

  // ▶ 여기서 children 함수가 호출됩니다!
  //    이 호출이 바로 jsx 헬퍼를 다시 실행시켜
  //    `<button>` VNode를 생성하죠.
  return <>{children({ on, toggle })}</>;
}
```

* **언제 호출되나?**

  * **render가 `Toggle` 컴포넌트를 실행(return)하는 시점**
  * 컴포넌트 바디가 평가(evaluation)되는 중에, `children({ on, toggle })` 이 실행됩니다.

---

## 4. 반환된 버튼 VNode로 재귀 렌더링

`children` 함수가 돌려준 것은

```js
jsx(
  "button",
  { onClick: toggle },
  on ? '켜짐' : '꺼짐'
)
```

* 이 VNode를 Fragment 안에 감싸서 반환하죠.
* 렌더러는 이 Fragment → button VNode를 다시 보고,

  1. Fragment는 무시하고(실제 DOM 생성 없이 children만 재귀)
  2. `type === "button"` 이므로, 실제 DOM 노드를 만들어 속성(`onClick`)과 텍스트 노드(`'켜짐'` 또는 `'꺼짐'`)를 붙입니다.

---

## 요약: 실행 순서

1. **트랜스파일 단계**

   * JSX → `jsx(Toggle, { children: ƒ })` 형태의 VNode 생성 (아직 함수 미실행)

2. **최상위 render 호출**

   * VNode.type이 함수인 경우 → 그 컴포넌트 함수 호출

3. **컴포넌트 내부에서 `children(...)` 실행**

   * **이 순간** `children` 함수가 호출되어, 내부 JSX(`<button>…</button>`)가 또다시 VNode로 만들어짐

4. **새로 생성된 버튼 VNode 재귀 렌더**

   * 최종적으로 실제 DOM 노드(`<button>`)를 생성해 붙임

> 따라서 “함수형 컴포넌트 안의 `children` 함수”는 **render가 해당 컴포넌트를 호출하여 평가하는 런타임 시점**에 실행**되고,** 그 결과 만들어진 VNode가 바로 다음 단계의 렌더 재귀에서 실제 DOM으로 바뀝니다.
