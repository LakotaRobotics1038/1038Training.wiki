# Variables are containers for storing data
We can store data like numbers and single characters inside a variable, we can also manipulate that variable's value.

## Declaring a variable
When declaring a variable the very first thing that you write is the accessor type. There are 4 types of Accessor types, these apply to variables, methods and even classes:

### Type

The data stored in a variable comes in 8 different types
   1. Integers `int` - Holds a non-decimal number of a value between -2147483648 and 2147483647
   2. Longs `long` - Holds larger non-decimal numbers (between -9223372036854775808 and 9223372036854775807)
   3. Shorts `short` - holds smol non-decimal number (between -32768 and 32767)
   4. Doubles `double` - Holds a number which can be a decimal.
   5. Float 'float' - Also holds a number which can be a decimal. Don't bother using this one though.
   6. Byte `byte` - Holds a 8 digits of binary, 128 to -127. 
   7. Character `char`- Holds a single character, 'A' 
   8. Boolean `boolean`- Holds a true or a false value.

Note: Strings are not one of the 8 primitive types. They are technically arrays of chars.

In addition, variables can also contain **objects** like the ones we make using classes. We can create an **instance variable** of the Acquisition class from earlier.
When declaring a variable setting the variable types decides what can be stored in that variable. You can store an 96 in an `int` variable but you can't put 96 in a `boolean`. You can put 99.03 in a `double` but not in an `int`.

### Access
When declaring a variable it is important to identify what can access it. Variables are only accessible in the regions in which they are created; this concept is called scope. You can change the size of the accessible range with accessor keywords. There are 4 accessor types:
   1. `Private` - Only the class the variable is declared in can access it.
   2. `Protected` - Only the class and it's children classes (discussed in a later chapter)
   3. `Public` - Any file can access it.
   4. `Default` - Only classes in this package can access it. If you leave the accessor blank this is the default

Using these keywords in java is called encapsulation. This is the process where you hide a variable, method or object from other classes to keep code clean and avoid random code from being called when it shouldn't.

### Naming
As long as you don't use special characters (excluding underscore) the code should always compile, of course there is an agreed upon way of writing variables so it is easy for everyone to understand others code.
   1. Like how classes are capitalized, variables are camelCase, where the first letter is lowercase but every word after is capitalized. eg. lakotaRobotics.
   2. No spaces in variable names, when naming certain constants you might want to use CONSTANT_CASE where each letter is capitalized and there are 
      underscores in between words. eg. MOTOR_PORT
   3. It is in your best interest not to use one-letter variable names, except for temporary variables such as in loops (coming later). If you must shorten a non-temporary variable it is preferred to use 3 letters. Horizontal -> hor

#### Example
```java
public int atkStat = 24;
```
* The accessor is “public”
* The type of the variable is “int”
* The variable name is number
* The value being assigned is 24

## Manipulating a Variable a value

While in mathematical terms, `x = x + 1` makes literally zero sense, in programming the `=` doesn't mean equals. It is the assignment operator. This means `x` is assigned the value of whatever `x` is plus 1. The process of adding to (or subtracting from) a variable and reassigning that variable the answer is called incrementing and it is used plenty of times in loops.

```java
private int x = 0;
x = x + 1;
x += 1; // shortened version
x++; // super shortened version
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