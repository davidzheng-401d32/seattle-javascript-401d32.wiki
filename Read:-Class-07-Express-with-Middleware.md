# Using middleware
- Express is a routing and middleware web framework that has minimal functionality of its own; an Express application is essentially a series of middleware function calls.

- **Middleware** functions are functions that have access to the request object, the response object, and the next middleware function in the application's request-response cycle. The next middleware function is commonly denoted by a variable named `next`.

- Middleware functions can perform the following tasks:
  * Execute any code.
  * Make changes to the request and 
the response objects.
  * End the request-response cycle.
  * Call the next middleware function in the stack. 

- If the current middleware function does not end the request-response cycle, it must call `next` to pass control to the next middleware function. 

- An Express application can use the following types of middleware:
  * Application-level middleware
  * Router-level middleware
  * Error-handling middleware
  * Built-in middleware 
  * Third-party middleware

### Application-level middleware
Bind application-level middleware to an instance of the app object by using the `app.use()` and `app.METHOD()` functions, where `METHOD` is the HTTP method of the request that the middleware function handles (such as GET & PUT) in lowercase. 

-Example: 
```
var app = express();
app.use(function (req, res, next) {
  console.log('Time: ', Date.now())
  next()
});
```

### Router-level middleware
Router-level middleware works in the same way as application-level middleware, except it is bound to an instance of `express.Router()`.

-Example:
```
var app = express();
var router = express.Router();
router.use(function(req, res, next) {
  console.log('Time:', Date.now());
  next();
});
```
### Error-handling middleware
This is similar to other middleware functions, except with four arguments instead of three, specifically with the signature `(err, req, res, next)`.

-Example:
```
app.use(function (err, req, res, next) {
  console.error(err.stack);
  res.status(500).send('Something broke');
})
```