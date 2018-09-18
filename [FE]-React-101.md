## Components 🔄1 

### What's a react component?  
A function that returns some JSX.  

### Why is the `React` import needed in a React component?   
JSX (return value of render() method) compiles to `React.createElement(...)`.  

### What does `ReactDOM.render(JSX code, DOM element ref)` do? 
It renders a JS function as a component to the real DOM.  

### `{this.props.children}` vs `React.cloneElement`?
First of all, the `React.cloneElement` example only work if your child is a single React element.
For almost everything `{this.props.children}` is the one you want.  
Cloning is useful in more advanced scenarios, where a parent send in an element and the child component needs to change some props on that element or add things like ref for accessing the actual DOM element.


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
* Only one parent (but not anymore actually)  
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

### What happens when the state change?     
State is a special ppty ; whenever it changes, `render()` will be called.


### How to keep a lower-level component stateless?  
* State remains in the container component  
* Keep the inner component functional  
* If an event from inside the functional component needs to change state, e.g. change its age:  
   * pass the handler (defined in the container component) to the inner component as a **prop**  
   * if need to pass arguments - for example if the state change relates to this inner component such as change own age - use **bind** :   
   `increaseAgeHandler={this.increaseAgeHandler.bind(this, this.state.persons[2])}`   
   Remember: bind creates a new function, it doesn't execute the function's inner code.  


## Class, this and misc

### What syntax to use for class methods in react? 
In `class X extends Component`, `this` refers to the class (that's just ES6).  
So for event handlers: use ES6 arrow functions to keep the reference `this`---this class, to be able to access state.  
In general, favor arrow functions since it never hurts and only does good.

### What to look for when using then() in a class method? 
Use arrow function to keep the this context:  
```javascript
.then((response) => {
 console.log(response.data);
})  
```

### Where to declare a const in a component?

Outside the component, at the beginning of the file. Because we might want to share this variable to other (`export const HEIGHT_DRAGGING_PX = 200`), which is "impossible" if you declare it into your component.


## State and props 

### How to pass down props from a container to an inner component?
`<Child {...this.props}></Child>`  

### How to mutate the state? 
Use `this.setState()`.  
NOT NEEDED: `this.setState(Object.assign(this.state,...)`  
React already does that under the hood within `setState()`: the argument of `setState` gets merged with the
original state.   

### What's a must when rendering a list in react?  
NB a list in react = anything using array map.   
Using key ppty, to make virtual DOM diff possible and so that react can target re-rendering to only elements that changed. Important for performance especially larger lists.   
As a key, DON't use index since it changes together with the list i.e. ID would change at runtime! Use x.name or x.id instead.

### What's the good practice for conditional JSX?  
Don't do it in the JSX `return()`, but before, e.g. in `render()`'s body.  

### How to handle an HTTP request error locally in the UI?  
One way is to have a `error` ppty on the local state, to set it to `true` in the catch callback of a promise, and to use its value for conditional rendering in `render` method.

### What happens when a prop is not passed?  
It fails silently. Just nothing displayed or called.  


### 🚩 How to pass additional arguments to a handler?   

**Option 1: Bind**:
```javascript 
{changeColor.bind(this, "yellow")}
```  
The argument given in bind will become **FIRST**, all other args will come next:
```javascript 
  changeColor = (color, e) => {
    this.setState({
      color: color
    });
// e is event
  } 
```    
**Option 2: anonymous arrow function**:  
```javascript 
{() => changeColor("yellow")}
```   
Note how changeColor is not executed immediately: it will be on click, and then will return the result of the changeColor call.  
NB: beware, options 2 might be inefficient. 

### 🚩From a child, how to pass up HTML element ppties such as input value?  
Use `event.target`. Can be done all in the **parent** since the event is passed up!   

### 🚩How to access indexes on an iterated list, for example to delete an element?  
This is accessible from the parent container in map.  Because in `map()`, index is accessible, so it can be `bind()` already at the list level:  
```javascript 
  deletePersonHandler = (index) => {
    this.setState((state, props) => ({
      persons: state.persons.splice(index-1, 1)
    }))
  }  
// ... 
render() { 
    const persons = 
      this.state.persons.map((person, index) => {
        return (
          <Person
            key={person.name}
            delete={this.deletePersonHandler.bind(this, index)}
          >{index}
          </Person>
        )
      })
// return...
}
}
```

### What's an alternative to `{condition? null : <Component/>}` in JSX? 
```javascript 
{condition && <Component/>}
``` 
`true && expression` always evaluates to expression, and `false && expression` always evaluates to false.
So:  
If the condition is true, the element right after && will appear in the output.  
If it is false, React will ignore and skip it.

### How does an input with two-way binding look like?  
`<input type="text" onChange={props.change} value={props.name}/>`  
in `props.change`: `setState`

### What should a class method look like by default? 
  ```javascript 
togglePersonsHandler = () => {
    this.setState((state, props) => ({
      showPersons: !state.showPersons
    }));
  } 
``` 

### What should `setState()` look like when based on previous state? 
  ```javascript 
    this.setState((state, props) => ({
      showPersons: !state.showPersons
    }));
  } 
```

## Errors


### How to deal with errors in React?
Use error boundaries.  
Error boundaries are React components that catch JavaScript errors anywhere in their child component tree, log those errors, and display a fallback UI instead of the component tree that crashed. Error boundaries catch errors during rendering, in lifecycle methods, and in constructors of the whole tree below them.
Note: Error boundaries do not catch errors for: Event handlers, asynchronous code (e.g. setTimeout or requestAnimationFrame callbacks), server side rendering.