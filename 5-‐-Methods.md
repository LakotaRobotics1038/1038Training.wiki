A method is a block of code that runs when called. You are able to pass data to a method in the form of parameters.
```java
static void MethodName(parameter) {
&emsp;// Insert Code Here:
}
```
`MethodName` is set as the name of the method. `Static` defines the method as belonging to the `main` class. `Void` defines the method to not return a value. This can be changed to the returned value's type if a value to return is present. An example of this would be changing the return types value to `int`, `double`, or `float` instead of `void` to represent the return type of the method.
## How do you Access a Method?
<p>A method is able to be accessed by typing the name of the method followed by parenthesis containing the parameters needed. If no parameters are needed, the parenthesis could still be left blank.</p>
<pre><code>MethodName(Parameters)</code></pre>
<h2>How Would I Use Methods in Encapsulation?</h2>
<p>Methods could be used in classes to increase flexibility and allow for reusability.</p>
<pre><code>Class RandomClass {
&emsp;public void MethodName(Parameter1, Parameter2) {
&emsp;&emsp;// Code
&emsp;}
}</code></pre>
<h2>What are Some Commonly Used FRC Java Methods?</h2>

<h4> Each motor in a subsystem will usually have a simple run method </h4>
<pre><code>public void runIntakeMotor(double speed) {
&emsp;intakeMotor.set(speed);
}

public void runSushiMotor () {
&emsp;sushiMotor.set(Constants.motorSpeed);
}
</code></pre>

These are two examples of **run** methods that two different motors might use. In both cases, they return nothing. However the first method **passes in a parameter** so that the speed can be variable. The second method, on the other hand does not pass in a parameter. This is because the statement run by the method uses a **constant variable**. These constant variables are often used for things like motor speed, which do not need to change. 



<h4>Drive method for drivetrain</h4>
<pre><code>public void drive(double xSpeed, double ySpeed, double rot, boolean fieldRelative) {
&emsp;xSpeed *= DriveConstants.kMaxSpeedMetersPerSecond;
&emsp;ySpeed *= DriveConstants.kMaxSpeedMetersPerSecond;
&emsp;rot *= DriveConstants.kMaxAngularSpeed;

&emsp;this.this.applyChassisSpeeds(fieldRelative ? ChassisSpeeds.fromFieldRelativeSpeeds(xSpeed, ySpeed, rot, Rotation2d.fromDegrees(-gyro.getAngle())) : new ChassisSpeeds(xSpeed, ySpeed, rot));
}
</code></pre>