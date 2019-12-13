# The Call Stack

* _call stack_ - a mechanism for an interpreter (like the JavaScript interpreter in a web browser) to keep track of its place in a script that calls multiple functions. (what function is currently being run and what functions are called from within that function, etc.)
1. When a script calls a function, the interpreter adds it to the call stack and then starts carrying out the function.
2. Any functions that are called by that function are added to the call stack further up, and run where their calls are reached.
3. When the current function is finished, the interpreter takes it off the stack and resumes execution where it left off in the last code listing.
4. If the stack takes up more space than it had assigned to it, it results in a "stack overflow" error.
* call stack is a data structure that uses the Last In, First Out (LIFO) principle to temporarily store and manage function invocation (call)
* _LIFO_ - means that the last function that gets pushed into the stack is the first to be pop out, when the function returns.