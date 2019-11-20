# setState 
- React components often have __state__. Think of state as things like whether a user is logged in or not and displaying the correct username based on which account is active. 
- React components with state, render UI based on that state. When the state of components changes, so does the component UI. 
- `setState()` is the only legitimate way to update state after the initial state setup. 
- __reconcilliation__: the way React updates the DOM, by making changes to the component based change in state. When the request to `setState()` is triggered, React creates a new tree containing the reactive elements in the component, along with the updated state.

# Functional vs Class - Components in React 
- An example to define a component in React:
```
class Welcome extends React.Component {
  render() {
    return <h1>Hello, David</h1>;
  }
}
```

## Difference between functional and class components
- A __functional__ component is just a plain JS function which accepts props as an argument and returns a React element.
- A __class__ component requires you to extend from React.Component and create a render function which returns a React element. 
- If you need a state in your component you will either need to create a class component or you lift the state up to the parent component and pass it down the functional component via props. 

# Handling Events 
- React events are named using camelCase, rather than lowercase.
- With JSX you pass a function as the event handler, rather than a string.
- You cannot return `false` to prevent default behavior in React. You must call `preventDefault` explicitly.

# Forms 
- In React, mutable state is typically kept in the state property of components, and only updated with `setState()`.
- The React component that renders a form also controls what happens in that form on subsequent user input. An input form element whose value is controlled by React in this way is called a "controlled component". 