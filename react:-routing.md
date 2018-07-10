### React-router vs react-router-dom?
react-router exports the core logics for routing.  
react-router-dom exports also DOM-aware components, like <Link> (which renders an <a>) and <BrowserRouter> (which interacts with the browser's window.history). 


Technically, only react-router-dom  is required for web development. It wraps react-router  and therefore uses it as a dependency.  


###  When using react-router, why use Link over a normal HTML link?
Normal anchor tags when clicked would redirect but also reload the page (send a request).  
We don't want this since we want to keep app state!  
That's what react-router Link are for. 

### `<Link to="/new-post">New</Link>`: relative or absolute path?  
It's always absolute, ie appended to the root domain. Even if we do `<Link to="new-post">New</Link>` (no slash).  
 
If need relative:  
* Use the `to={{}}` syntax 
* `to={{path: this.props.match.url + '/new', ... }}`. 

### How to highlight currently active link? 
Use `<NavLink to="..." exact>...</NavLink>`. 
!exact is important: without exact, '/' is just considered a prefix (so route will always be considered active and link will always be highlighted).

### How to pass down route-related props? 
Use `withRouter` HOC: 
`export default withRouter(post);` 

### How to order routes? 
Most generic at the end, since Routes are parsed from top to bottom (first match).  
NOK:   
 `<Route path="/:id" component={Post}/>   <Route path="/new-post" exact component={NewPost}/>  `  

OK:   
`<Route path="/new-post" exact component={NewPost}/>   <Route path="/:id" component={Post}/>`   


### Gotchas  
`exact` and how many components are rendered are unrelated. 
E.g.: 
                `<Route path="/" exact component={Posts}/>
                <Route path="/new-post" exact component={NewPost}/>
                <Route path="/:id" exact component={FullPost}/>` 

"Exact" on line X means: only if route X is **exactly** matched (not just startsWith), display component X.  

But the route can be an exact match of multiple paths (yes it's possible! if path itself is parametrized) - e.g. the route `http://localhost:3000/new-post` matches both `path="/:id"` and `path="/:new-post"`. The "first-match" mechanism under the hood doesn't fix this: it's NOT exclusive (ie doesn't "return" after encountering first match, so in that case multiple components will be rendered).    

=> To get an exclusive, radio-like behaviour, use `Switch`. 

### How to access route params from a component loaded through `<Route path=... component=.../>`? 
* Wrap in into `withRouter` HOC 
* Access params via `this.props.match.params`
 