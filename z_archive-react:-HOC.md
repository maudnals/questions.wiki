### What are HOCs?
Normal react components that are not representational, they wrap other company to add a new functionality.

### What does an HOC definition look like?
Take in props and return some jsx (see basic def of react components). 


### What to look for when using axios in HOCs ?
! hoc are instantiated each time. But the axios instance is the same! So if we do nothing, we'll have multiple interceptors attached to the same axios instance.  So: to avoid memory leaks and potential errors, it's important to eject the interceptors on hoc's componentWillUnmount. 

### How to handle an HTTP request error locally in the UI?   
 

### Can HOC also be used to wrap a stateless component (functional)? 
Yes! That's the point.