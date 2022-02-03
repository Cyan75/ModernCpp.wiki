## 1. Unique Pointers. 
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

## 2. Shared Pointers
   * unique pointers cannot be copied. They usually are moved
   * once moved, the unique pointers cannot be shared
   * First try using `unique_ptr` then if there is any attempt to copy it, the code will not compile. Use shared pointer then
   * Reference Count
     * shared pointer has an implicit reference count, 
     * `use_count()` : meant to be used only for debugging
     * the reference count will be decremented when an underlying pointer is deleted
       * when the reference count becomes zero, the destructor of the shared pointer will delete the pointer
    * `reset()` : destroys the underlying object, decrements the reference count 
      * reset with a new Pointer
        * decrement the reference count (delete underlying pointer if the reference count becomes zero
        * take ownership of this new pointer
           * the reference count of the new smart pointer is 1

## 3. Weak Pointers. 
   * control block : contains information about the allocated memory. e.g. reference count
   * a weak pointer is always initialised with a shared pointer
   * a weak pointer will internally point to the control block
   * after the shared pointer is released, the weak pointer will still point to the control block
   * multiple weak pointers can point to the same shared pointer
       * the control block will entirely maintain another reference count for the weak pointers
       * the control block will be destroyed only when the weak pointer count will become 0
   * `lock()` : increment the reference count by 1 and return a shared pointer
   * `expired()` : return true when the reference count is 0, false when the reference count is not 0(when the shared pointer still exists)

