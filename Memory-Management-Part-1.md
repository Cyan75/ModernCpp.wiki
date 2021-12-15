* ## Dynamic Memory Allocation
> * stack : allocated automatically for local variables
> * data section : allocated for global and static data
> * **heap** : allocated at runtime - dyanmic
> * **process address space** takes all these memories
  ### 1. `malloc(size)` - C style
     * allocates raw memory on the heap, returns a pointer to the memory
       * `calloc(n,size)`: `malloc` that initialises the memory to 0
          * n : the number of the elements that will be allocated
     * `free`: deallocate the pointer from the dynamic memory
       * the pointer becomes a dangling pointer
       * a dangling pointer should be handled by assigning NULL to it
       * the programmer should check the return type, the value of the pointer after using `malloc`, `calloc`, or `realloc`


  ### 2. `new` and `delete` : these are operators, not functions
      * allocate the memory and initialise
      * new with classes can also call the constructor
      * the pointer after `delete` is a dangling pointer so it has to be set as a null pointer 

  ### 3. `new[]` and `delete[]` : for dynamic arrays
      * 