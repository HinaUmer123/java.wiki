
### Local variables:
•	Local variables are declared in methods, constructors, or blocks.
•	Local variables are created when the method, constructor or block is entered and the variable will be destroyed 

### Class/static variables:
•	Class variables also known as static variables are declared with thestatic keyword in a class, 

	Default constructor (no-arg constructor)
2.	Parameterized constructor
 




### Default  constructor
A Constructors that have no any  parameters is known as default constructor.
Why use parameterized constructor?
### Parameterized constructor 
it is used to provide different values to the distinct objects.

### public access modifier
Fields, methods and constructors declared public (least restrictive) within a public class are visible to any class in the Java program, whether these classes are in the same package or in another package.
private access modifier
The private (most restrictive) fields or methods cannot be used for classes and Interfaces. It also cannot be used for fields and methods within an interface. Fields, methods or constructors declared private are strictly controlled, which means they cannot be accesses by anywhere outside the enclosing class. A standard design strategy is to make all fields private and provide public getter methods for them.

### Private
Private helps to encapsulate your methods and variables most effectively. What do I mean by encapsulate? I mean that only things that should be able to access those methods and variables can do so. There is actually only one way a private method or variable can be accessed: within the class that defined them in the first place. Privatevariables and methods are those that are meant to be directly accessed by the Java class that owns them. Here's an example of a Dog class that contains both private variables and private methods:
 



  

  