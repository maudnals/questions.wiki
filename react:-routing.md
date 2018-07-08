### React-router vs react-router-dom?
react-router exports the core logics for routing.  
react-router-dom exports also DOM-aware components, like <Link> (which renders an <a>) and <BrowserRouter> (which interacts with the browser's window.history). 


Technically, only react-router-dom  is required for web development. It wraps react-router  and therefore uses it as a dependency.  


###  When using react-router, why use Link over a normal HTML link?
Normal anchor tags when clicked would redirect but also reload the page (send a request).  
We don't want this since we want to keep app state!  
That's what react-router Link are for.