# A Java class is a blueprint to create an object

Java classes have both **properties** (variables) and **actions** (methods).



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



## Practice Project

[how to make a class]
   - Create a file called Example.java
   - In that file type the following code

    class Example { 
    }

The important parts of the above java class:
  - Name your class followed by .java (.java is what java looks for to make your class)
  - add the keyword class to the start so java knows that you are making a class
  - follow it with the same name as your file
  - add curly braces to outline the class

Now you go to VS Code and make your own class of a different name than example.