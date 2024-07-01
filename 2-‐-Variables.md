# Variables are containers for storing data
We can store data like numbers and single characters inside a variable, we can also manipulate that variable's value.

## Declaring a variable
When declaring a variable the very first thing that you write is the accessor type. There are 4 types of Accessor types, these apply to variables, methods and even classes:

### Type

The data stored in a variable comes in 8 different types
   1. Integers `int` - Holds integers
   2. Longs `long` - Holds beeg integers
   3. Shorts `short` - holds smol integers (less than 26 smol)
   4. Doubles `double` - Holds a rational number
   5. Float 'float' - Holds a rational number, needs at the end of number an
   6. Byte `byte` - Holds a 8 digits of binary, 128 to -127
   7. Character `char`- Holds a single character, 'A' 
   8. Boolean `boolean`- Holds a true or a false

In addition, variables can also contain **objects** like the ones we make using classes. We can create an **instance variable** of the Acquisition class from earlier.
When declaring a variable setting the variable types decides what can be stored in that variable. You can store an 96 in an **int** variable but you can't put 96 in a **boolean**

### Access
When declaring a variable it is important to identify what can access it. You do this by hiding variables using Accessor types there are 4 accessor types:
   1. Private - Only the class the variable is declared in
   2. Protected - Only the class and it's children
   3. Public - Anyone can access it
   4. Default - Only classes in this package, if you leave the accessor blank it is default


Using these keywords in java is called encapsulation, this is the process where you hide a variable, method or object from other classes to keep code clean and avoid random code from being called when it shouldn't.

### Naming
As long as you don't use special characters (excluding underscore) the code should always compile, of course there is an agreed upon way of writing variables so it is easy for everyone to understand others code.
   1. Like how classes are capitalized variables are camelCase, where the first letter is lowercase but every word after is capitalized.
   2. No spaces in variable names, when naming certain constants you will want to use CONSTANT_CASE where each letter is capitalized and there are 
      underscores in between words
   3. It is in your best interest not to shorten variables to 1 letter, only when they are temporary as in being declared for methods and loops. If you 
      must shorten a less than temporary variable it is preferred to use 3 letters. Horizontal -> hor

### Other Commonly used keywords for variables
There will be times when you want to access a variable without having to instantiate the class it is in like for const files that store a multitude of variables but isn't an object that can be instantiated. For this you use the 'static' keyword which makes it so that the variable it is on can be accessed without having to instantiate a whole class.
There will also be times when you don't want a variable to be modified. You can ensure the variable stays const by adding the 'final' keyword to the declaration of the variable this makes it so the value it stores can't be changed by any means.

### Example of declaration:
```java
private int castingLevel;
```
This is your average integer, it seems to hold a castingLevel.  
## Assigning a Variable a value

A mathematical nightmare. While, in mathematical terms, `x = x + 1` makes literally zero sense, in programming the `=` doesn't mean equals it means assign. This means `x` is assigned the value of whatever `x` is plus 1. The process of adding 1 to a variable and reassigning that variable the answer is called incrementing and it is used plenty of times in loops.
```java
private int x = 0;
x = x + 1;
```
## Stroing objects in variables

## Constant Variables

## FRC Usage of Variables
When writing robot code we often store instances of parts on the robot in subsystems, portions of the robot involved in an entire action. Think like a hand where each ligament, nerve, joint, and muscle involved in moving your right hand are represented in code as a subsystem. A good example would be Vio-linda our 2024 Crescendo robot's scoring variables
```java
private final CANSparkFlex scoringMotor = new CANSparkFlex(ScoringConstants.scoringMotorPort, MotorType.kBrushless);
private final RelativeEncoder scoringEncoder = scoringMotor.getEncoder();
private double feedAmpSpeed = ScoringConstants.feedAmpSpeed;
```
Note that when we declare each one as private to ensure that no other class can access this subsystem's attributes. We also declare the motor and encoders as class variables since the 8 base variable types are nowhere near complex enough to actually use.
## Practice Project