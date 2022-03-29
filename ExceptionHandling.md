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
  * avoid throwing exception at the destructor