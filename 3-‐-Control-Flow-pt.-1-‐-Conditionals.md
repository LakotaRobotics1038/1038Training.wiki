## Main Lesson

Control flow is a coding principle that allows for different results depending on certain conditions; some blocks of code may or may not be run if the proper conditions for them are not met. 

Conditionals are used to enact control flow.

### if statements
An if/then statement are types of conditionals 
```java
if(boolean) {
    result;
}
```
A **boolean** is essentially a true or false statements. Conditionals rely on boolean statements to determine the result. If the condition established by the boolean is **true**, the block of code will be run; if not, it won't.

### Different operators that are often used in conditionals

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
boolean peanutButter; // assigned true or false based on having peanut butter or not;
boolean bread; // assigned true or false based on having bread or not;

if(peanutButter && bread) {
    makeSandwich();
}
```
Using the and operator, the overall boolean will not be true unless both conditions are met. What would happen if we replaced the and operator with an or operator?


### if/else statements
An if/else statement are the same thing as if/then statements except its multiple combined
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
When making an if/else statement you can add as many or as little else if statemtnts as you want even doing 0
```java
if(peanutButter && Bread) {
   makePeanutButterSandwich();
} else {
   makePancakes();
}
```
### switch/case statements
A switch case is like a fancy if else statemnt so you can write if else statements easily
The subject is first evaluated, then it will go through the cases and see if there is a match, if there is
it will do the code that follows the case. Default is what happens when no case works it is optional
```java
switch(subject)
    case firstTry:
        result1;
    case secondTry:
        result2;
    default:
        result3;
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
Loops are another type of control flow, but they were covered sepeartely in the loops category
## Practice Project

