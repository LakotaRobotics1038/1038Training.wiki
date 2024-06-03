# A Java class is a blueprint to create an object

Java classes have both **properties** (variables) and **actions** (methods).

[how to make a class]


Java classes for FRC are often used to create **subsystems**. Subsystems are different mechanisms or parts of the robot. 

For example, **the Acquisition subsystem** consists of all the parts of the robot used to acquire a game piece. It has **properties**, such as the acquisition motors and sensors, and it has **actions it can perform**, such as running the motors forwards or backwards. 

`
( very simplified acquisition class)

`
 public class Acquisition {

    
 public class Acquisition {

    private static Motor intakeMotor = new Motor();
    private static Sensor acquisitionLaser = new Sensor();

    public void acquire() {
         intakeMotor.set(speed);
     }
 }
 }
 

`
`