`state` is a special object that holds data that can change over time and can trigger updates to the user interface.
* A component can define its own state object by defining a state property in its constructor in class components
* or by using the `useState` hook in functional components.
* The state object can contain any type of data, such as numbers, strings, arrays, objects, or booleans.
* When the state object changes
* Preact re-renders the component and updates the UI to reflect the new state. 

## Counter Component
```js
import { h, Component } from 'preact';

class Counter extends Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }

  incrementCount() {
    this.setState({ count: this.state.count + 1 });
  }

  render() {
    return (
      <div>
        <p>Count: {this.state.count}</p>
        <button onClick={() => this.incrementCount()}>Increment</button>
      </div>
    );
  }
}

export default Counter;
```

## Index.js
```js
import './style';
import Counter from './state/Counter';

export default Counter;

OR (Equivalent to)

import { h, render } from 'preact';
import Counter from './state/Counter';

render(<Counter />, document.body);
```