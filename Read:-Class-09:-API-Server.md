# Mongoose Middlewares 
Mongoose has 4 types of middleware: document middleware, model middleware, aggregate middleware, and query middleware. 
  - Document middleware is supported for the following document functions. In document middleware functions, `this` refers to the document.
    * validate
    * save
    * remove
    * updateOne
    * deleteOne
    *init

  - Aggregate middleware is for `MyModel.aggregate()`. Aggregate middleware executes when you call `exec()` on an aggregate object. In aggregate middleware, `this` refers to the aggregation object. 

- Pre middleware functions are executed one after another, when each middleware calls `next`. 
- Example:
```
var schema = new Schema(..);
schema.pre('save', function(next) {
  // more code...
  next();
})
```
* If any pre hook errors out, mongoose will not execute subsequent middleware or the hooked functions. Mongoose will instead pass an error to the callback and/or reject the returned promise. 

### router.param(name, callback)
Adds callback triggers to route parameters, where `name` is the name of the parameter and `callback` is the callback function. 

- The parameters of the callback function are: 
  * `req`, the request object.
  * `res`, the response object.
  * `next`, indicating the next middleware function.
  * The value of the `name` parameter.
  * The name of the parameter. 

- Unlike `app.param()`,`router.param()` does not accept an array of route parameters. 

