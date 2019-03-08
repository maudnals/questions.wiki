### What are some benefits of using axios over the native web APIs ?
* interceptors (=middleware, e.g. to add authentication token in request header) 
* global config (e.g. baseURL)  
* **axios instances** 

### What's an interceptor?
Middleware 

### How to use an interceptor?
Add a return value.  

### Axios interceptor gotcha #1 
```javascript
axiosOrders.interceptors.request.use(req => {
 this.setState({
 error: null
        });
 return req;
      });
``` 

Don't forget to return the request! 