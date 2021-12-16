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
    * Functions qualified with static keyword
    * required only in declaration
    * belong to class and not objects
    * do not receive this pointer
    * cannot access non-static member of the class
    * can be invoked directly through the class name
       * disassembly view : no address of an object is being passed

