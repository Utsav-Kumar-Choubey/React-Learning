# React `useRef` Hook

## 1. What is useRef?

`useRef` is a React Hook that lets us **retain a mutable value between renders without triggering a re-render when that value changes.**

In simple words, React remembers the ref object, and we can change its `.current` value whenever needed without asking React to render again.

## 2. Why Do We Need useRef?

Consider this example:

```jsx
function App() {
  let count = 0;

  function increase() {
    count++;
    console.log(count);
  }

  return <button onClick={increase}>Increase</button>;
}
```

Here, `count` is an ordinary JavaScript variable.

There are two problems:

- Changing `count` doesn't trigger a re-render.
- If the component renders again, the variable is initialized again.

We already know `useState` solves this problem when the UI needs to update.

But what if we want to remember a value between renders without triggering another render?

That's where `useRef` comes in.

## 3. Syntax of useRef

```jsx
const myRef = useRef(initialValue);
```

Example:

```jsx
const countRef = useRef(0);
```

React returns an object that conceptually looks like this:

```js
{
  current: 0
}
```

The most important property is `.current`.

You can access and change it directly:

```js
console.log(countRef.current); // 0

countRef.current = 10;

console.log(countRef.current); // 10
```

**Remember:** The ref object remains the same between renders, but its `.current` value can change.

## 4. When Does useRef Execute?

This is important to understand.

**`useRef` is called whenever React executes your component function during rendering.**

However, React preserves the same ref object between renders.

Consider:

```jsx
function App() {
  const countRef = useRef(0);

  function increase() {
    countRef.current++;
    console.log(countRef.current);
  }

  return <button onClick={increase}>Increase</button>;
}
```

Execution:

1. First render → React calls `useRef(0)` and creates a ref object.
2. Button appears on the screen.
3. User clicks the button.
4. `increase()` executes.
5. `countRef.current` increases.
6. React does not re-render because `.current` changed.
7. If another update causes a render, React returns the same ref object with its updated value.

**Important difference:**

- `useRef()` is called during rendering.
- Changing `.current` does not trigger rendering.
- The event handler changes `.current` when the user clicks.

## 5. Difference Between useState and useRef

Both Hooks retain information between renders, but their purposes are different.

| useState | useRef |
|---|---|
| Stores state | Stores a mutable value |
| Uses a setter function | Changes `.current` directly |
| Updating state schedules a re-render | Changing `.current` doesn't trigger a re-render |
| Used when UI needs to update | Used when a value doesn't need to update the UI |

Example:

**Using useState:**

```jsx
const [count, setCount] = useState(0);

setCount(10);
```

React schedules a re-render.

**Using useRef:**

```jsx
const countRef = useRef(0);

countRef.current = 10;
```

The value changes, but React doesn't automatically re-render.

## 6. Another Important Use: Accessing DOM Elements

`useRef` is also used to access actual HTML elements in the browser.

For example, sometimes we want to:

- Focus an input field.
- Select text inside an input.
- Scroll to an element.
- Play or pause a video.

Let's understand how.

### Step 1: Create a ref

```jsx
const inputRef = useRef(null);
```

Initially:

```js
inputRef.current = null;
```

Why `null`?

Because React hasn't attached the ref to the actual input element yet.

### Step 2: Attach the ref to an input

```jsx
<input
  type="text"
  ref={inputRef}
/>
```

`ref={inputRef}` tells React to connect this ref to the input element.

After React commits the DOM, React assigns the actual input element to:

```js
inputRef.current
```

### Step 3: Access the DOM element

Now you can write:

```js
inputRef.current.focus();
```

This focuses the input field.

You can also write:

```js
inputRef.current.select();
```

This selects the text inside the input.

## 7. useRef in Our Password Generator Project

Your instructor wrote:

```jsx
const passwordRef = useRef(null);
```

Initially:

```js
passwordRef.current = null;
```

Then he attached it to the password input:

```jsx
<input
  type="text"
  value={password}
  readOnly
  ref={passwordRef}
/>
```

After React commits the DOM, `passwordRef.current` points to the actual input element.

Now look at the copy function:

```jsx
const copyPasswordToClipboard = useCallback(() => {
  passwordRef.current?.select();

  passwordRef.current?.setSelectionRange(0, 999);

  window.navigator.clipboard.writeText(password);
}, [password]);
```

Let's understand the important lines.

**A. `passwordRef.current?.select()`**

- `passwordRef.current` → Accesses the actual input element.
- `.select()` → Selects all the text inside the input.
- `?.` → Optional chaining; calls the method only if the ref isn't null or undefined.

**B. `passwordRef.current?.setSelectionRange(0, 999)`**

- `0` → Starting position of selection.
- `999` → Ending position of selection.

It selects the available password text.

**C. `navigator.clipboard.writeText(password)`**

Copies the password into the system clipboard. This is the actual clipboard-copy operation.

### Complete Copy Flow

```text
     Password displayed
             |
             v
      User clicks Copy
             |
             v
    Access input using ref
             |
             v
      Select password text
             |
             v
    Copy password to clipboard
             |
             v
        Password copied
```

## 8. Can We Use useRef Without DOM Elements?

Absolutely!

You can use it to remember other mutable values too.

Example:

```jsx
function App() {
  const renderCount = useRef(0);

  renderCount.current++;

  return <h1>Component rendered</h1>;
}
```

Here:

- `useRef(0)` creates a ref with an initial value of `0`.
- Whenever the component function executes, `renderCount.current` increases.
- Changing `.current` does not trigger another render.

Other examples:
- Storing timer IDs.
- Storing previous values.
- Retaining DOM references.
- Storing mutable values that don't need to appear directly in the UI.

**Important:** Don't use refs for values that directly determine what should appear on the screen. Use `useState` for those values.

## 9. Important Rules of useRef

1. Call `useRef` at the top level of a component or custom Hook.
2. React returns the same ref object between renders.
3. Every ref object has a `.current` property.
4. You can change `.current` directly.
5. Changing `.current` does not trigger a re-render.
6. When attached to a DOM element, React sets `.current` to that element after committing it.
7. When the element is removed, React resets the ref to `null`.

Avoid reading or writing refs during rendering, except for initialization.

## 10. Difference Between Important React Hooks

| Hook | Main purpose | Password Generator example |
|---|---|---|
| `useState` | Stores state and updates UI | Stores password and settings |
| `useEffect` | Synchronizes with external systems | Regenerates password when settings change |
| `useRef` | Retains values and references without triggering re-render | Accesses password input |
| `useCallback` | Remembers a function between renders | Remembers password generator function |

## Final Revision

**Definition:** `useRef` is a React Hook that lets you retain a mutable value between renders without triggering a re-render when that value changes.

Remember these three things:

1. `useRef()` is called during component rendering.
2. React preserves the same ref object between renders.
3. Changing `.current` does not trigger a re-render.

### The Simplest Way to Remember

- `useState` → Remember a value and update the UI.
- `useEffect` → Synchronize with external systems.
- `useRef` → Remember a value or access a DOM element without triggering a re-render.

**One important line to understand:**

```jsx
const passwordRef = useRef(null);
```

It creates a persistent ref object whose `.current` initially contains `null`. When attached to an input using `ref={passwordRef}`, React connects it to the actual DOM input element after committing the DOM.