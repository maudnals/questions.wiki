### What is state? 
* The data, than comes from / is sent to a server
* The UI state e.g. is a modal open

### When to use redux? 
* Local UI state: no, can be managed within components
* Persistent state (= also stored server-side): yes, some slices 
* Client state (e.g. filters set by user, is user authenticated): yes, that's where redux shines as central storage 
In a given component, it's totally possible to combine both local UI state (e.g. an input's value) and redux state (e.g. to save that input value to the store).

### Why use Redux?
Managing state can get difficult: passing down/up state can get hard, especially for components that are deep in the component tree.  
Redux makes it all easier: it stores the entire app state in one object, the store. 
 
### What is redux? 
Redux is a predictable state container for JavaScript apps. It's an application data-flow architecture.
Redux is used mostly for application state management. Redux **maintains the state of an entire application in a single immutable state tree (object)**, which can’t be changed directly. When something changes, a new object is created (using actions and reducers).  The redux data flow is **unidirectional**.


### How does it work? 
* It all starts with the **store** = central store that stores the entire application state (like a big JS object)
* Components want to update the state. But they don't do that directly on the store ;  it would make it unpredictable. And we need a clearly, unique, defined process for how the state changes (that's what redux is all about). So, instead: **actions** are dispatched from the components; an action is just an information package, with a type and optionally a payload associated to the action. That action doesn't directly touch the store, nor updates the store.
* The one changing the state and holding the logic for it is the **reducer** (the root reducer, since we might have several then combined into one) It's directly connected to the store. An action reaches the reducer, and the reducer defines how the state should be updated depending on the action and payload. The reducer receives the action and the old state as input, and returns **immutably** a new state object that replaces the old state in the store. A reducer must be a **pure function** ; it must execute synchronous code only (no HTPP requests, no side effects).
* Our components also need to get the updated state without manual calls to `store.getState()`. Our components simply need to **subscribe** to state updates ; the store triggers all subscriptions whenever the state updates.   

NB: State vs store? The store (`createStore()`) is where the state is. The state is the JS object.

![](https://user-images.githubusercontent.com/9762897/45276654-d16cf000-b4c3-11e8-9741-d8e4f6c29cc3.png)

Most basic implementation of redux:
```javascript
const redux = require('redux');

const initialState = {
  counter: 0
};

// Reducer
const rootReducer = (state = initialState, action) => {
  switch (action.type) {
    case "UPDATE_COUNTER":
      counter = action.payload.counter;
      break;
    case "INC_COUNTER":
      counter = state.counter + 1;
      break;
    default: 
      counter = state.counter;
  }
  return {
    ...state,
    counter: counter
  };
}

// Store
const store = redux.createStore(rootReducer);

// Subscription
store.subscribe(() => {
  console.log("store updated: ", store.getState());
})

// Dispatching an action
store.dispatch({ type: "UPDATE_COUNTER", payload: { counter: 3 } });
store.dispatch({ type: "INC_COUNTER" });
```

### How to update the state immutably?  
```javascript
  return Object.assign(
    state, {
    counter: counter
  });
```
or
```javascript
  return {
  ...state,
  counter
  } 
``` 

### What's a good place to create the store in a React app? 
`index.js` because we need to create the store at app start time.  `index.js` is also where we mount our app to the DOM.


### What package is needed to connect redux to react? 
`react-redux` 

### How to react state and redux state work together?
Components don't manage their state on their own anymore: they receive it from redux. Core pattern doesn't change: have just a few containers getting the state, and passing it on.  
The state is managed by redux: no component should manage internally anymore, it's managed from the outside so it becomes **props**.

### What is needed to hook up a redux store to a react app? 

* Wrap our App component in a Provider, so that react can access the store.   
How: in `index.js`:
```javascript
import reducer from './store/reducer';
import { Provider } from 'react-redux';
const store = createStore(reducer);
ReactDOM.render(
  <Provider store={store}><App /></Provider>,
  document.getElementById('root'));
``` 
* Set up a subscription, so that react components can get notified about state updates.  
How: in components: use the `connect` function that returns a HOC. Pass it a `mapStateToProps` and a `mapDispatchToProps`.
 
```javascript 
// mapStateToProps defines (which slices of) the redux state should be made accessible here within this component, as props 
const mapStateToProps = (state) => (
    {
        ctr: state.counter
    }
)

// mapDispatchToProps defines which kinds of actions do I want to dispatch in this container
const mapDispatchToProps = (dispatch) => {
    return {
        onIncrementCounter: () => dispatch({type: 'INCREMENT'})
    }
}

export default connect(mapStateToProps, mapDispatchToProps)(Counter); 
```

### How to pass additional data?  
Use payload.
`{type: XXX_XXX, payload: {...}`


### Why should state stay flattened? 
Because the process of correctly applying immutable updates to deeply nested state can easily become verbose and hard to read. Each layer of nesting makes this harder to read, and gives more chances to make mistakes. This is one of several reasons why you are encouraged to keep your state flattened, and compose reducers as much as possible. 

### What are two common practices when using redux?  
* Centralize actions   
`actions.js`
```javascript
export default {
  INCREMENT: 'INCREMENT',
// ...
}
```  
* Split reducers to combine them  
`index.js`
```javascript  
const rootReducer = combineReducers({
    ctr: counterReducer,
    rs: resultsReducer,
  }
)
``` 


`store`  
|- `actions.js`   
|- `reducers`    
--- `counter.js`   
--- `results.js`      



### What is @? 

The @ symbol is in fact a JavaScript expression currently proposed to signify decorators:
Decorators make it possible to annotate and modify classes and properties at design time.
Here's an example of setting up Redux without and with a decorator:

Without a decorator:  
```javascript
import React from 'react';
import * as actionCreators from './actionCreators';
import { bindActionCreators } from 'redux';
import { connect } from 'react-redux';

function mapStateToProps(state) {
  return { todos: state.todos };
}

function mapDispatchToProps(dispatch) {
  return { actions: bindActionCreators(actionCreators, dispatch) };
}

class MyApp extends React.Component {
  // ...define your main app here
}

export default connect(mapStateToProps, mapDispatchToProps)(MyApp); 
```
Using a decorator:  

```javascript
import React from 'react';
import * as actionCreators from './actionCreators';
import { bindActionCreators } from 'redux';
import { connect } from 'react-redux';

function mapStateToProps(state) {
  return { todos: state.todos };
}

function mapDispatchToProps(dispatch) {
  return { actions: bindActionCreators(actionCreators, dispatch) };
}

@connect(mapStateToProps, mapDispatchToProps)
export default class MyApp extends React.Component {
  // ...define your main app here
}
```

