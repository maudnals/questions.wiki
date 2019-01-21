## Pure function
pass dependencies as input > dependency on external values
modify resources creates undeterminability
= change values in an observable way (= visible outside of the function) 

## gotchas

return x--; WILL NOT WORK!! (post-decrement)
=> use instead pre-decrement: return --x;

# referential transparency
An expression always evaluates to the same result in any context.