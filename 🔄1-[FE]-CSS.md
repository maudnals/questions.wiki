### How to include padding in an element's width and height?
`box-sizing: border-box;`


### What are different approaches for style scoping? 
* shadow DOM is a scoped styles subtree, like in polymer or angular. In angular, the styles specified in @Component apply only within the template of that component.
* CSS modules
* Inline styles

### What are CSS modules? How do they work? How to be able to use them?
* CSS Modules is not an official spec or an implementation in the browser. It's rather a process in a build step (with the help of Webpack/Browserify), that changes class names and selectors to be scoped (=namespaced).  
* Under the hood it's just a JS object, so that classes are mapped to a unique id  
* Activate them with the help of a build took like webpack, in test: css (both dev and build config)   

### When using CSS modules, how to have global styles? 
Prefix the selector with :global.  
`:global .Post { ... }`   
`className="Post"`

### What is `:host`?
Shadow DOM style scoping (described in the CSS Scoping Module Level 1 by W3C) implies a few special selectors,  like `:host`.
The `:host` pseudo-class selector targets styles in the element that hosts the component (as opposed to targeting elements inside the component's template).

### A relatively positioned element will be...
Above all else