# React `useEffect` Hook

## 1. What is useEffect?

`useEffect` is a React Hook that lets us **synchronize a component with external systems**.

In simple words, it allows us to perform operations outside the normal rendering process of a component.

Examples:
- Fetching data from an API.
- Starting or stopping a timer.
- Adding browser event listeners.
- Updating the browser tab title.
- Connecting to an external service.

**Remember:** Rendering calculates and returns the UI. Effects synchronize with external systems.

## 2. Why do we need useEffect?

Consider that you want to update the browser tab title whenever the counter changes.

```jsx
useEffect(() => {
  document.title = `Count: ${count}`;
}, [count]);
```

Here, React runs the effect after committing the UI. Whenever `count` changes, the effect runs again and updates the browser title.

## 3. Syntax of useEffect

```jsx
useEffect(() => {
  // Effect (setup) code

  return () => {
    // Cleanup code (optional)
  };
}, [dependencies]);
```

There are three important parts:

1. **Setup function:** Contains the effect logic.
2. **Cleanup function:** Cleans up what the effect previously set up.
3. **Dependency array:** Contains the reactive values used by the effect.

## 4. Three Ways to Use useEffect

### A. Without a dependency array

```jsx
useEffect(() => {
  console.log("Effect executed");
});
```

- Runs after every committed render.
- Runs after the initial render and subsequent renders.

### B. With an empty dependency array `[]`

```jsx
useEffect(() => {
  console.log("Effect executed");
}, []);
```

- Runs after the initial commit.
- Does not run again just because the component re-renders.
- In development, React Strict Mode performs an extra setup-and-cleanup cycle.

### C. With dependencies `[count]`

```jsx
useEffect(() => {
  console.log("Count changed");
}, [count]);
```

- Runs after the initial commit.
- Runs again whenever `count` changes.
- Does not run again if an unrelated state changes and `count` remains the same.

**Quick comparison:**

| Dependency array | When does the effect run? |
|---|---|
| Not provided | After every committed render |
| `[]` | After initial commit |
| `[count]` | After initial commit and when count changes |

## 5. What is a Dependency Array?

A dependency array tells React which reactive values an effect uses.

Reactive values include:
- State variables.
- Props.
- Variables and functions declared inside the component.

Example:

```jsx
useEffect(() => {
  console.log(count);
}, [count]);
```

Here, the effect uses `count`, so it is included in the dependency array.

React compares previous and current dependencies using `Object.is`.

- If dependencies remain the same, React skips the effect.
- If a dependency changes, React runs the effect again.

**Important:** Include the reactive values used inside the effect. Don't remove dependencies just to control when the effect runs.

## 6. What is a Cleanup Function?

A cleanup function stops or removes something that the effect previously started.

For example:

```jsx
useEffect(() => {
  const timer = setInterval(() => {
    console.log("Hello");
  }, 1000);

  return () => {
    clearInterval(timer);
  };
}, []);
```

Here:
- `setInterval()` starts a timer that executes every second.
- `clearInterval()` stops that timer.

**When does cleanup execute?**

1. Before the effect runs again when its dependencies change.
2. When the component is removed from the screen (unmounted).

Cleanup prevents unwanted timers, event listeners, and connections from continuing to run.

## 7. When Does useEffect Execute?

Understand this important React execution flow:

```text
React calls component function
             |
             v
      Component returns JSX
             |
             v
      React commits DOM changes
             |
             v
       useEffect executes
             |
             v
    Synchronizes external system
```

**Remember:**
- Render phase → Calculates the UI.
- Commit phase → Applies necessary changes to the DOM.
- Effect phase → Runs the effect setup function.

`useEffect` generally runs after the browser has had an opportunity to paint, although timing can vary in some situations.

## 8. Can useEffect Cause an Infinite Loop?

Yes!

Consider:

```jsx
const [count, setCount] = useState(0);

useEffect(() => {
  setCount(count + 1);
}, [count]);
```

What happens?

1. Initial count is `0`.
2. Effect runs and changes count to `1`.
3. React renders again.
4. Count changes, so the effect runs again.
5. Count becomes `2`.
6. This process continues indefinitely.

**Why?** The effect changes the same state that it depends on, causing another render and another effect execution.

## 9. When Should You Use useEffect?

| Situation | useEffect? |
|---|---|
| Fetching data from an API | Yes, commonly |
| Starting a timer | Yes |
| Adding browser event listeners | Yes |
| Connecting to an external service | Yes |
| Updating an external system | Yes |
| Calculating `total = price * quantity` | Usually no |
| Handling a button click | No, use an event handler |

**Important:** Don't use `useEffect` for every operation. If you can calculate something directly during rendering, you usually don't need an effect.

## 10. useEffect in Our Password Generator Project

Your instructor wrote:

```jsx
useEffect(() => {
  passwordGenerator();
}, [length, numberAllowed, charAllowed, passwordGenerator]);
```

The purpose is to generate a new password automatically whenever the settings change.

The generator depends on three settings:

- `length` → Password length.
- `numberAllowed` → Whether numbers should be included.
- `charAllowed` → Whether special characters should be included.

**Execution flow:**

```text
Initial component render
          |
          v
     useEffect runs
          |
          v
 passwordGenerator() called
          |
          v
    Password generated
          |
          v
   setPassword(pass)
          |
          v
    Password displayed
```

Now suppose the user changes the length from 8 to 12:

```text
length changes: 8 → 12
          |
          v
    React re-renders
          |
          v
 passwordGenerator changes
          |
          v
     useEffect runs
          |
          v
  New password generated
          |
          v
    New password displayed
```

**Why is `passwordGenerator` also a dependency?**

Because the effect calls this function. It is created using `useCallback`, and its function reference changes when its dependencies change.

For this particular code, `[passwordGenerator]` alone is sufficient because the callback changes whenever its own dependencies change. The other three entries are redundant but harmless.

## 11. Final Revision

| Concept | Meaning |
|---|---|
| `useEffect` | Synchronizes a component with external systems |
| Setup function | Contains effect logic |
| No dependency array | Runs after every committed render |
| `[]` | Runs after initial commit |
| `[count]` | Runs initially and when count changes |
| Cleanup function | Cleans up before re-running and on unmount |
| Dependencies | Reactive values used by the effect |
| Infinite loop | Can happen when an effect repeatedly changes its own dependencies |

### One Definition to Remember

**`useEffect` is a React Hook that lets you synchronize your component with external systems after React commits a render. Its dependency array determines when the effect needs to run again, and its optional cleanup function handles removing or stopping what the effect set up.**