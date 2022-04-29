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
  * defines an anonymous function object
  * syntactic shortcut for a function object : can create a function without creating a class or structure or having to overload the function call operator
  * can be passed as an argument
  * can accept parameters and return values
  * typically, encapsulates a few lines of code
  * behaves like a normal function when invoked
  * replaces function objects
  * internally, implemented as a nameless function object
  * use auto to provide an explicit name
  * Syntax
  ```C++
  auto fn = [](<args>)<mutable><excp specification> -> <return type> 
  {
     lambda body ...
  }
  // fn is a function object instance
  ```
  * internally implemented as a function object
    * a compiler creates a class and overloads the function call operator in it
    * the function call operator will contain the implementation body of the lambda expression
    * use auto : the name of the class that the compiler internally uses is not known

## 3. Lambda Internals
  * `auto` lambda argument : the lambda expression will work with any type
  * 
 