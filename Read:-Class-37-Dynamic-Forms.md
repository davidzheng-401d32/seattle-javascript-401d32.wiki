# Building forms using React 
## Creating a Form - Controlled vs. Uncontrolled Component 
React offers a stateful, reactive approach to building forms. Unlike other DOM elements, HTML form elements work differently in React. The form data, for instance, is usually handled by the component rather than the DOM, and is usually implemented using controlled components. 

The form's structure is similar to those of the usual HTML forms. However, each input element gets a component of its own, which we call dumb components. The container component is responsible for maintaining the state. The difference is, we're using a callback function to handle form events and then using the container's state to store the form data. 

Another technique known as uncontrolled components, this is more like traditional HTML forms because the input form data is stored inside the DOM and not within the component. 

## Structuring a Form
React's composition model lets you organize React components into smaller reusable code. Each component exists as an independent functional unit and a hierarchy of components can be used to represent a specific feature. 

```
import React, { Component } from 'react';
import './styles.css';
import `FormContainer` from './containers/FormContainer';

class App extends Component {
  render() {
    return (
      <div className="container"> 
        <h3>React Form</h3>
        <FormContainer />
      </div>
     );
    }
  }
export default App;
```
FormContainer is a container component that renders all of the form elements and handles all of the business logic. 