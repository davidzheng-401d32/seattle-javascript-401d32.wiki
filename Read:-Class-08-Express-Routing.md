# Routing
**Routing** refers to how an application's endpoints(URIs) respond to client requests. You define routing using methods of the Express `app` object that correspond to HTTP methods; for example, `app.get()` handles `GET` requests and `app.post()` handles `POST` requests. 

These routing methods specify a callback function, sometimes called "handler functions", to use when the application receives a request to the specified route (endpoint) and HTTP method. 

This is an example of a basic route:
```
const express = require('express');
const app = express()

//this will respond with "hi david" when a GET request is made to the homepage
app.get('/', function (request, response) {
  response.send('hi david')
});
```
## Route paths
Route paths, in combination with a request method, define the endpoints at which requests can be made. Route can be strings, string patterns or regular expressions. 
- Example of route path based on strings: this route path will match requests to `/about`
```
app.get('/about', function (request, response) {
  response.send('about')
});
```
## Route Parameters
Route parameters are named URL segments that are used to capture the values specified at their position in the URL. The captured values are populated in the `req.params` object, with the name of the route parameter specified in the path as their respective keys. 
- Example:
```
Route path: /users/:userId/books/:bookId
Request URL: http://localhost:3000/users/34/books/8989
req.params: {"userId": "34", "bookId": "8989"}
```
## Route handlers
You can provide multiple callback functions that behave like middleware to handle a request. 

## express.Router
Use the `express.Router` class to create modular, mountable route handlers. A `Router` instance is a complete middleware and routing system. 
- Example:
``` 
const express = require('express');
const router = express.Router();

router.use(function timeLog (request, response, next) {
  console.log('Time: ', Date.now())
  next()
});

router.get('/', function (request, response) {
  response.send('Welcome to my Homepage');
});

module.exports = router;
```
