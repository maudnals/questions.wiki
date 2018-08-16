## Components 

### What's a react component?  
A function that returns some JSX.  

### Why is the `React` import needed in a React component?   
JSX (return value of render() method) compiles to `React.createElement(...)`.  

### What does `ReactDOM.render(JSX code, DOM element ref)` do? 
It renders a JS function as a component to the real DOM. 


## JSX

### What's JSX?  
JSX is JS that looks like HTML. Compiled onto JS via Babel.  
JSX is just syntactic sugar for JavaScript, allowing to write HTMLish code instead of nested `React.createElement(...)` calls.  
E.g.:   
`return React.createElement("div", { className: "App" }, // ... and other nested calls for nested elements` 
becomes  
    `return (
      <div className="App">
        // nest elements normally just like in HTML
      </div>
    );`.  
    Much nicer.

### JSX constraints? 
* Only one parent (buyt not anymore actually)  
* Some words forbidden because they're JS, e.g. `class` (--> `className`) 

### What's the convention for a JSX file xtension?  
`.js`


## Stateful vs stateless

### What are two ways of creating a react component?  
**Dumb component (= stateless = functional = presentational)**  
`Person.js`:   
```javascript
import React from 'react';   
const person = (props) => {  
  return <div>{props.name}</div>;  
}  
export default person;
```   
Very simple about what it does: only renders something to the DOM. Dynamic thanks to props. <= Use functional components as often as possible, since they are simpler and don't manipulate app state.

**Smart component (= stateful = class-based = container)**   
`Person.js`:   
```javascript
import React, { Component } from 'react';   
class Person extens Component {  
  render() {
    return (<div>{this.props.name}</div>);  
  }
}  
export default Person;
```    


. | **Stateful** | **Stateless**
--- | --- | ---   
*Creation syntax* | `class X extends Component` | `const X = (props) => ...` 
*Direct access to state* | yes (`this.state`) | no  
*Direct access to props* | yes (`this.props`) | yes (`props`)  
*Lifecycle hooks* | yes | no  


NB - Sometimes one needs to convert a component to class-based just on order to use proptypes. It can still remain in the `components` folder!
Tip - a stateful component should have a rather lean `render()` method.


### Props vs State?    
What they have in common:  
* Both props and state are JS objects.   
* Changes to props and state trigger an UI update (a targeted DOM updated after running diff algorithm against virtual DOM). More speciccally a change in the DOM happens only if one of these change.  

How they're different:  

Props = (JSX attributes) = passed from outside (i.e. from a parent=wrapping
component to a child=embedded component).   
Under the hood: props are custom JSX properties (HTML-attribute-like). 
E.g.: a card name should be a prop.   

State: managed inside. 
**Can be changed at runtime from within**. When the state changes, React checks whether to update the DOM.  
Under the hood: state is a class ppty of the `Component` class.
~~E.g.: a card state such as `active` or `inactive` should be a state.~~ // NO: in that case, `active` should be kept as **state** of the container component which anyhow already has a list of cards in its state. This way, we limit the number of states on the app.
NB:   
* The name `state` is mandatory.  
* State can only be manipulated by class-based components.  
* Functional components can read it but not manipulate it.


## Class and this 

### WWhat syntax to use for class methods in react? 
In `class X extends Component`, `this` refers to the class (that's just ES6).  
So for event handlers: use ES6 arrow functions to keep the reference `this`---this class, to be able to access state.  
In general, favor arrow functions since it never hurts and only does good.

### What to look for when using then() in a class method? 
Use arrow function to keep the this context: .then((response) => {
 console.log(response.data);
})





### What is `src/index.js` for?    
* imports React and ReactDOM
* mounts React root component (`<App/>`) onto the DOM: 
```javascript 
ReactDOM.render(<App />, document.getElementById('root')); 
```

### What is `public/index.html` for?  
* root element where the React root component (`<App/>`) will be mounted 
* manual other script inserts (note that the bundle will be injected by webpack automatically) 

It will be retaken by the dev server and for the build, beware!

### Where should the root HTML element where the React app is mounted be? 
In `public/index.html`.

### What's the `public` folder when using `create-react-app`?
It's the root folder that gets served by our **local dev server**.   
It looks like our bundle (!== index.js) is injected and updated at runtime into index.html via the build workflow (and then served onto our dev server). 
That's why `public/index.html` doesn't contain a script tag in VS code, but it does in the browser console.

### How to build for our prod server?
* `yarn build` ---> a `build` folder will be created. See how `build/index.html` contains a script tag pointing to the bundle. 
* upload the content of `public` onto our prod server.

### How to handle an HTTP request error locally in the UI?   
  

### How to pass down props from a container to an inner component?
`<Child {...this.props}></Child>`  

### Can HOC also be used to wrap a stateless component (functional)? 
Yes! That's the point.

### What's the correct notation when importing a component?  
`Person.js`: // capital P is a just convention  
`export default person; // here by convention: use uppercase P for smart components and lowercase p for dumb (functional) components.`  
`X.js`:   
`import Person from 'path/to/Person.js'; // !!! for JSX to understand Person as a react component the capital letter is a must (even if the export is default so in a non-react context it can be named whatever).` 

### How is a react app architectured?  
A react app is typically component tree:  
* one root component, the `App` component   
* a potentially infinite amount of nested child components.   

Tips:
* Stateful components, who manage state, should have a lean render method - they shouldn't be involved in UI manipulations too much.  
* Always favor stateless components over stateful    


Structure:  
`src`   
|-- `assets`  
|-- `containers`   
|-- `components` (inkl ui-utils)  
|-- `hoc`  
`App.js`  
`index.js`   
`index.css`   
`registerServiceWorkers.js`  







### How to mutate the state? 
Use `this.setState()`.  
NOT NEEDED: `this.setState(Object.assign(this.state,...)`  
React already does that under the hood within `setState()`: the argument of `setState` gets merged with the
original state.   

### How to keep a lower-level component stateless?  
* State remains in the container component  
* Keep the inner component functional  
* If an event from inside the functional component needs to change state, e.g. change its age:  
   * pass the handler (defined in the container component) to the inner component as a **prop**  
   * if need to pass arguments - for example if the state change relates to this inner component such as change own age - use **bind** :   
   `increaseAgeHandler={this.increaseAgeHandler.bind(this, this.state.persons[2])}`   
   Remember: bind creates a new function, it doesn't execute the function's inner code.  
   

### Conditional display?  
React only renders to the DOM when the condition is true. 
! No block statements like `if` - only ternary operators are allowed. 

### What's a must when rendering a list in react?  
NB a list in react = anything using array map.  
Using key ppty, to make virtual DOM diff possible and so that react can target re-rendering to only elements that changed. Important for performance on larger lists.  

### What's the good practice for conditional JSX?  
Don't do it in `return()`.  


### JS Core tips very useful in react:  
* object spread operator


### How to handle an HTTP request error locally in the UI?  
One way is to have a `error` ppty on the local state, to set it to `true` in the catch callback of a promise, and to use its value for conditional rendering in `render` method.

### GOTCHAS  
* when a prop is not passed, it fails silently. Just nothing displayed or called.  


  

