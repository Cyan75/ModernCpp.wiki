### Templates `template<typename T>`
  * generalise software components
  * such components can be reused in different situations
  * operate of any kind of data
  * high performance algorithms & classes
  * compile-time; no runtime costs are involved
  * libraries such as ATL, WTL, Boost, POCO ACE, etc. use templates for implementation

### Function Templates
  * function that accepts template type arguments
  * always begins with template keyword
  * template type argument is called type name
  * can accept any type
  * the template type can be used as return type
---
### Template Argument Deduction
  * process of deducing the type
  * each function argument is examined
  * the corresponding type argument is deduced from the argument
  * the type argument deduction should lead to same type
  * type conversion are not performed 
  * after deduction, the template is instantiated   
  `Max<int>(3.5);` 

### Template Instantiation
  * a template function or class only act as a blueprint
  * the compiler generates code from the blueprint at compile time
  * template instantiation implicitly occurs when ...
    * a function template is invoked
    * taking address of a function template
    * using explicit instantiation
    * creating explicit specialisation
  * full definition of template should be available
  * define in header file
---
### Explicit Specialisation
  * template specialised for a particular type
  * provides correct semantics for some datatype
  * or implement an algorithm optimally for a specific type
  * explicitly specialised functions must be defined in a .cpp file
  * primary template definition should occur before specialisation
---
### Non-type Template Arguments
  * expression that is computed at compile time within a template argument list
  * must be a constant expression 
  > - constant expressions : address, reference, integrals, nullptr, enums
  * part of the template type
  * used by `std::begin` and  `std::end` 
