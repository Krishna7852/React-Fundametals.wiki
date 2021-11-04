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

This is the most important and most used hook in react, Its allows us to create state variables in a React function component.

We are using this hook in order to store the state and use it inside the component.

We call **useState** with one argument that represents the default value, It will return a stateful value and a function to update this value. 

We can simply use destructuring syntax to retrieve and name the value and the **setter** function. 

In the bellow example **count** is the stateful value and **setCount** is the setter function.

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

> # useEffect

**useEffect allow us perform side effects in function components.**

Side effects are actions that can change our component state in an unpredictable fashion (that have cause 'side effects').

useEffect accepts a callback function (called the 'effect' function), which will by default run every time the component re-renders.

The bellow example contains similar behavior with **componentDidUpdate**

```javascript
useEffect(() => {
  console.log(`componentDidUpdate`);
})
```
**Run Again when a Value Changes**

useEffect lets us conditionally perform effects with the dependencies array.

The dependencies array is the second argument passed to **useEffect**.

If any one of the values in the array changes, the effect function runs again.

```javascript
  useEffect(() => {
     console.log(`count was changed to ${count}`);
  }, [count]) // dependencies
```

If no values are included in the dependencies array, **useEffect** will only run on component **mount** and **unmount**.

The bellow example contains similar behavior with **componentDidMount** and **componentWillUnmount**

```javascript
useEffect(() => {
   console.log("componentDidMount");
   const cleanup = () => {
     console.log("componentWillUnmount");
   }
   return cleanup;
}, []) // dependencies
```
**Fetch Data from an API**: useEffect is the hook to use when you want to make an HTTP request (namely, a GET request when the component mounts)

Note that handling promises with the more concise async/await syntax requires creating a separate function.

This is because the effect callback function cannot be **async**.

In the example below, we resolve our promise (returned from axios) with a series of .then() callbacks to get our data.

```javascript
import React, { useState, useEffect } from "react";
import { commonService } from '../services/Api';
function App() {
  const [data, setData] = useState({ hits: [] });

  useEffect(() => {
   commonService
      .getHits()
      .then((res) => {
        setData(result.data);
      })
      .catch((error) => {
        console.log('Opps Got the error::::---(', error);
      });
  }, []);

  return (
    <ul>
      {data.hits.map(item => (
        <li key={item.objectID}>
          <a href={item.url}>{item.title}</a>
        </li>
      ))}
    </ul>
  );
}

export default App;
```
> # useContext
In simple word, **useContext** Helps Us Avoid Prop Drilling.

_In some cases, it is fine to pass props through multiple components, but it is redundant to pass props through components which do not need it._

Context is helpful for passing props down multiple levels of child components from a parent component and sharing state across our app component tree.

The **useContext** hook removes the unusual-looking render props pattern that was required in consuming React Context before.

Instead, useContext gives us a simple function to access the data we provided on the **value** prop of the Context Provider in any child component.

**lets Create a Context Provider**,

```javascript
import React, { createContext } from "react";

const defaultState = {username: 'loading...'};

export const UserContext = createContext(defaultState);

export const UserProvider = (props) => {
  const [state, setState] = useState(defaultState);
  
  useEffect(() => {
    fetchUser()
     .then((user) => setState({ username: user.username });
  }, []);
    
  return <UserContext.Provider value={state}>
          {props.children}
        </UserContext.Provider>
};

```

* **UserContext** — The context object
* **UserProvider** — A function component that renders its children inside the context provider provider.

**Lets use the Context Provider,**

```javascript
import React, { useState } from 'react';
import { UserProvider } from '../context/user';
function App() {
  return (
    <div>
      <UserProvider>
         <Router>
           {/* other components */}
         </Router>  
      </UserProvider>
    </div>
  );
}
```

At this point every child of **UserProvider** can use **useContext** hook with UserContext as a parameter.

```javascript
import React, { useContext } from 'react';
function Landing() {
  const { username } = useContext(UserContext);
  return <p>Hello {username} </p>
}
```

You can use context value inside disconnected components, the important thing is to have the provider above in components hierarchy. 

You can have nested providers in the same component tree, each context consumer will retrieve the value from the nearest provider.

If you use Context Consumer in the past you’ve likely used the consumer component.

```javascript
<MyContext.Consumer>
    {(state) => <p>{state.username}</p>}
</MyContext.Consumer>
```
The **useContext** hook is basically a cleaner replacement for **Consumer** component.

> # useReducer

**useReducer is (Another) Powerful State Management Tool**

**useReducer** is a hook for state management, much like useState and relies upon a kind of function called a reducer.

