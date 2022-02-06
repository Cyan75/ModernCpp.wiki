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

## 3. Weak Pointers 
   * control block : contains information about the allocated memory. e.g. reference count
   * a weak pointer is always initialised with a shared pointer
   * a weak pointer will internally point to the control block
   * after the shared pointer is released, the weak pointer will still point to the control block
   * multiple weak pointers can point to the same shared pointer
       * the control block will entirely maintain another reference count for the weak pointers
       * the control block will be destroyed only when the weak pointer count will become 0
   * `lock()` : increment the reference count by 1 and return a shared pointer
   * `expired()` : return true when the reference count is 0, false when the reference count is not 0(when the shared pointer still exists)

## 4. Circular References
   * there are two objects and they point to each other
   * using `std::shared_pointer` with circular reference, the underlying memory is not released
      * this causes memory leak
   * use weak pointer :  two objects each with a member pointer, two shared pointers pointing each pointing an object
      1. first shared pointer obj is assigned to the member pointer of the second obj
          1. ref count of the first shared pointer = 2
          2. ref count of the second shared pointer = 1 still
      2. the two objects are destroyed
          1. ref count of the first shared pointer = 1 
          2. ref count of the second shared pointer = 0 : it is destroyed also
          3. as the second obj is destroyed, the ref count of the first becomes 0

## 5. Deleter
   * a callback releases the resource
   * both `std::unique_ptr` and `std::shared_ptr` use default deleters
   * use function objects as deleters rather than function pointer
   * customised deleted
       * function object
       * pointer function
   * customised deleter 
       * unique pointer : need to specify type as a template argument(second argument)
       * shared pointer : doesn't needed. simply pass the deleter as an argument inside the constructor

* ## Dynamic Arrays
   * member accessing operator[] can be used for a unique pointer pointing to a dynamic array
   ```C++
   std::unique_ptr<int[]> p2{new int[5]{1,2,3,4,5}};
   p2[0] = 10;
   ```
   * (C++17) member accessing operator[] can be used for a shared pointer pointing to a dynamic array
   ```C++
   std::shared_ptr<int[]> p3{new int[5]{1,2,3,4,5}};
   p3[0] = 10;
   ```

* ## Function Making : `make_unique()` and `make_shared()`
>  * modern C++ : avoid manually memory allocation using `new` and `delete`
  * pass the argument that will be passed to the constructor of the type
  * `make_unique()` does not store any other information except the pointer
  * `make_shared()` has knowledge of the internals of the shared pointer
     * it will allocate the memory for the code block and underlying resource using single new call
  * make_shared for array is a feature of C++20 and later
  * disadvantage : no custom deleter 