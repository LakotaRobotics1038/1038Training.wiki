# Variables are containers for storing data
We can store data like numbers and single characters inside a variable, we can also manipulate that variable's value.

## Declaring a variable
When declaring a variable the very first thing that you write is the accessor type. There are 4 types of Accessor types, these apply to variables, methods and even classes:

### Data Types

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

#### Enums

An enum is a special collection of data. You can create an enum (a brand new data type), for example `StarterTypes`, that contains different pieces of data; for example 'FIRE', 'WATER', or 'GRASS'. These pieces of data are constants that can be used in different variables. 

```java

enum StarterType{
     FIRE,
     WATER,
     GRASS;
}


StarterType pokemonType = StarterType.GRASS;
```

This new variable, `pokemonType`, now has a starter type, the Grass type. These enum values also correspond to numbers.

Enums are often used in robot code when there are set stages or modes that do not need to change; for example, the three positions that the scoring elevator can be in. Because they are sets of constants, they can be applied easily. 

### Access
When declaring a variable it is important to identify what can access it. Variables are only accessible in the regions in which they are created; this concept is called scope. You can change the size of the accessible range with accessor keywords. There are 4 accessor types:
   1. `Private` - Only the class the variable is declared in can access it.
   2. `Protected` - Only the class and it's children classes (discussed in a later chapter)
   3. `Public` - Any file can access it.
   4. `Default` - Only classes in this package can access it. If you leave the accessor blank this is the default

Using the `private` keywords in java is called encapsulation. This is the java concept where you hide a variable, method or object from other classes to keep code clean and avoid code from being called when it shouldn't.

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
There are different operators to manipulate numerical variables:
 * `-` and `+` shouldn't need introductions
 * `*` and `/` are multiplication and division respectfully.
 * `%` modulus gives the remainder of a division statement.

## Constant Variables
Constants are variables that never change, we use these for values we want to stay the same such as motor ports, you really don't want those to change. We make variables constant using the `final` keyword. We also often store our constant variables with other variables that pertain to the same subsystem, we store these constant variables in constant files. 

### Static
The `static` keyword is used in java to make variables able to be referenced without the class they are stored in to be instantiated.

```java
   public static class AlphabetOrder {
     public final static char firstLetter = 'a';
     public final static char secondLetter = 'b';
     public final static char thirdLetter = 'c';
     public final static char fourthLetter = 'd';
   }
```

## Storing objects in variables
When you create an object, you are creating an instance of the class. As a result, you can access its methods and variables. When creating objects, there are four components: the declaration, the name, the instantiation, and the initialization. 
* Declaration - The object type you are associating the variable with; this is typically the class name
* Name - The variable name of the object
* Instantiation - Creation of the object with the keyword `new`
* Initialization - The call to the constructor to initialize the new object (if the constructor has parameters, put it in the call)

## Storing objects in variables
When you call a class' constructor to create a new object that is called instantiating, we instantiate objects to hold complicated pieces of data that couldn't be stored in a primitive type. Similar to the 8 primitive types we can also store objects inside variables, you do this by putting the class' name as the variable type when declaring and when assigning a value you add the `new` keyword and call that class' constructor to instantiate it.

```java
   Pokemon bulbasaur = new Pokemon();
```
To access the variables and methods of an object, we use the operator `.`



### Assigning values in the constructor
It's a common programming practice to declare variables but only assign them values once you have called the constructor. This is done using the `this` keyword, which is used when you want an object to refer to its own instance.

### String Objects
Strings are a class in the java library, these classes store strings of characters like `"bulbasaur"`. Since Strings are stored in the java library they come with a number of functions we won't use in robot programming. Rather than using the new keyword to instantiate class you can put the characters between two `"` to make the set of characters a string object.
```java
   String voiceline = "Bulbasaur";
```

## FRC Usage of Variables
The subsystems that were mentioned in the Java Classes chapter often contained variable objects such as `motors`, `sensors`, and `ports` (which are usually constants). This is an example of variables that might be in an Acquisition subsystem (changed for simplicity). 
```java
    private static Motor intakeMotor = new Motor(AcquisitionConstants.intakeMotorPort);
    private static Sensor acqLaser = new Sensor(AcquisitionConstants.acqLaserPort);
    private static int motorSpeed = AcquisitionConstants.motorSpeed;

```
Note that when we declare each one as private to ensure that no other class can access this subsystem's attributes. We also declare the motor and encoders as class variables (Motor and Sensor for simplicity, although in the actual robot code they are different) since the 8 base variable types are nowhere near complex enough to actually use. These class variables pass in parameters, which are stored in the constants file and accessed using the `.` as mentioned above. 

## Practice Project
1. Now that we have made our pokemon class let's make a quick change and make the `pokemonType` final.
2. Next declare our pokemon stats, pokemon have speed(`spd`), attack power(`atk`), special attack(`spAtk`), defense(`def`), special defense(`spDef`), and hitpoints(`hp`) 
3. They also have levels, from 1-100.
4. Give your Pokemon a nickname of type `String`.
5. Optionally, create an enum to make your Pokemon `Male`, `Female`, or `Neither`.
6. Finally lets assign those values in the constructor. Pokemon stats go from 10-300.
7. Practice manipulating these values. What happens if the Pokemon levels up? What if it's stats increase?