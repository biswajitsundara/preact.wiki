Each component in Preact has a lifecycle that we can monitor and manipulate during its three main phases. 
* The three phases are: `Mounting`, `Updating`, and `Unmounting`.

## Constructor
* `constructor(props)` is a special function that will be called when a new component is created.
* Constructor is used to `initialize state` and `binding event handlers`
* We can't do side effects in constructor like HTTP requests. 
* We need to use `super(props)` so this will call the base class constructor
* This is the place where we can directly overwrite the state using `this.state`


## getDerivedStateFromProps()
* The purpose of getDerivedStateFromProps() is to update the component's state based on changes in its props. 
* It takes two parameters: props and state
* It should return an object that represents the updated state, or null if no state update is necessary.
* Since it's a static method, it doesn't have access to `this` keyword.
* Do not cause side effects like HTTP requests. 
* This is optional and rarely used.


## Render
* The only required method in class component
* Read props and state and returns JSX
* Do not change state or interact with DOM or make AJAX call.
* After render method children component's life cycle methods are also executed.

```js
//MyComponent.js
import { h, Component } from "preact";

class MyComponent extends Component {
  render() {
    return (
      <div>
        <h1>Hello, {this.props.name}!</h1>
        <p>{this.props.description}</p>
      </div>
    );
  }
}

export default MyComponent;
```

```js
//Parent.js
import { h, Component } from "preact";
import MyComponent from "./MyComponent";

class Parent extends Component {
  name = "Alice";
  description = "This is a Preact component example.";

  render() {
    return <MyComponent name={this.name} description={this.description} />;
  }
}

export default Parent;
```




