#  What is a Java Class
Java is an object-oriented programming language. This means that java relies on classes that act as blueprints for objects. Java classes can contain both attributes and actions, for example a ball has attributes such as color and size, and actions such as rolling. 

We use classes in java to instantiate objects. Which means we turn the java class blueprints to usable objects.
## How to make the simplest class

The important steps of making a simple Java class:
   - Create a file called [name].java
  - .java is what java compiler looks for to make your class
  - add the keyword class to the start so java knows that you are making a class
  - follow it with the same name as your file
  - add curly braces to outline the class

For example:


```java
    class Ball { 
    
    }
```

Everything else in a class goes inside the curly braces.

You should try to follow the examples we provide in a practice file using VS code.

## More complex Java Classes

The `public` keyword means that this class is able to be referenced by any other class. In the example before, we did not give that class a `public` keyword, this means it is `default` meaning it can be accessed by classes in it's folder.

Ball.java is technically a perfectly fine Java class. However most Java classes also have both **properties** (variables) and **actions** (methods).

This class contains a **main method**. A main method is how you start an application. There are other types of methods but we will cover them in a different section. **Main method**'s have specific required keywords, a main method is written as `public static void main(String[] args);`.

```java
    public class Main {
        public int x = 0; // the variable

        public static void main(String[] args) {
           // the (main) method
        }
    }
```
This class also contains a variable. We will talk more about variables in the variables chapter. But for now all you need to know is that they are properties that a class can have. 

## Classes also contain constructors. 
Constructors make an instance of the class they're in. This is called instantiating.

To instantiate a class, we use the constructor to create an object that includes the properties and methods of the class. 


```java
     public class Inventory{
        private Ball rubberBall = new Ball();
        public Inventory(){

        }
     }
```
In the class `Inventory`, we declare and assign a `Ball` object inside the Inventory, in which we call `new Ball()` the constructor of the Ball class. This makes a new Ball object and assigns it to the variable `ball`. This new object has all the attributes of a ball (i.e. color, size) and all the properties (i.e. rolling, whatever else balls do).



Constructors can also take parameters, which are used to initialize attributes.

In the case, of the class `Ball`, we assign the variable `color` inside the constructor, and then it is a parameter when we call `new Ball()`. To access the attributes of our 'ball' object, we use the '.' operator.


```java
     public class Ball {
        private String color;
        
        public Ball (String theColor) {
            color = theColor;
        }
     }
```
```java
     public class Inventory{
        private Ball ball = new Ball('red');

        public Inventory(){
            // the inventory constructor. it is empty
        }

        public static void main(String[] args) {
            System.out.println(ball.color); // this code prints the String 'red'
        }
     }

```
## Manipulating and Instantiating objects.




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
2. Next let's make a `String` variable called `pokemonType`, make the variable equal to your favorite subject. Remember to put quotations around it to make it a string. Like this `String subject = "Fire";`
3. In the constructor, we're going to call the method `System.out.println();` and fill the parentheses with the String variable `pokemonType`.