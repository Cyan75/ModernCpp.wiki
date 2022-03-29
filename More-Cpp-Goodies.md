* ## Enumerated Type `enum`
   * symbolic constants(restricted range of values) or enumerators
   * internally represented as undefined integral
   * implicitly convert to an integer, not the other way round
   * default start value is 0
   * visible in the scope in which they are defined
   ```C++
   enum Colour(Red = 4, Green, Blue);
   ```
   in this case Red = 4, Green = 5, Blue = 6
   * the scope of the enumerator is the same as that of its type
       * any redefinition of the same keyword will result in a compile error
   * #### [C++11] scoped enum `enum class` : differentiate with scope resolution operator `::`
     * it is possible to specify a type  
     `enum class TrafficLight : char{RED = 'b', GREEN, YELLOW};`  
       in this case, GREEN will be 'c', and YELLOW will be 'd'
     * use `int` as the underlying type : better portability across different C++ compilers
     * does not pollute the global namespace with enumerator names
     * improve the readability of the code

* ## String
   * raw strings : traditional character arrays
      * size specification
      * in case of dynamic array, it needs to be deleted with `delete[]`
      * `strcpy(a,b)` : store b to a
      * `strcat(a,b)` : concatenate b to a
      * `strcpy` and `strcat` automatically append a null terminating char at the end
   * `std::string`
      * do not have to care about deallocation
      * return by value
      * `string.c_str()` : get c- style string
      * following three initialisation are identical but always prefer the direct initialisation
         * `std::string s = "assign"`
         * `std::string s("assign")`
         * `std::string s {"direct"}` : C++11
      * literal s 
         ```C++
         using namespace std::string_literals;
         auto n2 = "Cyan Jo"s;
         ```
* ## User-defined Literals
   * literal : fixed value that appears directly in the code
   * C++11 : customisation by using different suffixes
   * modified literals : increase type safety
   ```
   <return type> operator "" _ <literal> (<arguments>)
   ```
    * `operator ""` : defines a literal operator function
    * `<return type>` : can be any type(can be void)
    * `_<literal>` : always starts with underscore followed by a name
      * literals without underscore are reserved for STL
    * `<arguments>` : can be of following types. only these types can be suffixed to make a user-defined literal
       * integer : unsigned long long
       * floating point : long double
       * character : char, wchar_t, char16_t, char32_t
       * string : const char *
    * Literal operator functions cannot be member functions, always global
* ## `constexpr`
    * represent an expression that is constant
    * such expressions are possibly evaluated at compile time
    * can be applied to variable declarations of functions
    * may increase the performance of the code as computation is done at compile time  

   | `constexpr`                | `const`                               |
   |----------------------------|---------------------------------------|
   | evalueated at compile time | evalueated at compile time or runtime.  it can be deferred until runtime|
   | create to expressions that can be evaluated at compile time | indicate the value cannot be modified |
    * `constexpr` variables are `const`, but not the other way around
    * a constexpr function accepts and returns only literal types
       * void, scalar types(int, float, char), references, ect...
    * should contain only single line statement that should be a return statement
    * all constexpr functions are implicitly **inline functions**

* ## `std::initialiser_list` (C++11)
   * lightweight proxy object that represents an array of objects
   * Constructed automatically from a braced list of elements
      * auto
      * ranged for loop
      * constructor
      * function
   * not a true container but has similar behaviour
   * provides access to its elements through iterators
   * defined in <initialiser_list> header

* ## Dynamic Array `std::vector`
   * do not have to worry about memory management : the vector takes care of that automatically

* ## Unions
   * Gives the ability to represent all the members in the same memory : save space
   * disadvantages
      * cannot know the active member thus its holding type
      * nested types with non-default constructors deletes the default constructor of the union 
      * cannot assign objects of user-defined types directly to a union member
      * user-defined types are not destroyed simplicity
      * cannot have a base class
      * cannot derive from a union
      * cannot contain virtual functions
   * CTOR can only initialise one member
   * members of a union is public by default
   * the size of a union is determined by the largest member type
   