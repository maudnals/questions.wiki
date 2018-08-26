### How to include padding in an element's width and height?
`box-sizing: border-box;`


### What are different approaches for style scoping? 
* shadow DOM is a scoped styles subtree, like in polymer or angular. In angular, the styles specified in @Component apply only within the template of that component.
* CSS modules
* Inline styles

### What are CSS modules? 
CSS Modules is not an official spec or an implementation in the browser.
It's rather a process in a build step (with the help of Webpack/Browserify), that changes class names and selectors to be scoped (=namespaced).

### What is `:host`?
Shadow DOM style scoping (described in the CSS Scoping Module Level 1 by W3C) implies a few special selectors,  like `:host`.
The `:host` pseudo-class selector targets styles in the element that hosts the component (as opposed to targeting elements inside the component's template).