## 1. Operator Overloading `operator`
   * custom implementation for primitive operators
   * `<return type> operator <#>(<arguments>)`
   * the number of required arguments
      * global function : the same number of arguments as the operands
      * member function : only one operand is passed as argument through this pointer
   * `friend` : makes a function or a class a friend to the class
      * friends can access all the members of the class(private, protected, or public)

## 2. Basic Smart Pointers 
   * forgetting delete leads to memory leak
   * the lifetime of a resource is bound to a local object
       * when the local object is destroyed, its destructor will automatically release the resource
   * smart pointer behaves like a pointer but automatically frees the memory 