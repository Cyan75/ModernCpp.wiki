## 1. Unique Pointers
    * needs to include <memory> 
    * the underlying pointer does not have to be shared with other parts of the code
    * overloads `*` and `->`
    * `std::unique_ptr` 
         * a class template so it needs to specify the type
         * it has an explicit constructor : cannot use assignment to initialise, use direct initialisation
         * it is used as either a pointer or an obj
         * it is automatically destroyed at the end of the scope
         * cannot create a copy, but it can be moved
             * instead of moving, make passed argument as reference of unique pointer
    * `reset()`
         * if the smart pointer obj holds an existing pointer, that will be deleted
         * it will take  ownership of this new pointer
    * `get()` 
         * returns the underlying pointer
    