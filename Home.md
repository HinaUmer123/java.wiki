
Local variables:
•	Local variables are declared in methods, constructors, or blocks.
•	Local variables are created when the method, constructor or block is entered and the variable will be destroyed once it exits the method, constructor or block.
•	Access modifiers cannot be used for local variables.
•	Local variables are visible only within the declared method, constructor or block.
•	Local variables are implemented at stack level internally.
•	There is no default value for local variables so local variables should be declared and an initial value should be assigned before the first use.
Example:
Here, age is a local variable. This is defined inside pupAge() method and its scope is limited to this method only.
public class Test{ 
   public void pupAge(){
      int age = 0;
      age = age + 7;
      System.out.println("Puppy age is : " + age);
   }
   
   public static void main(String args[]){
      Test test = new Test();
      test.pupAge();
   }
}
This would produce the following result:
Puppy age is: 7
Example:
Following example uses age without initializing it, so it would give an error at the time of compilation.
public class Test{ 
   public void pupAge(){
      int age;
      age = age + 7;
      System.out.println("Puppy age is : " + age);
   }
   
   public static void main(String args[]){
      Test test = new Test();
      test.pupAge();
   }
}
Class/static variables:
•	Class variables also known as static variables are declared with thestatic keyword in a class, but outside a method, constructor or a block.
•	There would only be one copy of each class variable per class, regardless of how many objects are created from it.
•	Static variables are rarely used other than being declared as constants. Constants are variables that are declared as public/private, final and static. Constant variables never change from their initial value.
•	Static variables are stored in static memory. It is rare to use static variables other than declared final and used as either public or private constants.
•	Static variables are created when the program starts and destroyed when the program stops.
•	Visibility is similar to instance variables. However, most static variables are declared public since they must be available for users of the class.
•	Default values are same as instance variables. For numbers, the default value is 0; for Booleans, it is false; and for object references, it is null. Values can be assigned during the declaration or within the constructor. Additionally values can be assigned in special static initializer blocks.
•	Static variables can be accessed by calling with the class nameClassName.VariableName.
•	When declaring class variables as public static final, then variables names (constants) are all in upper case. If the static variables are not public and final the naming syntax is the same as instance and local variables.
Example:
import java.io.*;

public class Employee{
   // salary  variable is a private static variable
   private static double salary;

   // DEPARTMENT is a constant
   public static final String DEPARTMENT = "Development ";

   public static void main(String args[]){
      salary = 1000;
      System.out.println(DEPARTMENT + "average salary:" + salary);
   }
}

Showing Local Variable
public class LocalVar {
  public static void main(String args[]) {
    int localvariable = 101;
    System.out.print(localvariable);
  }
}
Showing the Class Variable
public class ClassVar {
  private static int classVariable;

  public static void main(String args[]) {
    classVariable = 101;
    System.out.print(classVariable);
  }
}


Java constructor is invoked at the time of object creation. It constructs the values i.e. provides data for the object that is why it is known as constructor.
Rules for creating java constructor
There are basically two rules defined for the constructor.
1.	Constructor name must be same as its class name
2.	Constructor must have no explicit return type
Types of java constructors
There are two types of constructors:
1.	Default constructor (no-arg constructor)
2.	Parameterized constructor
 




Default  constructor
A Constructors that have no any  parameters is known as default constructor.
Why use parameterized constructor?
Parameterized constructor is used to provide different values to the distinct objects.
Example of parameterized constructor
In this example, we have created the constructor of Student class that have two parameters. We can have any number of parameters in the constructor.
1.	class Student4{  
2.	    int id;  
3.	    String name;  
4.	      
5.	    Student4(int i,String n){  
6.	    id = i;  
7.	    name = n;  
8.	    }  
9.	    void display(){System.out.println(id+" "+name);}  
10.	   
11.	    public static void main(String args[]){  
12.	    Student4 s1 = new Student4(111,"Karan");  
13.	    Student4 s2 = new Student4(222,"Aryan");  
14.	    s1.display();  
15.	    s2.display();  
16.	   }  



private String myField; //"private" means access to this is restricted

public String getMyField()
{
     //include validation, logic, logging or whatever you like here
    return this.myField;
}
public void setMyField(String value)
{
     //include more logic
     this.myField = value;
}


public access modifier
Fields, methods and constructors declared public (least restrictive) within a public class are visible to any class in the Java program, whether these classes are in the same package or in another package.
private access modifier
The private (most restrictive) fields or methods cannot be used for classes and Interfaces. It also cannot be used for fields and methods within an interface. Fields, methods or constructors declared private are strictly controlled, which means they cannot be accesses by anywhere outside the enclosing class. A standard design strategy is to make all fields private and provide public getter methods for them.





Public
Public is the most well known of the Java keywords. Public is also the easiest of the Java access modifiers because of its nature. A variable or method that is public means that any class can access it. This is useful for when the variable should be accessible by your entire application. Usually common routines and variables that need to be shared everywhere are declared public. Here's an example of a MathUtil class that has common math routines and variables.
 



Private
Private helps to encapsulate your methods and variables most effectively. What do I mean by encapsulate? I mean that only things that should be able to access those methods and variables can do so. There is actually only one way a private method or variable can be accessed: within the class that defined them in the first place. Privatevariables and methods are those that are meant to be directly accessed by the Java class that owns them. Here's an example of a Dog class that contains both private variables and private methods:
 


Read more: http://www.java-made-easy.com/java-access-modifiers.html#ixzz41AMdpsCT
class Dummy
{
    private String name;

    public Dummy() {}

    public Dummy(String name) {
        this.name = name;
    }

    public String getName() {
        return this.name;
    }

    public void setName(String name) {
        this.name = name;
    }
}

