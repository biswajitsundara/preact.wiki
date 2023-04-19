Each component in Preact has a lifecycle that we can monitor and manipulate during its three main phases. 
* The three phases are: `Mounting`, `Updating`, and `Unmounting`.

## Mounting Life Cycles
* When an instance of component is being created and inserted into the DOM.
* `constructor(props)` is a special function that will be called when a new component is created.
* Constructor is used to `initialize state` and `binding event handlers`
* We can't do side effects in constructor like HTTP requests. 
* We need to use `super(props)` so this will call the base class constructor
* This is the place where we can directly overwrite the state using `this.state`


## 1. ComponentWillMount
* This method is called before the component is mounted. (in the DOM)
* It is only called once during the lifetime of the component. (before the render method is called)
* The main purpose of `componentWillMount` is to set up the initial state 
* and perform any necessary preparations before the component is rendered. 

### Use Cases
* Initializing state variables: You can use componentWillMount to set the initial state of a component before it is rendered.
* Fetching data: You can use componentWillMount to fetch data from an API or server before the component is rendered.
* Setting up event listeners: You can use componentWillMount to set up event listeners for the component.

### Notes
It is important to note that componentWillMount is not called during server-side rendering. 
* In addition, Preact recommends using the constructor method instead of componentWillMount for setting up the initial state, 
* as it is more efficient and works with server-side rendering.

```js
import { h, Component } from 'preact';

class WillMount extends Component {
  constructor(props) {
    super(props);
    this.state = {
      data: null
    };
  }

  componentWillMount() {
    fetch('https://jsonplaceholder.typicode.com/posts/1')
      .then(response => response.json())
      .then(data => {
        this.setState({ data });
      });
  }

  render() {
    const { data } = this.state;
    return (
      <div>
        <h1>Example Component</h1>
        {data ? (
          <div>
            <h2>{data.title}</h2>
            <p>{data.body}</p>
          </div>
        ) : (
          <p>Loading...</p>
        )}
      </div>
    );
  }
}

export default WillMount;
```
### Explanation
* Here componentWillMount method is used to fetch data from an API before the component is rendered. 
* Once the data is fetched, it is stored in the component's state using the setState method. 
* The component's render method uses the state to conditionally render either the fetched data or a "Loading..." message.


## 2. ComponentDidMount
* componentDidMount is a lifecycle method in Preact that is called after a component is mounted in the DOM.
* This method is called only once during the lifetime of the component, after the render method is called.
* The main purpose of componentDidMount is to perform any necessary setup that requires access to the DOM or external data sources.

### Use Cases
* Fetching data: You can use componentDidMount to fetch data from an API or server after the component is mounted in the DOM.
* Setting up event listeners: You can use componentDidMount to set up event listeners for the component after it is mounted in the DOM.
* Animations: You can use componentDidMount to start animations or other visual effects after the component is mounted in the DOM.

```js
import { h, Component } from 'preact';

class DidMount extends Component {
  constructor(props) {
    super(props);
    this.state = {
      data: null
    };
  }

  componentDidMount() {
    fetch('https://jsonplaceholder.typicode.com/posts/1')
      .then(response => response.json())
      .then(data => {
        this.setState({ data });
      });
      console.log('did mount')
  }

  render() {
    const { data } = this.state;
    return (
      <div>
        <h1>Example Component</h1>
        {data ? (
          <div>
            <h2>{data.title}</h2>
            <p>{data.body}</p>
          </div>
        ) : (
          <p>Loading...</p>
        )}
      </div>
    );
  }
}

export default DidMount;
```

### Explanation
* Here componentDidMount method is used to fetch data from an API after the component is mounted in the DOM. 
* Once the data is fetched, it is stored in the component's state using the setState method. 
* The component's render method uses the state to conditionally render either the fetched data or a "Loading..." message.