* OOP
   * objects : building blocks, instances of class
   * simulate interactions of objects in real-world systems
   * allows representation of objects in problem domain as SW objects
   * basic principles
       * Abstraction
       * Encapsulation : hide how the object is internally implemented 
       * Inheritance : hierarchy
       * Polymorphism : represents common behaviour with different implementations 

* Classes
   * `#pragma once`
       * header files can be included in any kind of source file.
       * a single header file might be included in one source file more than once
       * a header file must be compiled once
   * Constructors : called when a class is instantiated
   * Destructors : called when a class instantiation is terminated
   
* structure `struct`
   * the default access of members is public

* Non-Static Data Member Initialisers
    * a convenient way of initialising class members with values during declaration
    * Ensure the members are initialised with valid values
    * Can be used to initialise any type
    * compiler automatically generates initialisation code
    * initialisation in a user-defined constructor takes precedence

* `this`
    * a hidden pointer passed to member function
    * points to the object that invoked the member function
    * provided as a keyword that is meaningful only in member functions
    * can be used to access members inside the member functions
      * have the compiler discern a member variable with the same name as an argument
    * use `*this` to get access to the object itself in the object
    * disassembly view
        * lea(loan effective address) will take the address of the object and put it in ecx register
        * ecx(register) : accessed inside the member functions to get hold of the object

* Constant Member Functions `const`
    * both declaration and definition is qualified
    * **cannot change value of any member variables**
    * useful for creating read-only functions
    * constant objects can invoke only constant member functions

* Static Member Variables `static`
    * not part of the object
    * belong to the class
    * only one copy exists
    * shared between obj
    * cannot be initialised inside the class
    * have to be defined outside the class for initialisation
    * default initialisation assigns default value of the type
* Static Member Functions
    * Functions qualified with `static` keyword
    * required only in declaration
    * belong to class and not objects
    * do not receive this pointer
    * cannot access non-static member of the class
    * can be invoked directly through the class name
       * disassembly view : no address of an object is being passed

* Copy Constructor  
   * the copy of an object is created when...  
       1. manually create a copy of the object
       2. an object is passed by value into a function
       3. the function returns the object by value
   * shallow copy : copying the address(pointer) of the object
       ```
       int *p1 = new int(1);
       int *p2 = p1;
       ```
   * deep copy : copying the value of the object
       ```
       int *p3 = new int(*p1);
       ```
   * all should be defined if a user implements any of them
    > * the constructor may have some resource
    > * non-implementing user defined operations can lead to memory leak or shallow copy
      * Destructor : frees the resource
      * Copy constructor : performs a deep copy
      * Copy assignment operator : performs a deep copy


* Delegating Constructor
   * allow a constructor to invoke another constructor
   * replacement for common initialisation
   * reduces duplicate initialisation doe in multiple constructors
   ```C++
   class Class{
        Class():Class(val1, val2){
        Class(arg1, arg2){
        // initialisation 
   ```

* Default & Deleted Functions
   * a way of requesting the compiler to generate a default implementation of 
some functions
   * `default` : for only functions that can be synthesized by the compiler
       * destructor, copy constructor, assignment operator
   ```C++
   class Inteter{
      int m_value{0};
   public:
      //Integer(){
      //   m_value = 0; 
      //}
      Integer() = default;
      Integer(int value){
           m_value = value;
      }
   };
   ```
   * `delete` : tells a compiler not to synthesize the copy constructor
     