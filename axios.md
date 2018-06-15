Best features: 
* interceptors (=middleware, e.g. to add authentication token in request header) 
* global config (e.g. baseURL)  
* **axios instances** 

### What's an interceptor?
Middleware 

### How to use an interceptor?
Add a return value.  


### Axios interceptor gotcha #1 
`axiosOrders.interceptors.request.use(req => {
 this.setState({
 error: null
        });
 return req;
      });`
Don't forget to return the request! 

### Axios interceptor gotcha #2 (when used in HOCs) 
! hoc are instantiated each time. But the axios instance is the same! So if we do nothing, we'll have multiple interceptors attached to the same axios instance.  So: to avoid memory leaks and potential errors, it's important to eject the interceptors on hoc's componentWillUnmount.