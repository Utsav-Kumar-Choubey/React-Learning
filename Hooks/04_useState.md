# React `useState` Hook

## 1. What is useState?

`useState` is a React Hook that allows a function component to **store information (state) between renders and update the UI when that information changes.**

In simple words, it helps React remember a value and display its updated value on the screen.

## 2. Syntax of useState

```jsx
const [state, setState] = useState(initialValue);
```

There are three important parts:

| Part | Meaning |
|---|---|
| `useState()` | React Hook |
| `state` | Holds the current state value |
| `setState` | Function used to request a state update |
| `initialValue` | Starting value of the state |

Example:

```jsx
const [count, setCount] = useState(0);
```

Here:
- `count` stores the current value.
- `setCount` updates the state.
- `0` is the initial value.

## 3. How to Use useState?

Let's understand with a counter example.

```jsx
import { useState } from 'react';

function App() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <h1>{count}</h1>

      <button onClick={() => setCount(count + 1)}>
        Increase
      </button>
    </div>
  );
}

export default App;
```

What happens?

1. `useState(0)` initializes the state with `0`.
2. `count` holds the current state value.
3. The UI displays the value using `{count}`.
4. When the user clicks the button, `setCount(count + 1)` is called.
5. React schedules a state update.
6. React renders the component again with the updated value.
7. The updated count appears on the screen.

## 4. When Does useState Execute?

This is important to understand.

**`useState` is called whenever React executes your component function during rendering.**

However, React preserves the state value between renders.

Consider:

```jsx
const [count, setCount] = useState(0);
```

### Initial render

1. React calls the component function.
2. `useState(0)` initializes the state with `0`.
3. `count` receives `0`.
4. React renders the UI displaying `0`.

### When the user clicks the button

```jsx
setCount(count + 1);
```

1. The click event handler executes.
2. `setCount(1)` requests a state update.
3. React schedules another render.
4. React calls the component function again.
5. `useState(0)` is called again, but React preserves the updated state rather than resetting it to `0`.
6. `count` now receives `1`.
7. React updates the UI to display `1`.

**Important:** The initial value passed to `useState` is used only when that component instance initializes its state, not on every render.

## 5. Simple useState Execution Flow

```text
       Initial component render
                 |
                 v
          useState(0)
                 |
                 v
          count = 0
                 |
                 v
          UI displays 0
                 |
                 v
       User clicks Increase
                 |
                 v
       setCount(count + 1)
                 |
                 v
       React schedules update
                 |
                 v
        Component re-renders
                 |
                 v
          count = 1
                 |
                 v
          UI displays 1
```

## 6. Why Not Use a Normal JavaScript Variable?

Consider:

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

A normal variable has two problems:

- Changing it does not automatically trigger a React re-render.
- Its value is recreated when the component function executes again.

But `useState` allows React to preserve the value between renders and schedule an update when the setter is called.

## 7. Important Things to Remember

### A. Never Update State Directly

Incorrect:

```jsx
count = count + 1;
```

Correct:

```jsx
setCount(count + 1);
```

Always use the setter function to request a state update.

### B. State Can Store Different Data Types

```jsx
const [name, setName] = useState("Utsav");

const [age, setAge] = useState(21);

const [isLoggedIn, setIsLoggedIn] = useState(false);

const [numbers, setNumbers] = useState([1, 2, 3]);

const [user, setUser] = useState({ name: "Utsav" });
```

State can store strings, numbers, booleans, arrays, objects, and more.

### C. State Is a Snapshot

This is a very important concept.

```jsx
function increase() {
  setCount(count + 1);
  console.log(count);
}
```

The `console.log(count)` still reads the value from the current render.

Why?

Because calling `setCount()` requests an update. It does not immediately change the `count` variable in the currently executing function.

The updated value will be available in the next render.

### D. Functional Updater

You can also update state like this:

```jsx
setCount(prev => prev + 1);
```

Here:
- `prev` represents the previous state value.
- `prev + 1` calculates the next state value.

Use this when the next state depends on the previous state.

## 8. useState in Our Password Generator Project

Your instructor used four different state variables:

```jsx
const [length, setLength] = useState(8);

const [numberAllowed, setNumberAllowed] = useState(false);

const [charAllowed, setCharAllowed] = useState(false);

const [password, setPassword] = useState("");
```

Let's understand their purpose:

| State | Initial value | Purpose |
|---|---|---|
| `length` | `8` | Password length |
| `numberAllowed` | `false` | Whether numbers are included |
| `charAllowed` | `false` | Whether special characters are included |
| `password` | `""` | Stores the generated password |

For example:

```jsx
setPassword(pass);
```

Here:
- `pass` is the local variable containing the generated password.
- `setPassword(pass)` requests an update to the password state.
- React renders the component again.
- The updated password appears in the input because it uses `value={password}`.

Each state variable remembers a separate piece of information.

## 9. Difference Between Important React Hooks

| Hook | Main purpose |
|---|---|
| `useState` | Stores state and schedules re-render when updated |
| `useEffect` | Synchronizes with external systems |
| `useRef` | Retains values and DOM references without triggering re-render |
| `useCallback` | Remembers a function between renders |

## Final Revision

**Definition:** `useState` is a React Hook that allows function components to retain information between renders and update the UI when that information changes.

Remember these three things:

1. `useState` is called during component rendering.
2. Its setter function requests a state update.
3. React schedules another render, and the component receives the updated state value.

### The Simplest Way to Remember

`useState = Remember a value + Update the UI when that value changes.`

**My advice:** Make sure you understand these three concepts before moving ahead:

- State and initial values.
- State setter functions.
- Re-rendering after state updates.