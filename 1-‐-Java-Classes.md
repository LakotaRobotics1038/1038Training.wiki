#  What is a Java Class
Java is an object-oriented programming language. This means that java relies on classes that act as blueprints for objects. Java classes can contain both attributes and actions, for example a ball has attributes such as color and size, and actions such as rolling. 

We use classes in java to instantiate objects which act as complex attributes.
## How to make the simplest class

The important parts of the above java class:
  - Name your file followed by .java (.java is what java compiler looks for to make your class)
  - add the keyword class to the start so java knows that you are making a class
  - follow it with the same name as your file
  - add curly braces to outline the class

   - Create a file called Ball.java
   - In that file type the following code

```java
    class Ball { 
    
    }
```

You should try to follow the examples we provide in a practice file using VS code.

## More complex Java Classes

However most Java classes have both **properties** (variables) and **actions** (methods).

The `public` keyword means that this class is able to be referenced by any other class. In the example before, we did not give that class a `public` keyword, this means it is `default` meaning it can be accessed by classes in it's folder.

This class contains a **main method**. A main method is how you start an application. There are other types of methods but we will cover them in a different section. **Main method**'s have specific required keywords, a main method is written as `public static void main(String[] args);` 
 * public
 * class
 * class name(Main)
 * static
 * void
 * main method
 * parameters(String[] args)
 * arrays
```java
    public class Main {

        public static void main(String[] args) {
           
        }
    }
```
This class also contains a variable. We will talk more about variables in the variables chapter. But for now all you need to know is that they are properties that a class can have. 

## Classes also contain constructors. 
Constructors are special kinds of methods that when called make an instance of the class they're in, this is called instantiating. In the case, of the class `Rock`, we assign the variable `mass` when we call `new Rock()`.
```java
     public class Rock{
        private double mass;
        
        public Rock() {
            mass = 10;
        }
     }
```


```java
     public class Inventory{
        private Rock rock = new Rock();
        public Inventory(){

        }
     }
```
In the class `Inventory`, we declare and assign a `Rock` object inside the Inventory, in which we call `new Rock()` the constructor of the Rock class. This makes a new object and assigns it to the variable `rock`.

## Java classes for FRC are often used to create **subsystems**.

Subsystems are different mechanisms or parts of the robot. 

For example, **the Acquisition subsystem** consists of all the parts of the robot used to acquire a game piece. It has **properties**, such as the acquisition motors and sensors, and it has **actions it can perform**, such as running the motors forwards or backwards. 

( very simplified acquisition class)
```java
    public class Acquisition {

       private final Motor intakeMotor = new Motor();
       private final Sensor acquisitionLaser = new Sensor();

       public void acquire() {
            intakeMotor.set(speed);
        }
    }
```


## Practice Project, Pokemon Construction

1. Now open the code editor and design a simple class called `Pokemon` that has a constructor.
2. Next let's make a `String` variable called `pokemonType`, make the variable equal to your favorite subject. Remember to put quotations around it to make it a string. Like this `String subject = "Ghost";`
3. In the constructor, we're going to call the method `System.out.println();` and fill the parentheses with the String variable `pokemonType`.