### How to apply styles?   
In `Person.js`:
`import './Person.css';` // syntax is... just like a JS import.  
That's because of webpack: webpack will transform this and inject the right `style` tags in `index.html`.   
With webpack's preconfig on `create-react-app`, the build also covers autoprefixing. 

### What are CSS modules? 
CSS Modules is not an official spec or an implementation in the browser but rather a process in a build step (with the help of Webpack/Browserify) that changes class names and selectors to be scoped, kinda like namespaced.

### How to scope styles?   
By default styles are not scoped.  
Ways to scope styles:  
* Apply `className="Person"` onto the wrapping div of the person component, and use this in `Person.css` - but artificial nesting and more prone to error    
* Artificial scoping with scss - but artificial nesting and more prone to error    
* Use Radium - but old now
* Inline styles - but limitations like hover
* BEST: CSS modules - setup once -> naturally scoped! Class names will bre replaced by unique, scoped identifiers. Then one can import classes as a JS object. To do this, need to eject from create react app and edit webpack config. 

### How to apply inline styles? 
Use Person class variable `style` and then on the wrapping div, `style={style}`.

### Limitations of inline styles? 
No pseudo selectors or media queries.

### What's the good practice for inline styles declaration? 
In return(), but : not inside the render function.  Do it cleanly outside, so that the JSX only contains <> and simple {}.

### Nice way to have multiple CSS classes? 
classes as an array, and then classes.push , classes.push, then in JSX classes.join(' ')
### Why the key ppty is important in lists
Visible for example in the "highlight updated" of react developer tools.
### JS Core:
map(x, index) : index come sout of the box