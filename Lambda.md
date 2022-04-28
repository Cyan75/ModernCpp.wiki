## 1. Function Objects and Callbacks
  * a function object : an object of a class or a structure having the function call operator overloaded
  * STL algorithms : a function pointer or a **function object** passed as callback
* #### Function Object(Functor)
  * Object with overloaded function call operator
  * call to overloaded function call operator resembles a global function call
  * can be used as a callback instead of function pointers
  * more efficient that function pointer
  * usually implemented as structs

| **Function Pointer** | **Function Object** |
|--|--|
| invoked through a pointer | invoked through an object |
| dynamic in nature | static in nature |
| can be specified at runtime | must be specified at compile time |
| difficult to optimise | easy to optimise |
| slow | fast |
| cannot store state | can store state |


## 2. Lambda Expressions
