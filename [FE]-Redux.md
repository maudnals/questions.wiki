### What is state? 
* The data, than comes from / is sent to a server
* The UI state e.g. is a modal open

### Why use Redux?
Managing state can get difficult: passing down/up state can get hard, especially for components that are deep in the component tree.  
Redux makes it all easier: it stores the entire app state in one object, the store. 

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
