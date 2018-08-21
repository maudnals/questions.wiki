## Create-react-app and structure  

### What is what when shaping the structure manually?   

![](https://user-images.githubusercontent.com/9762897/44392635-f4465d00-a532-11e8-8a8f-04f3676e7be9.png)

### And with create-react-app?

https://user-images.githubusercontent.com/9762897/44392635-f4465d00-a532-11e8-8a8f-04f3676e7be9.png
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


## React dependencies 

### Are react, react-dom and react-router-dom dev or prod dependencies? 
prod.

## Webpack and build config  

### What to keep in mind when importing assets such as img? 
Static path won't work since webpack will bundle our assets and output them in one single folder. Should add a variable that will be dynamically resolved.  

### What is the react-scripts package?
It exposes the whole build workflow.

### How can I manage my build config myself? 
run eject: `yarn eject` . 

### What happens after running eject? 
I don't have just a package json file anymore, there's also a config folder with the webpack configs.

### What's the prod config really for?  
* webpack dev config: define how the build for dev will be done. In development, we want strong source mapping and a localhost server with live reloading or hot module replacement.
* webpack prod config: define how the build for prod will be done. In production, our goals shift to a focus on minified bundles, lighter weight source maps, and optimized assets to improve load time.

### How to use sass in a create-react-app project? 
* Eject 
* Install as an npm **dev** dependency  
* Edit the webpack dev config: Add a new rule as `test: /\.scss$/` before the existing css block, so the project still works with both. Before is important, since order matters in webpack config.  


### How does lazy loading work ? 
```javascript
import Mountain from './containers/Mountain'; 
//... class def starts
<Route path="/mountain" exact component={Mountain}/>
```
--->
```javascript
import asyncComponent from './hoc/asyncComponent'; 
const AsyncMountain = asyncComponent(() => {
  return import('./containers/Mountain.js');
}); 
// ... class def starts 
<Route path="/mountain" exact component={AsyncMountain}/>
``` 
No need to import Mountain synchronously anymore. 

### What does `index.js` look like for an app that's using react-router?   
```javascript
// ... imports
const app = (
  <BrowserRouter>
    <App></App>
  </BrowserRouter>
);
ReactDOM.render(app, document.getElementById("root")); 
```
 