# The Component Lifecycle 
A component can only be in one stage at a time. It starts with mounting and moves onto updating. It stays updating perpetually until it gets removed from the virtual DOM. Then it goes into the unmounting phase and gets removed from the DOM. 

**Mounting** - Since class-based components are classes, hence the name, the first method that runs is the `constructor` method. Typically, the `constructor` is where you would initialize component state. 

**Bold** - This phase is triggered every time state or props change. `getDerivedStateFromProps` is called.

**Unmounting** - The unmounting phase is that last stage of the component lifecycle. When you remove a component from the DOM, React runs `componentWillUnmount` right before it gets removed. 

# Props.children 
`this.props.children` is used to display whatever you include between the opening and closing tags when **invoking** a component. 
-Example:
```
const Picture = (props) => {
  return (
    <div>
      <img src={props.src}/>
      {props.children}
    </div>
  )
}
```
This component contains an `<img>` that is receiving some `props` and then it is displaying {props.children}.

Whenever this component is invoked `{props.children}` will also be displayed and this is just a reference to what is between the opening and closing tags of the component. 
