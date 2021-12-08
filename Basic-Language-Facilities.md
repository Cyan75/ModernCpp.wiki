* VS project structure
  * a project has multiple solutions each of which have multiple cpp files.

* ### **C++ Build Steps**
  #### 1. Preprocessor `#`
     * `include` s get replaced with file content
     * macros are expanded
  #### 2. Compilation
     * syntax check
     * convert .cpp and .h to .obj, object code
        * object code contains a sequence of machine-readable instructions that is processed by the CPU
  #### 3. Linking : link with the standard libraries
  #### 4. Generate .exe : the output of linking

* Primitive types
   * Arithmatic(bytes)
>  see `<climits>` or `<limits.h>` and `<cfloat>` or `<float.h>`
     * integral : bool(1), char(1), wchar_t(2), char16_t, char32_t, short(2), int(4), long(4), 
        * long long(8)
     * float : float(4), double(8), 
        * long double(8) 
   * void : for pointers and functions

* Modifiers
   * modifiable : signed, unsigned, short,long
   * qualifiers : const, volatile, static

* Console I/O
   * std::basic_ostream, std::basic_istream
     * type def or the two : std::ostream, std::istream
   * `<iostream>`
     * cout <<
     * cin >>

* Function Call
   * C++ compilers does not allow invoking the function before it sees the prototype or the definition
   * functions in different files
      * All other files must have the prototype or the declaration before invoking
      * make a new .cpp file having the definition of the function in the source file directory
      * make a header file to write the prototyping or declaration of the function in the header file directory
      * the source file with main() only includes the header file. Not the cpp file
      * functions defined before main() must be inside of the main source file


* Uniform Initialisation
   * use `{}` to initialise all types, both scalar and array
   * direct and copy initialisation
      * direct : `int a(5);`
      * copy : `int a = 5;`
         * aggregate initialisation : `int a[3] = {1, 2, 3};`
   * value initialisation(unifor initialisation)
        * `int b{5}`
        * `char b[10] {};`
   * value initialisation of variables based on heap
     * `int *p1 = new int{}`
     * `char *p2 = new char[10]{};`
   * advantages
     * forces initialisation
     * can use direct initialisation for array types
     * prevents narrowing conversions. float ⟶ int
       * `float f{};` `int i{f};`

* Pointers
   * all the  pointers should be initialised
   * void pointers 
      * can point any kind of variable
      * are used in special cases
   * null pointers(nullptr instead of NULL)
      * defined as 0 in most compilers
      * used to initialise pointer types
      * C++11 : **nullptr**
        * `int *ptr = nullptr;`
      * cannot write into a null pointer


* Reference vs Pointer
   | Reference | Pointer |
   | - | - |
   | needs an initialiser | initialiser is optional |
   | should be †l-value | need not be l-value |
   | cannot be nullptr | can be nullptr |
   | bound to its reference | can point to other variables |
   | no storage needed. it is another name | has its own storage with a different address |
   | dereference not required | require dereference operator to access the value |  

    † l-value : a locator or left value can be modified

* const : a good practice for magic numbers
   * values cannot be modified
   * commonly used with references
   * with a compound type
      * a pointer to a constant must be a constant. 
       ```c++
         const int MAX_SIZE = 10;
         const int *const ptr = & MAX_SIZE;
       ```
     * a reference to a constant : frequent for arguments
       * initial value of reference to non-const must be an l-value
       * Either a literal or an l-value can be passed to a constant reference 
  

* auto : the compiler infers the type - strongly depends on the initialiser 
   * avoid using asterisk when initialising references or pointers for auto
    ```c++
    const int x = 10;
    const auto var = x;
    auto &var1 = x;
    auto ptr = &x;
    ```

* range-based for loop
   ```c++
    int arr[] = {1,2,3,4,5};
    for(auto &x : arr) {
       std::cout<<x<<" ";
    }
   int * pBegin = std::begin(arr);
   int * pEnd = std::end(arr);
   while (pBegin != pEnd){
     std::cout<< *pBegin <<" ";
     ++pBegin;
   }
   ```
   * `std::begin(arr)` and `std::end(arr)`
      * `std::begin(arr)` : address of the beginning of arr
      * `std::end(arr)` : address of the end of arr