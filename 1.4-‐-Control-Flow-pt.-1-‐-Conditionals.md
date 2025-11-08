# Control Flow

Control flow is a programming principle that allows for different results depending on the state of an expression; some blocks of code may or may not be run depending on whether certain conditions are met.

## Conditionals
Conditionals are used to enact control flow. Conditionals take boolean expressions to decide what code blocks are run.

### Boolean Expressions

As stated before, booleans are a primitive type with a `true` or `false` value. Conditionals run if a condition defined by a boolean is met: If the condition established by the boolean is `true`, the block of code will run; if not, it won't. Boolean expressions can be used to create conditional expressions; the most common boolean operators are listed below.

*   `!` - not
*   `==` - equals (not to be confused with the single `=`, which is an assignment operator)
*   `!=` - not equal
*   `>` - greater than
*   `<` - lesser than
*   `>=` - greater than or equal to
*   `<=` - lesser than or equal to

To create a conditional expression with multiple conditions, you can use compound conditional statements:
* `||` - or (either condition(s) can be true for the code to run)
* `&&` - and (all conditions need to be true for the code to run)

Example: If I have peanut butter and bread, make a peanut butter sandwich.

```java
boolean peanutButter = true; // assigned true or false based on having peanut butter or not;
boolean bread = true; // assigned true or false based on having bread or not;

boolean canMakeSandwich = peanutButter && bread; // true.

```
What would happen if we changed one of the trues to falses? Changed the & to ||?

## If Statements
An if/then statement is a type of conditional. If the condition is true, the if statement runs. 

```java
if(condition) {
    result();
}

```
### else statements
An else statement is the block of code that runs if the if statement does not. 

```java

if(condition) {
     result();
} else {
     result2(); // runs if the condition is false
}
```
### else-if Conditional Statements
An else-if statement is similar to an if-else statement, except if the first block of code is not run, there are additional conditional statements. 

```java
if(conditional) {
    result;
} else if(conditional2) {
    result2;
} else {
    result3;
}
```

Example: If you have peanut butter and bread, then make a peanut butter sandwich. If not but you have jelly and bread, then make a jelly sandwich. If none of these conditions are true, then make pancakes.

```java
if(peanutButter && bread) {
    makePeanutButterSandwich();
} else if(jelly && bread) {
    makeJellySandwich();
} else {
    makePancakes();
}
```

When making an if/else statement you can add as many or as little else if statements, depending on your number of conditions. You can also choose to not include an else statement and just have the `if`.

### switch/case statements
A switch case is like a fancy if else statement.

The code attempts to determine if the 'subject (any type of variable) ==  any of the cases'. If any of the statements return true, the code following the case runs. The default case runs when no condition is met.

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

An example of this would be if the food spread is peanut butter, the code defined by the PeanutButter case will run (makePeanutButterSandwich()). If the food spread is jelly, the segment defined by the Jelly case will run (makeJellySandwich()). If the food spread is neither of these spreads, the default case will run: makePancakes(). 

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
Loops are another type of control flow, which you will learn about next.
## Practice Project

1. Continue with your pokemon project
2. Make two pokemon with either the string of "Grass", "Fire", and "Water"
3. 


## Practice Project 2