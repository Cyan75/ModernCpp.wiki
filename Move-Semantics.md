## 1. L vs R
<table>
<thead>
<tr>
<th>L-value</th>
<th>R-value</th>
</tr>
</thead>
<tbody>
<tr>
<td>has a name</td>
<td>does not have a name</td>
</tr>
<tr>
<td>all variables</td>
<td>a temporary value</td>
</tr>
<tr>
<td>can be assigned values</td>
<td>cannot be assigned values</td>
</tr>
<tr>
<td><code>++x = 6;</code></td>
<td><code>int result = (x+y)*z</code></td>
</tr>
<tr>
<td>persists beyond the expression</td>
<td>does not persist beyond the expression</td>
</tr>
<tr>
<td>l-value reference : reference to l-value</td>
<td>r-value reference : reference to r-value</td>
</tr>
<tr>
<td>returned by functions returning reference</td>
<td>returned by functions returning value</td>
</tr>
<tr>
<td>

```C++
int & Transform(int &x){
  x*=x;
  return x;
}
```
</td>
<td>

```C++
int Add(int x, int y){
   return (x+y);
}
```
</td>
</tr>
</tbody>
</table>

   * R-value reference `&&` (C++11)
      * a reference created to a temporary
      * represents a temporary
      * created with `&&` operator
      * cannot point to l-values
      * R-value references always bind to temporaries

      ```C++
      int &&r1 = 10;    //R-value reference
      int &&r2 = Add(5,8);    //Add returns by value(temporary)
      int &&r3 = 7+2;   //returns a temporary
      ``` 
       * a temporary will always bind to the function that accepts R-value reference
      * L-value references always bind to l-values

      ```C++
      int x = 10;    
      int &r4 = x;   //L-value reference
      int &r5 = Transfor(x);   //returns an L-value
      const int &r6 =3;    //allowed 
      ```
## 2. Move Semantics
  * Move vs Copy
     * Copy is implemented through copy constructor
     * Copy of the object state is created
         * any cloned member pointer will point to the same address
            * dangling pointer warning!
     * wasteful in case copy is created from a temporary
     * instead, the state can be moved from the source object
         * by deleting only the pointer of the source object
     * implemented through move semantics
         * faster than deep copying with copy constructor

## 3. Rule of 5 & 0
> any resource owned by a class must be released
     * Rule of 5
        * if a class has ownership semantics, then it must provide a user-defined...
           * Destructor
           * Copy constructor
           * Copy assignment operator
           * Move constructor
           * Move assignment operator 
        * this ensures proper handling of the underlying resource
     * Rule of 0
        * if the class does not have ownership semantics, do not provide any user-defined function of Rule of 5
        * the compiler will automatically synthesize the necessary functions
        * any user-defined implementation of some functions will prevent the compiler from synthesizing others
             * a customised move operation will delete the copy and the other move operations
        * a default specifier will cause the compiler to synthesize a default implementation of the move assignment         
 
  
       
     