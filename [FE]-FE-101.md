### What's an SPA vs MPA, and what are the benefits of one over the other? 
SPA = single-page application = behind the scenes it's just one single HTML page.   
Everything is handled by JS including routing (e.g. `react-router`) - this same page is just re-rendered. The frontend tends to make a request to a RESTful API and gets back JSON data. The server is just exposing RESTful endpoints.   
As opposed to an MPA = multi-page application: the backend might send HTML pages, and frontend and backend might be tightly coupled.  
SPA = Good UX since everything happens instantly.

NB: an SPA would have just `ReactDOM.render()` call. 


## DOM events 

### DOM content loaded vs others 
`DOMContentLoaded` is fired when the initial HTML document has been completely loaded and parsed, *without waiting* for stylesheets, images, and subframes to finish loading.  

To detect a fully-loaded page: use `load` event instead.

