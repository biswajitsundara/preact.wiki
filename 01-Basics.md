## 1. Setup Project
* Create a project `npx preact-cli create default my-project`
* Go to generated project `cd my-project`
* Start the development server `npm run dev`


## 2. Hello World Script
```js
const App = () => {
  return (
    <div>
      <h1>Hello, World!</h1>
      <p>This is a basic Preact app.</p>
    </div>
  );
}

export default App;
```

## 3. How does it work
* This is equivalent to `render(<App />, document.body);`
* h and render are from preact `import { h, render } from 'preact';`
* The h function is used to create virtual DOM nodes, 
* and the render function is used to render those virtual nodes to the real DOM.
* This returns a virtual DOM tree with a heading and a paragraph. 
* Then the render function to render the App component to the document body.

