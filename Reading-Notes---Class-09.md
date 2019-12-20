# concepts for functional programming

* functional programming - a style of building the structure and elements of computer programs that treats computation as the evaluation of mathematical functions and avoids changing-state and mutable data

### pure functions

* function purity:
1. It returns the same result if given the same arguments; it is also referred as _deterministic_(a deterministic algorithm is an algorithm which, given a particular input, will always produce the same output, with the underlying machine always passing through the same sequence of states)
2. It does not cause any observable side effects
* If our function reads external files, it’s not a pure function — the file’s contents can change.
* Any function that relies on a random number generator cannot be pure.
* Examples of observable side effects include modifying a global object or a parameter passed by reference.


### higher order functions
* When we talk about higher-order functions, we mean a function that either: takes one or more functions as arguments, or returns a function as its result


# refactoring 
### strategies
* Return early from functions
* Cache variables so functions can be read like sentences
* Check for Web APIs before implementing your own functionality