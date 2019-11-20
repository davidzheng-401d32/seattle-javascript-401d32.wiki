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
## Difference between functional and class components