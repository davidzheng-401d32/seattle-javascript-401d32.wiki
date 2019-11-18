# Hello World
- An example of simple React code:
```
ReactDOM.render(
  <h1>Hello World</h1>,
  document.getElementById('root')
);
```
- React is a JavaScript library. 


# Introducing JSX
- JSX is a syntax extension to JavaScript. 
- JSX produces React "elements". 
- React embraces the fact that rendering logic inherently coupled with other UI logic: how events are handled, how the state changes over time, and how the data is prepared for display. 
- Instead of artificially separating technologies by putting markup and logic in separate files, React separates concerns with loosely coupled units called "components" that contain both. 
- React doesn't require using JSX, but most people find it helpful as a visual aid when working with UI inside the JS code. 
- You can put any valid JS expression inside the curly braces in JSX. 
```
const name = 'David Zheng';
const element = <h1>Hello, {name}</h1>;

ReactDOM.render(
  element,
  document.getElementById('root')
);
```
- React DOM uses `camelCase` property naming convention. Ex. `class` becomes `className` in JSX.

# Rendering Elements
- Elements are the smallest building blocks of React apps.
- React elements are plain objects; an element describes what you want to see on the screen. Elements are what components are "made of". 
## Rendering an Element into the DOM
```<div id='root'></div>```
- We call this a "root" DOM node because everything inside it will be managed by React DOM. 
- Applications built with just React usually have a single root DOM node. 
- To render a React element into a root DOM node, pass both to `ReactDOM.render()`:
```
const element = <h1>hello world</h1>;
ReactDOM.render(element, document.getElementById('root');
```
- React elements are immutable, meaning once you create an element, you can't change its children or attributes. 
- Picture an element is like a single frame in a movie: it represents the UI at a certain point in time. 