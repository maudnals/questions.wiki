Best features: 
* interceptors (=middleware, e.g. to add authentication token in request header) 
* global config (e.g. baseURL)  
* **axios instances** 

### What's an interceptor?
Middleware 

### How to use an interceptor?
Add a return value.  


### Axios interceptor gotcha 
axiosOrders.interceptors.request.use(req => {
 this.setState({
 error: null
        });
 return req;
      });
don't forget to return the request!