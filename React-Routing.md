Routing is the ability to move between different parts of an application when a user enters a URL or clicks an element (link, button, icon, image etc) within the application.

In this section, you will get introduced to routing in a React application. To extend your applications by adding routing capabilities, you will use the popular[ React-Router](https://v5.reactrouter.com/web/guides/quick-start) library. 
 
React Router library contains three different npm packages for routing.

* **react-router** provides a core routing library that that is used as a peer dependency for the other two packages listed below.
* **react-router-native** is mainly used for React native applications.
* **react-router-dom** is used in React apps for routing.

## What is react-router-dom?

Routing is the key part of all the web-applications. It plays a central role in static HTML pages as well as in the most complex React web applications. React router is a standard library that enables you to navigate between the different pages without reloading your whole page. It keeps the browser URL in sync with UI(data that will be displayed on the web page). It is mainly used for building single-page web applications.

## React Router Components

The basic React Router components commonly used in minimal navigation are BrowserRouter, Route, Switch, and Link.

### BrowserRouter

A BrowserRouter uses the HTML5 history API (pushState, replaceState, and the popstate event) to keep your UI in sync with the URL. To enable the client-side routing we need to import BrowserRouter from **react-router-dom** package and also wrap our entire application inside **BrowserRouter**. If you aren’t familiar with client-side routing, you can learn it from [here](https://medium.com/@wilbo/server-side-vs-client-side-routing-71d710e9227f).

```javascript
import React from "react";
import ReactDOM from "react-dom";
import { BrowserRouter } from "react-router-dom";
import App from "./App";

const rootElement = document.getElementById("root");
ReactDOM.render(
    <BrowserRouter>
      <App />
    </BrowserRouter>,
  rootElement
);
```