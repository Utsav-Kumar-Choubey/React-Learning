# React `useCallback` Hook

## 1. What is useCallback?

`useCallback` is a React Hook that **remembers a function between renders and returns the same function again if its dependencies haven't changed.**

In simple words, it helps React reuse a function instead of receiving a different function reference on every render.

## 2. First, Understand the Problem

Consider this example:

```jsx
function App() {
  function greet() {
    console.log("Hello");
  }

  return <button onClick={greet}>Click</button>;
}
```

Whenever React renders `App`, it executes the `App()` function again.

Therefore, a new `greet` function is created on every render.

This is normally fine, but sometimes we want to preserve the same function reference between renders.

That's where `useCallback` helps.

## 3. Syntax of useCallback

```jsx
const savedFunction = useCallback(() => {
  // Function code
}, [dependencies]);
```

There are two important arguments:

1. **First argument:** The function you want React to remember.
2. **Second argument:** Dependency array containing the reactive values used inside the function.

## 4. How Does useCallback Work?

### Case 1: Empty dependency array `[]`

```jsx
const greet = useCallback(() => {
  console.log("Hello");
}, []);
```

What happens?

- First render → React stores the function.
- Second render → React returns the same function.
- Third render → React returns the same function again.

The function reference remains the same because there are no dependencies that can change.

### Case 2: With dependencies `[name]`

```jsx
const greet = useCallback(() => {
  console.log(name);
}, [name]);
```

What happens?

- First render → React stores the function.
- Next render, if `name` is unchanged → React returns the previous function.
- If `name` changes → React returns a new function that uses the updated `name`.

React compares dependencies using `Object.is`.

## 5. When Does useCallback Execute?

This is very important to understand.

**`useCallback` is called whenever React executes your component function during rendering.**

However, the function passed to `useCallback` is not executed just because the component renders.

Consider:

```jsx
const greet = useCallback(() => {
  console.log("Hello");
}, []);

return <button onClick={greet}>Click</button>;
```

Execution:

1. React renders the component.
2. `useCallback` is called.
3. React returns the remembered function (or stores it on the first render).
4. The function is assigned to `greet`.
5. React displays the button.
6. The user clicks the button.
7. Now `greet` executes and prints `"Hello"`.

**Remember the difference:**

- `useCallback` is called during rendering.
- The callback function executes only when something calls it, such as a button click or another function.

## 6. When Does useCallback Return a New Function?

| Situation | What happens? |
|---|---|
| First render | React stores the function |
| Component re-renders, dependencies unchanged | Returns the same function |
| A dependency changes | Returns a new function |
| Function is called | Executes its code |

Note: React normally preserves the cached function, but it may discard the cache in certain special situations.

## 7. Why Do We Need useCallback?

It is mainly useful in these situations:

1. **Preserving function identity:** Useful when passing functions to child components optimized with `React.memo`.
2. **Stable Hook dependencies:** Useful when a function is used as a dependency of `useEffect` or another Hook.

Important:
- `useCallback` does not prevent component rendering.
- It does not execute the callback automatically.
- You don't need to use it for every function.

## 8. useCallback in Our Password Generator Project

Your instructor wrote:

```jsx
const passwordGenerator = useCallback(() => {
  let pass = "";
  let str = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz";

  if (numberAllowed) str += "0123456789";
  if (charAllowed) str += "!@#$%^&*-_+=[]{}~`";

  for (let i = 1; i <= length; i++) {
    let char = Math.floor(Math.random() * str.length);
    pass += str.charAt(char);
  }

  setPassword(pass);
}, [length, numberAllowed, charAllowed, setPassword]);
```

### Why are these dependencies included?

| Dependency | Why included? |
|---|---|
| `length` | Determines password length |
| `numberAllowed` | Determines whether numbers are included |
| `charAllowed` | Determines whether special characters are included |
| `setPassword` | Used inside the function; React guarantees this setter has a stable identity |

### How does it work in this project?

Suppose the initial settings are:

```js
length = 8;
numberAllowed = false;
charAllowed = false;
```

**Initial render:**

1. React renders the component.
2. `useCallback` stores the `passwordGenerator` function.
3. The function itself does not execute yet.

Your `useEffect` subsequently calls `passwordGenerator()`.

**Now suppose the user changes the length from 8 to 12:**

1. `setLength(12)` schedules a state update.
2. React renders the component again.
3. `useCallback` detects that `length` has changed.
4. React returns an updated `passwordGenerator` function.
5. After the DOM commit, `useEffect` runs because its `passwordGenerator` dependency changed.
6. The effect calls `passwordGenerator()`.
7. A new 12-character password is generated.

### Relationship between useCallback and useEffect

```jsx
useEffect(() => {
  passwordGenerator();
}, [length, numberAllowed, charAllowed, passwordGenerator]);
```

Here:

- `useCallback` remembers the password generator function.
- `useEffect` calls that function after the initial commit and when its dependencies change.

For this particular code, `[passwordGenerator]` alone is sufficient because its identity changes when its own dependencies change.

## 9. Simple Execution Flow

```text
       React renders component
                |
                v
        useCallback is called
                |
                v
       Are dependencies changed?
             /       \
           No         Yes
           |           |
           v           v
     Return same   Return updated
       function      function
           \           /
            \         /
             v       v
         Function is available
                |
                v
       Something calls function
                |
                v
        Function code executes
```

## 10. Difference Between React Hooks

| Hook | Main purpose |
|---|---|
| `useState` | Stores state and schedules re-render when updated |
| `useRef` | Stores a mutable value without triggering re-render |
| `useEffect` | Synchronizes with external systems |
| `useCallback` | Remembers a function between renders |

## Final Revision

**Definition:** `useCallback` is a React Hook that caches a function between renders and returns the same function while its dependencies remain unchanged.

**Remember these three things:**

1. `useCallback` is called during component rendering.
2. The callback function does not execute automatically.
3. The callback executes when it is actually called, and React returns an updated function when its dependencies change.

**The simplest way to remember:**

`useCallback = Remember a function until its dependencies change.`