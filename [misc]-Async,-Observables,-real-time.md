### why one might use ActiveMQ in a Chat App
Guaranteed delivery is required so ActiveMQ persistent delivery is used (perhaps chats are audited)
Network reliability is known to be poor and chat app needs to handle network drops. A single message can not be lost.
Near real-time monitoring of chat is required from an admin dashboard/console located at an operation center.


### Angular rxjs: how to use operators?  
Use "pipe", the new way:  
`.pipe(
    retry(3, 1000),
    map(employee => employee.name),
    catchError(error => of(null))
  );` (instead of the old way, "patched" operators)  

Problems with the patched operators for dot-chaining are:
- Any library that imports a patch operator will augment the Observable.prototype for all consumers of that library, creating blind dependencies. If the library removes their usage, they unknowingly break everyone else. With pipeables, you have to import the operators you need into each file you use them in.  
- Operators patched directly onto the prototype are not "tree-shakeable" by tools like rollup or webpack. Pipeable operators will be as they are just functions pulled in from modules directly.  
- Unused operators that are being imported in apps cannot be detected reliably by any sort of build tooling or lint rule. That means that you might import scan, but stop using it, and it's still being added to your output bundle. With pipeable operators, if you're not using it, a lint rule can pick it up for you.  
- Functional composition is awesome. Building your own custom operators becomes much, much easier, and now they work and look just like all other operators from rxjs. You don't need to extend Observable or override lift anymore.    

### How can I `await` on an Rx Observable?
`await observable.first().toPromise();` 


### How to wait for asynchronous function in if statement?  
Do NOT try to keep the synchronous pattern (if (req.isLoggeedin())), as it will lead to poorly designed code. Instead, embrace fully the asynchronous coding patterns: anything is possible with it.  
* promisify your function  
* use it as:  
req.isLoggedin().then( isLoggedin => {
    if (isLoggedin) {
        console.log('user is logged in');
    }
}).catch( err => {
    console.log('there was an error:', err); 
});


### Observables vs async iterators?  
https://stackoverflow.com/questions/39439653/events-vs-streams-vs-observables-vs-async-iterators   

### Observables vs promises?  
Promise: handles a single event when an async operation completes or fails. 
* return a single value
* not cancellable (in ES6)
* more readable code with try/catch and async/await   

Observables: an array whose items arrive asynchronously over time. It's like a Stream, and allows to pass zero or more events where the callback is called for each event.  
* work with multiple values over time
* cancellable
* support map, filter, reduce and similar operators
* use Reactive Extensions (RxJS)    

++++ also study all answers and examples from https://stackoverflow.com/questions/37364973/promise-vs-observable 


### How to catch a value that's already been emitted?  
Use a `ReplaySubject` instead of a regular Observable.


