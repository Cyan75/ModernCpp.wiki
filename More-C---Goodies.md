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
   * [C++11] scoped enum `enum class` : differentiate with scope resolution operator `::`
   * it is possible to specify a type
       `enum class TrafficLight : char{RED = 'b', GREEN, YELLOW};`  
       in this case, GREEN will be 'c', and YELLOW will be 'd'

* ## String