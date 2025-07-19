#  What is a Java Class
Java is an object-oriented programming language. This means that it relies on classes that act as blueprints for objects. Java classes can contain both attributes and actions, which describes the information an object stores and how it can manipulate data.

We use classes in Java to instantiate objects, meaning we turn the Java class blueprints to usable objects. These objects are what use attributes and actions.
## How to make the simplest class

The important steps of making a simple Java class:
  - Create a file called [name].java (.java is what the java compiler uses to recognize a file)
  - Next you'll declare your class using the 'class' keyword
  - follow it with the same name as your file
  - add curly braces to outline the class

For example:


```java
    class Main {
        // Code
    }
```

Code written between the curly braces are considered a part of the class.

You should follow the examples we provide in a practice file using VS code.

## More complex Java Classes

Currently our java class lacks an **accessor keyword** making it's accessor type `default`. This means that only things inside the same folder as our class can see and utilize it. Usually you want your classes to be **public** so that it can be seen and referenced, to do this write the `public` keyword before the class declaration.

At this point `Main.java` is technically a perfectly fine Java class. However most Java classes also have both **attributes** (variables) and **actions** (methods).

This class lacks a **main method**, the **action** used to start running all applications. Main methods have specific required keywords for the java compiler to recognize and find the method to begin running your program, a main method is written as `public static void main(String[] args) {}`.

```java
    public class Main {
        public static long cerealCode = 91514525142120; // the variable

        public static void main(String[] args) {
           // the (main) method
        }
    }
```
This class also contains a variable. We will talk more about variables in the variables chapter. But for now all you need to know is that they are **attributes** that a class have.

## Constructors. 
Constructors make an instance of the class they're in. This is called instantiating.

To instantiate a class, we use the constructor to create an object that includes the properties and methods of the class. 


```java
    public class DogPark {
        private final int maximumCapacity;
        private int currentCapacity;

        public DogPark(int maximumCapacity, int currentCapacity) {
            this.maximumCapacity = maximumCapacity;
            this.currentCapacity = currentCapacity;
        }
    }
```
In the class `DogPark`, we declare and assign a `maximumCapacity` and `currentCapacity` inside. The constructor of the class sets the `maximumCapacity` and `currentCapacity` variables. This causes the class to now have the values of the variables in the attributes.



Constructors can also take parameters, which are used to initialize attributes.

In the case, of the class `Ball`, we assign the variable `color` inside the constructor, and then it is a parameter when we call `new Ball()`. To access the attributes of our 'ball' object, we use the '.' operator.


```java
     public class Ball {
        private String color;
        
        public Ball () {
            this.color = color;
        }
     }
```
```java
     public class Inventory{
        private Ball ball = new Ball();

        public Inventory(){
            // the inventory constructor. it is empty
        }

        public static void main(String[] args) {
            System.out.println(ball.color); // this code prints the String 'red'
        }
     }

```
## Creating Objects

When you create an object, you are creating an instance of the class. As a result, you can access its methods and variables. When creating objects, there are four components: the declaration, the name, the instantiation, and the initialization. 
* Declaration - The object type you are associating the variable with; this is typically the class name
* Name - The variable name of the object
* Instantiation - Creation of the object with the keyword `new`
* Initialization - The call to the constructor to initialize the new object (if the constructor has parameters, put it in the call)

### Example

```java
//Creating an object of type 'Ball' (the Ball class)
Ball ball = new Ball();
```

Going through each of the components:
* Declaration - Creating an object of the class Ball
* Name - The variable name is "ball"
* Instantiation- Initiating the object with the `new` keyword
* Initialization - Calling the constructor with the last part of the example (Ball())


## Java classes for FRC are often used to create **subsystems**.

Subsystems are different mechanisms or parts of the robot. 

For example, **the Acquisition subsystem** consists of all the parts of the robot used to acquire a game piece. It has **properties**, such as the acquisition motors and sensors, and it has **actions it can perform**, such as running the motors forwards or backwards. 

(Extremely simplified acquisition class)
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
2. Next let's make a `String` variable called `pokemonType`, make the variable equal to your favorite subject. Remember to put quotations around it to make it a string. Like this `String subject = "Fire";`
3. In the constructor, we're going to call the method `System.out.println();` and fill the parentheses with the String variable `pokemonType`.