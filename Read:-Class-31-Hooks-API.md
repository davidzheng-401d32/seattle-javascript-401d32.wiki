# Hooks at a Glance 
- Hooks area new addition in React 16.8. They let the developers use state and other React without writing a class. 
- With Hooks, you can extract stateful logic from a component so it can be tested independently and reused. Hooks allow you to reuse stateful logic without changing your component hierarchy. 
- An example of hook:
```
const [count, setCount] = useState(0);
```
- In the example above, `useState` is a Hook. The only argument to `useState` is the initial state. In this case, it's `0` because our counter starts from zero. 

## What is a Hook?
- Hooks are functions that let you "hook into" React state and lifecycle features from function components. Hooks don't work inside classes --- they let you use React without classes. 

## Rules of Hooks
- Hooks are Javascript functions, but they impose two additional rules:
* Only call Hooks at the top level. Don't call Hooks inside loops, conditions, or nested functions.
* Only call Hooks from React function components. Don't call Hooks from regular JavaScript functions. 

# Using the Effect Hook 
- The __Effect Hook__ lets you perform side effects in function components. 
- Data fetching, setting up a subscription, and manually changing the DOM in React components are all examples of side effects. 
- There are two common kinds of side effects in React components: those that don't require cleanup, and those that do. 


