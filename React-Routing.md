Routing is the ability to move between different parts of an application when a user enters a URL or clicks an element (link, button, icon, image etc) within the application.

In this section, you will get introduced to routing in a React application. To extend your applications by adding routing capabilities, you will use the popular[ React-Router](https://v5.reactrouter.com/web/guides/quick-start) library. 
 
React Router library contains three different npm packages for routing.

* **react-router** provides a core routing library that that is used as a peer dependency for the other two packages listed below.
* **react-router-native** is mainly used for React native applications.
* **react-router-dom** is used in React apps for routing.

## What is react-router-dom?

Routing is the key part of all the web-applications. It plays a central role in static HTML pages as well as in the most complex React web applications. React router is a standard library that enables you to navigate between the different pages without reloading your whole page. It keeps the browser URL in sync with UI(data that will be displayed on the web page). It is mainly used for building single-page web applications.

## Installation

* Install react-router-dom
* Note: Make sure that you're already working on a **create-react-app** before adding it to your project.

`npm install react-router-dom`

above command will give the routing support for your application, let see the usage of Routing components,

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

### Switch

The Switch component will only render the first route that matches/includes the path rather than rendering all matching routes. 

It doesn't take any props. Also, it allows for nested routes to work properly, which is something that Router will not be able to handle.

```javascript
import React from "react";
import ReactDOM from "react-dom";
import { BrowserRouter, Switch } from "react-router-dom";
import App from "./App";

const rootElement = document.getElementById("root");
ReactDOM.render(
 <BrowserRouter>
       <Switch>
         <Route path="/" component={Home} />
         <Route path="/signin" component={SignIn} />
         <Route path="/signup" component={SignUp} />
       </Switch>
  </BrowserRouter>,
         rootElement
   );
```

### Route

The route is used to render the component based on the specified path. 

It is generally defined with two props- path and component. Here, the path represents the URL route and the component represents the page or the component that we want to render on that path.

 If the path for a route is set to just "/", Switch would always render that route for all paths as it is a match. For example, if the path we’re on is /signin, this path does include a /. 

As long as it includes the character, it will be considered a match, which does include nested routes. To solve this problem, we include another prop for that route, exact. As the name implies, the path has to be the same.

```javascript
<Route path=”/items” component={Items} />
```

### Link

As the name indicates this component is used to create links that allow the application to navigate on different URLs and render its content without reloading the whole webpage.

It is defined with only one prop- to. The to represents where to redirect upon click.

```javascript
<Link to="/sample">Click to redirect</Link>
```

### useHistory hook

The useHistory hook gives you access to the **history** instance that you may use to navigate.

```javascript
 that you may use to navigate.import { useHistory } from "react-router-dom";

function HomeButton() {
  let history = useHistory();

  function handleClick() {
    history.push("/home");
  }

  return (
    <button type="button" onClick={handleClick}>
      Go home
    </button>
  );
}

```

### useParams hook

useParams returns an object of key/value pairs of URL parameters. Use it to access match.params of the current <Route>.

```javascript
import React from "react";
import ReactDOM from "react-dom";
import {
  BrowserRouter as Router,
  Switch,
  Route,
  useParams
} from "react-router-dom";

function BlogPost() {
  let { slug } = useParams();
  return <div>Now showing post {slug}</div>;
}

ReactDOM.render(
  <Router>
    <Switch>
      <Route exact path="/">
        <HomePage />
      </Route>
      <Route path="/blog/:slug">
        <BlogPost />
      </Route>
    </Switch>
  </Router>,
  node
);
```

