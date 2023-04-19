Each component in Preact has a lifecycle that we can monitor and manipulate during its three main phases. 
* The three phases are: `Mounting`, `Updating`, and `Unmounting`.

## Constructor
* `constructor(props)` is a special function that will be called when a new component is created.
* Constructor is used to `initialize state` and `binding event handlers`
* We can't do side effects in constructor like HTTP requests. 
* We need to use `super(props)` so this will call the base class constructor
* This is the place where we can directly overwrite the state using `this.state`


## getDerivedStateFromProps()
