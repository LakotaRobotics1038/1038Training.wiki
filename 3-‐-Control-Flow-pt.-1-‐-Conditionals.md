# Control Flow

Control flow is a programming principle that allows for different results depending on the state of an expression; some blocks of code may or may not be run if the proper conditions for them are not met. 

## Conditionals
Conditionals are used to enact control flow. Conditionals take boolean expressions to decide what code blocks are run, 

### Boolean Expressions

A `boolean` as stated before are a primitive type that holds a `true` or `false`. Conditionals rely on booleans to determine the result. If the condition established by the boolean is `true`, the block of code will be run; if not, it won't. Of course there are ways to manipulate the boolean statement. We do this by using boolean expressions; the most common boolean operators 
are listed below.

*   `&&` - and
*   `||` - or
*   `!` - not
*   `==` - equals (not to be confused with the single `=`, which is an assignment operator)
*   `!=` - not equal
*   `>` - greater than
*   `<` - lesser than
*   `>=` - greater than or equal to
*   `<=` - lesser than or equal to

An example of this would be, if I have peanut butter and bread, make a peanut butter sandwich.

```java
boolean peanutButter = true; // assigned true or false based on having peanut butter or not;
boolean bread = true; // assigned true or false based on having bread or not;

boolean canMakeSandwich = peanutButter && bread; // true.
}
```
Using the and operator, the overall boolean will not be true unless both conditions are met. What would happen if we changed one of the trues to falses? Changed the & to ||?

## If Statements
An if/then statement are types of conditionals 

```java
if(boolean) {
    result();
}

```
### else statements
An else statement is the block of code that runs if the if statement does not. 

```java

if(boolean) {
     result();
} else {
     result2(); // runs if the boolean returns false
}
```
### if/else conditional statements
An if/else conditional statement are similar to if-then statements, except if the first block of code is not run, there are additional conditional statements. in 

```java
if(conditional) {
    result;
} else if(conditional2) {
    result2;
} else {
    result3;
}
```

An example would be, if you have peanut butter and bread than make a peanut butter sandwich
if you dont then if you have jelly and bread then make a jelly sandwich
if you dont then make pancakes

```java
if(peanutButter && bread) {
    makePeanutButterSandwich();
} else if(jelly && bread) {
    makeJellySandwich();
} else {
    makePancakes();
}
```

When making an if/else statement you can add as many or as little else if statements. You can also choose to not include an else statements and just have the `if`.

### switch/case statements
A switch case is like a fancy if else statement.

The code attempts to match the subject to each of the cases; it creates a boolean statement `subject == case`. If any of the statements return true, it will do the code that follows the case. Default is what happens when no case works.

```java
switch(subject)
    case caseOne:
        result1;
        break;
    case caseTwo:
        result2;
        break;
    default:
        defaultResult;
        break;
```

An example of this would be if you have jelly, make a jelly sandwich, if you have peanut butter make a peanut butter sandwich,
or else make pancakes

```java
switch(foodSpread) {
    case PeanutButter:
        makePeanutButterSandwich();
    case Jelly:
        makeJellySandwich();
    Default:
        makePancakes();
}
```
Loops are another type of control flow, but they will be covered separately in the loops category.

## If Statement Shorthand
There is a shorthand for if/else statements. Instead of writing:

```java
if (condition) {
  variable = result1;
} else {
  variable = result2;
}
```

You can simply write:

```java
variable = condition ? result1 : result2;
```

However this is less readable so it is preferred to be used only for return statements

## FRC EXAMPLE
When we run auton on the our robots we have to check what side of the field we're on so that the robot is facing the right direction .

```java
 this.alliance = alliance.get();
 if (this.alliance == Alliance.Blue) {
    new Rotation2d(270);
 } else if (this.alliance == Alliance.Red) {
    new Rotation2d(90);
 }
```

## Practice Project
1. Go back to the Pokemon class from the last chapter. 
2. Pokemon attacks can miss. Write an if/then statement that takes a number, and compares it to another number. IF the number is greater, the attack will miss. If the number is smaller, it will not.
3. Create a String variable called evolutionStatus. 
4. Pokemon types are super effective against other types. Your Pokemon has a type. Create a variable called enemyType. Create a switch/case statement that matches the enemy type to each of the types your Pokemon is super effective/ineffective against. If your Pokemon is super effective against the enemy, assign that fact to a variable. 
