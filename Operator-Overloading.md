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
   * the lifetime of a resource is bound to a local object(Resource Acquisition Is Initialisation)
       * when the local object is destroyed, its destructor will automatically release the resource
   * smart pointer behaves like a pointer but automatically frees the memory 

## 3. Smart Pointers
> smart pointers provides the overloads of `->` and `*`
   1. `std::unique_ptr`
      * does not share the underlying resource
      * cannot create a copy of the unique pointer
      * the unique pointer can be moved
      * cannot used after move
   2. `std::shared_ptr`
      * share the underlying resource with other parts of the code
      * internally implements a reference count
      * whenever a copy of the shared pointer is created, the reference count is incremented by one
      * the reference count is decremented when a copy of the shared pointer is destroyed
      * if the reference count becomes 0, the underlying resource is released 

## 4. Rules
   * The basic behaviour(evaluation order, precedence, the number of operands) does not change
   * Operator functions should be non-static
       * except for `new` and `delete`
   * operator which excepts more than one argument should always have one of the operands as a user-defined type
   * global overload if first operand is primitive type
   * some operators cannot be overloaded
      * `.`, `? :`, `.*`, `sizeof`, `#`
   * cannot define new operators
   * overload for conventional behaviours only


## 5. Type Conversions
   * ordered by compiler(implicit) or user(explicit- casting operators)
   * conversion between 
      * basic to basic
      * basic to user-defined
      * user-defined to basic
      * user-defined to user-defined
   * Initialiser and Type conversion
      * initialisation by using assignment operator: the compiler will implicitly invoke the corresponding parametrised constructor
   * `explicit` Constructors cannot be invoked by any implicit type conversion
      *  the single argument CTOR may be marked with `explicit` to avoid unwanted implicit type conversion
   * Type conversion operator
      * `operator<type>()` : no arguments, no return type
      * `explicit operator <type>()` : the compiler can never use implicit conversion
           * use explicit type conversion : `static_cast<type>`

## 6. Initialisation, Assignment, and Member Initialiser List
   * prefer initialisation : assignment requires more function calls than initialisation
   * use member initialiser list instead of assigning