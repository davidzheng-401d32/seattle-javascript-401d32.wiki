# Building Your Own Hooks 
- Custom Hooks are JavaScript functions whose names are prefixed with the word `use`. A custom Hook is a normal function but we hold them to a different standard. By adding the word `use` to the beginning, it lets us know that this function follows the rules of Hooks. 
- Building your own Hooks lets you extract component logic into reusable functions.
- A custom Hook is a JavaScript function whose name starts with "use" and that may call other Hooks. 
- Example below, `useFriendStatus` is a custom Hook:
```
function useFriendStatus(friendID) {
  const [isOnline, setIsOnline] = useState(null);
  
  useEffect(() => {
    function handleStatusChange(status) {
      setIsOnline(status.isOnline);
    }
  return isOnline;
}
```
- Unlike a React component, a custom Hook doesn't need to have a specific signature. We can decide what it takes as arguments, and what should return. 
- The purpose of the `useFriendStatus` Hook is to subscribe us to a friend's status. This is why it takes `friendID` as an argument, and returns whether this friend is online. 

# Revisiting the Effect Hook
- `useEffect` tells React that our component needs to do something after the component renders. It runs after the first render and after every update.
- With classes and before Hooks were available, side effects were placed in one of many lifecycle methods like: componentDidMount or componentDidUpdate. 

**Effects Without Cleanup**

Sometimes, we want to run some additional code after React has updated the DOM. Network requests, manual DOM mutations, and logging are common examples of effects that don't require a cleanup.  
- This is an example of how `useEffect` can run with no cleanup:
```
useEffect(() => {
  document.title = `you clicked ${count} times`;
});

 
