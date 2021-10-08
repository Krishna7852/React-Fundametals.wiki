In this guide, you will see exactly how to use **Axios** with **React**

### What is Axios?

Axios is an HTTP client library that allows you to make requests to a given endpoint.

By making a request, you expect your API to perform an operation according to the request you made.

For example, if you make a GET request, you expect to get back data to display in your application.

### Why Use Axios in React?

There are a number of different libraries you can use to make these requests, so why choose Axios?

Here are five reasons why you should use Axios as your client to make HTTP requests:

It has good defaults to work with JSON data. Unlike alternatives such as the Fetch API, you often don't need to set your headers. Or perform tedious tasks like converting your request body to a JSON string.
- Axios has function names that match any HTTP methods. To perform a GET request, you use the _**.get()**_ method.
- Axios does more with less code. Unlike the Fetch API, you only need one _**.then()**_ callback to access your requested JSON data.
- Axios has better error handling. Axios throws 400 and 500 range errors for you. Unlike the Fetch API, where you have to check the status code and throw the error yourself.
- Axios can be used on the server as well as the client. If you are writing a _**Node.js**_ application, be aware that Axios can also be used in an environment separate from the browser.

### How to Set Up Axios with React?

Using Axios with React is a very simple process. You need three things:

* An existing React project
* To install Axios with npm/yarn
* An API endpoint for making requests

If you have an existing React project, you just need to install Axios with npm (or any other package manager):

`npm install axios`

Lets create a common **api** service for the Api call,

i.e. create config file `services --> config.js`

```javascript
export default {
  api: {
    baseURL: null,
    timeout: 25000,
  },
};
```

i.e. `services --> api.js`

```javascript
import axios from 'axios';
import config from './config';

const client = axios.create(config.api);

// Request interceptor
client.interceptors.request.use(
  (request) => {
    return request;
  },
  (error) => {
    return Promise.reject(error);
  }
);

// Response interceptor
client.interceptors.response.use(
  (response) => {
    return response;
  },
  (error) => {
    return Promise.reject(error);
  }
);

// Handle all Common APIs
const commonService = {
  async getTodos() {
    return await client.request({
      method: 'get',
      url: 'https://jsonplaceholder.typicode.com/todos/1',
    });
  },
};

// Handle all Authentication APIs
const authService = {
  async getSignIn(params) {
    return await client.request({
      method: 'get',
      url: '/login',
    });
  },
};
export { authService, commonService };
```

Now, API service is ready to use, Let's see the usage of API service.

Create the **TodoApp** component,

```javascript
import React from 'react';
import './style.css';
import { commonService } from '../services/Api';

export default function TodoApp() {
  const loadTodoHandler = () => {
    commonService
      .getTodos()
      .then((res) => {
        console.log('SuccessFully completed activity::::---)', res);
      })
      .catch((error) => {
        console.log('Opps Got the error::::---(', error);
      });
  };
  return (
    <div>
      <button onClick={loadTodoHandler}>Load ToDo</button>
    </div>
  );
}
```

