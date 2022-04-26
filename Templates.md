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

### Non-type Template Arguments
  * expression that is computed at compile time within a template argument list
  * must be a constant expression 
  > - constant expressions : address, reference, integrals, nullptr, enums
  * part of the template type
  * used by `std::begin` and  `std::end` 

---

### Perfect Forwarding (C++11)
  * an R-value initialised with an L-value invokes copy CTOR
    * copy CTOR Is invoked for L-values
    * use `std::move` to handle this
  ```C++
  class Employee{
    std::string m_Name;
    Integer m_Id;
  public:
     Employee(const std::string &name, const Integer &id) : m_Name{name}, m_Id{id} {
         std::cout<<"Employee(const std::string &name, const Integer &id)" << std::endl;
     }
     Employee(std::string &&name, Integer &&id): m_Name{name}, m_Id{std::move(id)} {
        std::cout<<"Employee(std::string &&name, Integer &&id)"<<std::endl;
     }
  };

  int main(){
     Employee emp{"Jake", 100};
     return 0;
  }
  ```
  * CTOR taking templated argument handles this
  ```C++
  template<typename T1, typename T2>
  Employee(T1 &&name, T2 &&id): m_Name{name}, m_Id{id}{
     std::cout <<"Employee(T1 &&name, T2 &&id)"<<std::endl;
  }
  ```
  * when L-values are passed as arguments, they remain L-value references
  * when R-values are passed as arguments, they become R-value references
    * this will happen only when the function template accepts R-value references as its argument
    * in case the argument of the function template are of L-value references, the reference collapsing will not apply
  * Perfect forwarding using `std::forward`
    * the information about the type whether it is L-value reference, or R-value reference should be preserved
    *`std::forward` ensures that the argument type is preserved

---    
### Variadic Templates (C++11)
  * template parameter pack : `template<typename...Params>`
    * Params : an alias to the list of template typenames
  * function parameter pack : `void Print(Params... arg);`
    * this function can accept any number and any type of arguments
  * use recursion and a base case function
  ```C++
  template<typename T, typename...Params>
  //Function parameter pack
  void Print(T a, Params... args) {
     Print(args...);
  }

  // base case function
  void Print(){
    std::cout << std::endl;
  }

  int main() {
    Print(1, 2.5, 3, "4");
    return 0;
  }
  ```
  * `sizeof()` : the number of parameters in the template parameter pack and the function parameter pack 

### Class Templates
 > - for classes that can handle different types
 > - STL already has implementation of class templates with containers
  ```C++
  template<typename T, int size>
  class Stack{
    ...
  };
  
  int main(){
    Stack<int, 10> s;
    return 0;
  }
  ```

#### Class Template Explicit Specialisation
  * definition of special behaviour for a specific type by providing  an explicit specialisation of the function template for that type
  * explicit specialisation of a member function template 
     * the function definition should be in the namespace scope
     * the definition inside the class is impossible

#### Class Template Partial Specialisation
  * specialising some of template parameters in a class

### Type Definition `typedef` 
  * introduces a name for an existing type : a new name for existing type
  * this name becomes a synonym of that type
  * useful to construct shorter or more meaningful names for existing types
  * simplifies declaration of some types  
     function pointers and templates
  * implementation details that may change can be encapsulated

### Type Alias
  * creates a name that is a synonym of existing type
  * does not introduce a new type
  * same as a `typedef` declaration
  * created through `using`  
   `using` ***`identifier = type;`***

### Type Traits
  * Type traits give the ability to introspect
    * find the characteristics of types at compile time
    * transform the properties of the type
  * useful in template metaprogramming
  * will either return a boolean or a type when inspecting types
  * provides template-based interface and defined in header
   `<type_traits>`
  * some traits require support from the compiler
    * compiler provides intrinsic for such traits

### Static Assertion
  * `static_assert` is a new kind of declaration for evaluating expressions
  * Accepts an expression and a user defined message
  * used for testing an expression at compile time
  * if the expression returns false, the compiler displays the specified message and compilation fails
