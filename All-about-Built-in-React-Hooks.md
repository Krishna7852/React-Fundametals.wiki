React hooks API provides functionality for flow control, state management, and component lifecycle when using functional components.

Few of the Rules we need to follow:
* **You cannot call hooks from a regular JavaScript function.**
* **You can call hooks only inside React function components or custom hooks**
[Know more Rules](https://reactjs.org/docs/hooks-rules.html)

**Hooks** are functions that always starts with **use** word followed by a **superpower**.

There are several built-in React hooks and you can compose them into custom hooks for a specific use case in your application. In this section we will focus on the React built-in hooks, there are **3** basic hooks that are frequently used in regular applications and the other few more additional hooks.

### **Basic hooks**
* useState
* useEffect
* useContext

### Additional Hooks
* useReducer
* useCallback
* useMemo
* useRef
* useImperativeHandle
* useLayoutEffect
* useDebugValue

Lets deep dive in details,

> # useState

This is the most important and most used hook in react. Its allows us to create state variables in a React function component.
We are using this hook in order to store the state and use it inside the component. We call **useState** with one argument that represents the default value. It will return a stateful value and a function to update this value. We can simply use destructuring syntax to retrieve and name the value and the **setter** function. In the next example **count** is the stateful value and **setCount** is the setter function.

```javascript
import React, { useState } from 'react';

function App() {
  const [count, setCount] = useState(0);
  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```






