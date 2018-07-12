### Can lifecycle hooks be used everywhere?
No, only on class-created components (containers).

### What are all lifecycle hooks?
componentDidMount
componentWillMount
componentWillReceiveProps
shouldComponentUpdate
componentDidUpdate
componentWillUnmount 
...

### What's a good place to define axios interceptors behaviour?
~~componentDidMount~~  
`componentWillMount`  
Because in child's didMount() we'll probably make API calls already. And by the time we do that, our interceptors should already have been set up. 

### Where to make AJAX/REST API HTTP requests?  
In the lifecycle hook `componentDidMount`.  
Because an HTTP request is a side effect, so it should be made in `componentDidMount`. 
  
### Where to update/initialize the state in response to receiving an HTTP response (data fetch)?  
Not in the lifecycle hook `componentDidMount`, since setState() triggers a render() call.  
But sometimes... 
Doch in `componentDidMount`! 
In certain cases it's a required behaviour.  


Except if... it's the required behaviour. Like in our post example.
componentDidMount()  is only executed once. So all it can possibly cause is one extra render cycle.
In general: avoid calling setState in componentdidMount, since it will trigger a re-render.
But sometimes: you do need a re-render, for example if we want to output our newly fetched data.  
NB: state initialization through data fetch can be done in componentDidMount. Yes it will trigger a rerender, 

but simply from the normal updated cycle (so: no infinite loop risk).  
I think in general, what should be avoided is setting state in componentDidMount() within a container that's umounted and remounted multiple times - but this shouldn't happen, that's the whole point of a container (vs a component). A container is longer-lived.

### Typical Infinite loop risk?
`componentDidMount()`: called only once, so no risk of infinite loop.  
`componentDidUpdate()`: part of the **update** cycle, so if we use `setState` in there, this will cause an infinite loop!!! (maximum update size exceeded)  
NB: ~~componentWillReceiveProps~~ => use `componentDidUpdate`. `componentDidUpdate` should be my ngOnChange.  

### Batch updates?
Batching • Whenever you call setState on a component, React will mark it as dirty. At the end of the event loop, React looks at all the dirty components and re-renders them. This batching means that during an event loop, there is exactly one time when the DOM is being updated. This property is key to building a performant app and yet is extremely difﬁcult to obtain using commonly written JavaScript. In a React application, you get it by default. 
https://www.slideshare.net/ZhihaoLi1/react-reconciliation-and 


###  Initialization?
It should be noted that it is an anti-pattern to copy properties that never change to the state (just access .props directly in that case). If you have a state variable that will change eventually but starts with a value from .props, you don't even need a constructor call - these local variables are initialized after a call to the parent's constructor.  


### What's a common refactoring when using routes?   
Change child's `componentDidUpdate` into `componentDidMount`.

### What is shouldComponentUpdate for?

### What's an alternative to shouldComponentUpdate?
If we only needs shallow checks of props and state, shouldComponentUpdate can be removed and the component can be transformed into a Pure Component (that will do exactly the same).

### What to be careful about regarding shouldComponentUpdate and it's alternative?
* They can save perf by preventing extraneous rendering calls, but their checks also add performance overhead. 