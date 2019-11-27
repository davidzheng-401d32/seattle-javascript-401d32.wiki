# Context 
Context provides a way to pass data through the component tree without having to pass props down manually at every level. 

In a typical React application, data is passed top-down via props; context provides a way to share values like these between components without having to explicitly pass a prop through every level of the tree. 

## When to use context
Context is designed to share data that can be considered "global" for a tree of React components, such as the current authenticated user, theme, or preferred language. 

## Before you use context
Context is primarily used when some data needs to be accessible by many components at different nesting levels. Apply it sparing because it makes component reuse more difficult. 

* Keep in mind that if you only want to avoid passing some props through many levels, component composition is often a simpler solution than context. 

## API
### React.createContext
```
const MyContext = React.createContext(defaultValue);
```
This creates a Context object. When React renders a component that subscribes to this Context object it will read the current context value from the closest matching `Provider` above it in the tree.

The `defaultValue` argument is only used when a component does not have a matching Provider above it in the tree. 