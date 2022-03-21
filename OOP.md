> ### OOP   
> * System is made up of objects  
> * Objects is an instance of a class  
> * Classes & objects are related  
> * Collaboration is given by the relationship : composition and inheritance  
> * the collaboration defines the behaviour of the system  


## 1. Composition and Inheritance
  ### 1. Composition
   * object composed in another object
   * represents 'has-a' relation
   * reuse behaviour 
  ### 2. Inheritance
   * class inherits the features of another class
   * reuse & inherit behaviour
   * represents 'is-a' relationship   
   * `class <child> : <access modifier> <base>`  
     `class Dog : public Animal`

## 2. Access Modifier
   * Object Construction
      * Constructor executes from base to child
      * Destructor executes from child to base
      * Base data members will be part of child object 
      