It is an alternative to **useState**, and you can follow the Redux pattern with this special hook.

![reducer-flow](https://miro.medium.com/max/4800/1*EdiFUfbTNmk_IxFDNqokqg.png)

Instead of updating the state directly, you dispatch an action, that action will trigger a reducer function, and that reducer function computes and determine the next state. And finally, the state is passed down to UI components.

```javascript
import React, { useReducer } from 'react';

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return state + 1;
    case 'decrement':
      return state - 1;
    default:
      return state
  }
}

function App() {
  const [count, dispatch] = useReducer(reducer, 0);
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => dispatch({type: 'increment'})}>
        Increment
      </button> 
      <button onClick={() => dispatch({type: 'decrement'})}>
        Decrement
      </button>    
    </div>
  );
}
```

> # useCallback
**useCallback Prevents Callbacks from Being Recreated**.

useCallback is a hook that is used for improving our component performance.

When you define a function inside a react component, a new function object is created for every render of that component. In some cases, you want to memoize this function to prevent this behavior.

```javascript
const alertCounter = useCallBack(() => {
   alert(`Counter is set to: ${count}`);
}, [count]);
```

> # useMemo
**useMemo Can Improve Expensive Operations**

**useMemo** is very similar to **useCallback** and is for improving performance, but instead of being for callbacks, it is for storing the results of **expensive operations**.

Memoization means that if a calculation has been done before with a given input, there's no need to do it again, because we already have the stored result of that operation.

useMemo returns a value from the computation, which is then stored in a variable.


```javascript
import React, { useMemo } from 'react';

function App() {
  const [count, setCount] = useState(0);
  const computation = useMemo(
    () => expensiveComputation(count),
    [count] // dependency array
  );
  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
      <p>Computation: {computation}</p>
    </div>
  );
}
```

> # useRef
**useRef to Reference React Elements**

Refs are a special attribute that are available on all React components. They allow us to create a reference to a given element / component when the component mounts.

useRef allows us to easily use React refs. They are helpful (as in the example below) when we want to directly interact with an element, such as to focus it with an input.

```javascript
function TextInputWithFocusButton() {
  const inputEl = useRef(null);
  const onButtonClick = () => {
    // `current` points to the mounted text input element
    inputEl.current.focus();
  };
  return (
    <>
      <input ref={inputEl} type="text" />
      <button onClick={onButtonClick}>Focus the input</button>
    </>
  );
}
```

common use case for **useRef** is to access a **DOM** element imperatively.


> # useImperativeHandle

**useImperativeHandle customizes the instance value that is exposed to parent components when using ref**

 However, useImperativeHandle is rarely used.

```javascript
import React, { useState, forwardRef, useImperativeHandle, useRef } from 'react';

const Child = forwardRef((props: any, ref: any) => {
  const [count, setCount] = useState(10);
  useImperativeHandle(ref, () => ({
    setState: setCount, 
  }));
  return <p>{`Count: ${count}`}</p>
});

function App() {
  const ref = useRef(null);
  return (
    <div>
      <button onClick={() => ref?.current?.setState(0)}>
        Clear
      </button>
      <Child ref={ref} />
    </div>
  );
}
```

> # useLayoutEffect

Another uncommon hook is **useLayoutEffect** which is similar to **useEffect** hook, the only difference is that it will run after rendering the component but before painting on the screen. 

That means react will wait for the function to finish before updating the screen to the client.

This runs synchronously immediately after React has performed all DOM mutations. This can be useful if you need to make DOM measurements (like getting the scroll position or other styles for an element) and then make DOM mutations or trigger a synchronous re-render by updating state.

Basically, you will need to use this hook if you want to do something before the DOM is visually updated.

```javascript
// sample example
useLayoutEffect(() => {
    outerListRef.current &&
     outerListRef.current.scrollTo({
       left: 0,
       top: scrollOffset,
       behavior: 'auto',
     })
 })
```

> # useDebugValue

**This hook is used to debug custom hooks using react developer tools.**

```javascript
import React, { useDebugValue, useEffect, useState } from 'react';

const fetchData = () => new Promise((res) => res('data'))

function useData() {
  const [value, setValue] = useState()
  const [error, setError] = useState(false)
  useEffect(() => {
    fetchData()
      .then(setValue)
      .catch((err) => setError(err.message))
  }, []);

  useDebugValue({ value: value ?? 'loading...', error })

  return value;
}

function App() {
  const data = useData();
  return (
    <div className="App">
      {data}
    </div>
  );
}

export default App;
```
