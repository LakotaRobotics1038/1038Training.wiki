#  What is a Java Class
Java is an object-oriented programming language. This means that java relies on classes that act as blueprints for objects. Java classes can contain both attributes and actions, just like how a ball has attributes (such as color and size), and actions (such as rolling). 

We uses classes in java to instantiate objects which act as complex attributes for 
## How to make the simplest class
   - Create a file called Example.java
   - In that file type the following code

    class Example { 
    }

The important parts of the above java class:
  - Name your file followed by .java (.java is what java compiler looks for to make your class)
  - add the keyword class to the start so java knows that you are making a class
  - follow it with the same name as your file
  - add curly braces to outline the class

Now you go to VS Code and make your own class of a different name than example.

## More complex Java Classes

However most Java classes have both **properties** (variables) and **actions** (methods).

    public class Main {
        public static String name = "Gavin";

        public static void main(String[] args) {
            System.out.println("Hello" + name);
        }
    }

The `public` keyword means that this class is able to be referenced by any other class. In the example before, we did not give that class a `public` keyword, this means it is `default` meaning it can be accessed by classes in it's folder.

This class contains a **main method**. A main method is how you start an application. There are other types of methods but we will cover them in a different section.

This class also contains a variable. We will talk more about variables in the variables chapter. But for now all you need to know is that they are properties that a class can have. 

## Classes also contain constructors. 

     public class Rock{
        private double mass;
        
        public Rock() {
            mass = 10;
        }
     }

Constructors are special kinds of methods that when called make an instance of the class they're in, this is called instantiating. In the case, of the class `Rock`, we assign the variable `mass` when we call `new Rock()`.
 
     public class Inventory{
        private Rock rock = new Rock();
        public Inventory(){

        }
     }

In the class `Inventory`, we declare and assign a `Rock` object inside the Inventory, in which we call `new Rock()` the constructor of the Rock class. This makes a new object and assigns it to the variable `rock`.

## Java classes for FRC are often used to create **subsystems**.

Subsystems are different mechanisms or parts of the robot. 

For example, **the Acquisition subsystem** consists of all the parts of the robot used to acquire a game piece. It has **properties**, such as the acquisition motors and sensors, and it has **actions it can perform**, such as running the motors forwards or backwards. 

( very simplified acquisition class)

    public class Acquisition {

       private static Motor intakeMotor = new Motor();
       private static Sensor acquisitionLaser = new Sensor();

       public void acquire() {
            intakeMotor.set(speed);
        }
    }



## Practice Project, Classroom Construction

Now open the code editor and design a simple class called `Classroom` that has a constructor.