## Array

### What's an array? 
An array organizes items sequentially, one after another in memory. 
Each position in the array has an index, starting at 0. 

### Runtimes 
(Worst Case)  
space:	O(n)  
lookup:	O(1)  
append:	O(1)  
insert:	O(n)  
delete:	O(n)  

### What are arrays strengths?  
* Fast lookups. Retrieving the element at a given index takes O(1) time, regardless of the length of the array. 
* Fast appends. Adding a new element at the end of the array takes O(1) time.

### What are arrays weaknesses?  
* Fixed size. You need to specify how many elements you're going to store in your array ahead of time. Unless you're using a dynamic array. NB: Arrays in JavaScript and ruby are dynamic (data type and size).
* Costly inserts and deletes. You have to "scoot over" the other elements to fill in or close gaps, which takes worst-case O(n) time.

### Data structures built on arrays
* Don't want to specify the size of your array ahead of time? One option: use a dynamic array.
* Want to look up items by something other than an index? Use an object. 






