## Parent to Child
We can pass props from a parent to a child component by passing them as attributes when rendering the child component.

```js
//Child.js
import { h, Component } from "preact";

class Child extends Component {
  render() {
    return <div>My name is {this.props.name}</div>;
  }
}
export default Child;
```
```js
//Parent.js
import { h, Component } from 'preact';
import Child from './Child';

class Parent extends Component {
  render() {
    return <Child name="Biswajit" />;
  }
}

export default Parent;
```

## Child to Parent
```js
//Child.js
import { h, Component } from 'preact';

class Child extends Component {
  handleClick = () => {
    this.props.onButtonClick('Button clicked!');
  }

  render() {
    return <button onClick={this.handleClick}>Click me</button>;
  }
}

export default Child;
```
```js
import { h, Component } from 'preact';
import Child from './Child';

class Parent extends Component {
  handleChildClick = (data) => {
    console.log(data);
  }

  render() {
    return <Child onButtonClick={this.handleChildClick} />;
  }
}

export default Parent;
```