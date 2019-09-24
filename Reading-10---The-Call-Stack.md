## The Call Stack

The list of things to do. Javascript's call stack is **synchronous,** meaning things are done one at a time from a queue.

**asynchronous** javascript means there's a callback function and event loop and a task queue - things being listened for and things waiting to happen etc.

**Last In First Out (LIFO)** - this is the piece about javascript running things from the inside out (I think)

**Stack frame** - when a function's invoked, that function and the things needed to run it are put into memory, that's the stack frame.

**stack overflow** is when a function calls itself without a way to ever stop, and breaks that system

##Debugging and Error Types  

**reference** - variable/function hasn't been declared

**syntax** - can't parse what's coming in

**range** - looking for array[-1]

** type** - tryna access a property of a thing that doesn't exist like string.value instead of Object.value
 
## Debug tools

**console.error** - throw custom error messages in console

**debugger;** - literally write debugger like that into yr code, adds breakpoints

**.try() and .catch()** - use these more 

**Lint!** - lint your code! 
