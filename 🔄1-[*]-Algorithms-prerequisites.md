## Logarithms 

### What famous search algorithm has a log in its complexity? Why? Implement it.   
Binary search - see github repo.

## RAM 

### What is RAM? 
RAM stands for random access memory (also called _working memory_ or _memory_).  
RAM is where the computer keeps the variables our functions allocate as code is run. 

### What is it different from ? 
RAM is different from storage (also called _persistent storage_ or _disc_). Storage is where our apps and media files are stored. 
RAM vs storage:  
* RAM is faster but has less space (16GB) 
* Storage is slower but has more space (500GB)  

### What's the link between RAM and CPU? 
No direct link. Think, we're doing some heavy-duty number-crunching.  
* RAM is how many of those numbers can be stored for faster retrieval - the data will get loaded into RAM so it is ready for the CPU to speed things up because RAM is faster to access than storage devices. 
* CPU is how fast those numbers can have mathematical operations performed on them - the CPU processes the stuff in memory.  

So CPU usage and RAM can often correlate, but don't have to.   

### How does the RAM looks inside ?
It's like a tall bookcase with many shelves.   
Shelves are numbered, and the shelf's number is its address.   
Each shelf holds **8 bits**, ie **1 byte** of storage.   

### How is RAM access fast?
There is also a processor, that does the work, and that is connected to a **memory controller**. 
The memory controller does all the actual read and write to the RAM, and has a **direct connection** to each RAM shelf ; because of this **direct connection** we can access the bits at any random address really fast.

![](https://user-images.githubusercontent.com/9762897/44136212-3050a222-a06c-11e8-919f-e829909f394d.png) 

But: computers still get an extra speed boost when reading sequential memory (RAM) adresses. 
Hence the processor has a cache where it stores a copy of the stuff that was recently read from RAM ; and reading from the cache is much faster to read from RAM. 

### How is the cache filled ?  
Whenever the processor asks for the contents of a given memory address, the memory controller also sends the content of a handful of nearby memory adresses, that are then stored in the cache.
