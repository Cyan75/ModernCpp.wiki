### Exception Handling of C++
  * mechanism to handle errors in programs that occur at runtime
  * these errors are called exceptions
  * exist outside the normal functioning of the program
  * required immediate handling by the program
  * if not handled, the program crashes
  * cannot be ignored unlike C error handling

#### Mechanism
  * `try`
    * create a scope/block & exception causing code appears here
    * can contain other try-catch statements
  * `throw`
    * throws an exception from the `try` block
    * exception is object that is constructed in throw statement
  * `catch`
    * handler that catches the exception object
    * should appear just after the `try` block


    * multiple `catch` blocks can exist
  * when the exception is thrown, the control will immediately jump to the `catch` block  
  * multiple `catch` can be replaced by single 
  ```c++
  catch (std::exception&ex){
    std::cout<<ex.what()<<std::endl;
  }
  ```
  * ellipsis `...` : it can catch any kind of exception
  ```c++
  catch(...){
     std::cout<<"Exception"<<std::endl;
  }
  ```

### Stack Unwinding
  * the stack for the function is unwinded and any local objects that have been created on the stack will be properly destroyed by the invoked destructor
  * only destroys local objects
  * objects created on the heap will not be destroyed : lead to memory leak
  * **always use smart pointers** instead of a raw pointer on heap
  * use vector instead of dynamic arrays

### Constructors and Destructors
  * if the constructor throws an exception, then the destructor does not execute
  * use smart pointers instead of raw pointers which need to be deleted manually
  * avoid throwing exceptions at the destructor

### `noexcept`
  * applied to functions(both in declaration and definition)
  * indicates the function *does not throw exceptions*
  * compiler can optimise the function code
    * no need to generate stack unwinding code
  * an exception from such function terminates the program
    * stack may or may not be unwinded
  * not all functions should use `noexcept` specifier
    * especially functions calling other functions (in library)
    * such functions will be exception-neutral
  * C++11 : the destructors of all the classes are implicitly `noexcept`
  * use `noexcept` for user-defined classes that have move operations(move CTOR and move assignment) 