In a _synchronous_ programming model, things happen one at a time. When you call a function that performs a long-running action, it returns only when the action has finished and it can return the result. This stops your program for the time the action takes.

An _asynchronous_ model allows multiple things to happen at the same time. When you start an action, your program continues to run. 

### Callbacks 
* One approach to asynchronous programming is to make functions that perform a slow action take an extra argument, a _callback_ function. The action is started, and when it finishes, the callback function is called with the result. 
* Performing multiple asynchronous actions in a row using callbacks means that you have to keep passing new functions to handle the continuation of the computation after the actions. 
* Calling a callback is somewhat more involved and error-prone than simply returning a value, so needing to structure large parts of your program that way is not very efficient. 
```
function callback(data) {
  console.log('callback!', data);
}

function doesABunch(cb) {
	const data = fetch('www.google.com')
	cb(data);
}

doesABunch(callback);
```

### Promises
* A _promise_ is an asynchronous action that may complete at some point and produce a value. It's able to notify anyone who is interested when its value is available. 
* The easiest way to create a promise is by calling `Promise.resolve`. To get the result of a promise, you can use its `then` method; this registers a callback function to be called when the promise resolves and produces a value. 

```
const longTask = (data) => new Promise((resolve, reject) => {
	// specify conditions that satisfy pass / fail
	if (!data) {
		reject(errorFirst('Uh ohh'));
	} else {
		resolve('everything passed', data);
	}
});
```

### Async functions 
* An `async` function is marked by the word `async` before the `function` keyword. When such a function or method is called, it returns a promise. 
* An `async` function can contain an `await` expression that pauses the execution of the async function and waits for the passed `Promise`'s resolution, and then resumes the `async` function's execution and evaluates as the resolved value. 
* The `await` keyword is only valid inside `async` functions. If you use it outside of an `async` function's body, you will get a SyntaxError. 

```
let request = (url) => {
  if (url) {
    return JSON.stringify({data: "Jacob"});
  }
  return {error: 'something went wrong'};
}
  

async function getData(url) {
  try {
    let result = await request(url);
    console.log(result);
  } catch(e) {
    console.warn('woops');
  }
}
```



