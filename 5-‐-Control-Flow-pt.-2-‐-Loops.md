# Control Flow Continued
Loops are features in control flow used to run through the same block of code multiple times. 

## While-Loops
While loops are the simplest loops. They repeatedly executes code until a specified condition is no longer true. If the while-loop's condition is always true, the loop will run infinitely unless the program is manually ended. 

```java
while(conditional){
    result;
}
```

Loops should also update the condition being evaluated. After a certain amount of time the condition should return false and the loop should end. 

An example of this would be while you have more than 1 cup of cookie dough you make more cookies.
```java
while(cupsOfCookieDough > 1) {
     makeCookies();

     cupsOfCookieDough--;
}
```

### Do-While Loops 
A special type of while loop in which the code in the block is guaranteed to run once before the while's condition (now placed below) is checked.

```java
do {
     // code to be executed at least once
}
while (contition);
```

## For-Loops
For-loops are loops used when you want to perform an action a definite number of times. Even though while-loops can preform a similar task to for-loops by defining, checking and incrementing a variable, for loops take up less space. The variable used is local to the loop. This means it can't be accessed outside of the loop.

### Structure of For-Loops
Unlike while-loops, for-loops define a variable, have their condition and increment their variable all in one set of parentheses.

```java
for(Define; Condition; Increment) {
     //code
}
```

We often define the incrementing variable as `i` and assign it the value 0. Immediately after we check if the condition `i < 10` is `false`, otherwise we execute the code in the for-loop to do

```java
for(int i = 0; i < 10; i++) {
      makeSandwich();
}
```

## Nested For Loop
A nested for loop is a combination of multiple for loops used to have multiple iterating variables in a program.
```java
for (int i = 0; i < 10; i++) {
    for (int j = 0; j < 10; j++) {
        // Code Here:
    }
}
```

This is useful when creating more complex logical problems.

# FRC Example
In this example we use a for-loop to run through a collection of x positions in `visionData`. We do this by iterating through the loop until the integer `i < visionData.size()` which 


In this example, we run the LiftDownCommand until the lift is no longer in the up position.

```java
while(this.isLiftUp == true){
   new LiftDownCommand();
}
```
# Practice Project



# Practice Project 2


