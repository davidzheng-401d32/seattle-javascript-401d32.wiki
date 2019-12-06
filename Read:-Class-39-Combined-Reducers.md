As the app becomes more complex, you'll want to split your reducing function into separate functions, each managing independent parts of the state. 

The `combineReducers` helper function turns an object whose values are different reducing functions into a single reducing function you can pass to `createStore`.

The resulting reducer calls every child reducer, and gathers their results into a single state object. The state produced by `combineReducers()` namespaces the states of each reducer under their key as passed to `combineReducers()`. 

You can control state key names by using different keys for the reducers in the passed object. For example, you may call `combineReducers({ todos: myTodosReducer, counter: myCounterReducer }) for the state shape to be { todos, counter }. 

**Rules**

Any reducer passed to `combineReducers` must satisfy these rules:
- For any action that is not recognized, it must return the `state` given to it as the first argument.
- It must never return `undefined`. It is too easy to do this by mistake via an early `return` statement, so `combineReducers` throws if you do that instead of letting the error manifest itself somewhere else. 
- If the `state` given to it is `undefined`, it must return the initial state for this specific reducer. According to the previous rule, the initial state must not be `undefined` either. 