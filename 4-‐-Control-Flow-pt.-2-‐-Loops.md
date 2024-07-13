# Control Flow Continued
Loops are features used to run through the same block of code multiple times. 

There are two main types of loops, while loops and for loops for our purposes we mostly
use for loops but you will still learn while loops as those are still used

## While-Loops
While loops are the simplest loops that repeatedly executes code until its condition is no longer true.
```java
while(conditional){
    result;
}
```
An example of this would be while you have more than 1 cup of cookie dough you make more cookies
```java
while(cupsOfCookieDough > 1) {
     makeCookies();
}
```

## For-Loops
For-loops are loops used when you want to preform an action a definite number of times. Even though, while-loops can preform a similar task to for-loops by defining, checking and incrementing a variable for loops take up less space and the variable used is local to the loop so it isn't used for an arbitrary reason.

###Structure of For-Loops
Unlike their while-loop counterparts for-loops define a variable, have their condition and increment their variable all in one set of parentheses.

```java
for(Define; Condition; Increment) {
     //code
}
```

We define the incrementing variable as `i` and assign it the value 0. Immediately after we check if the condition `i < 10` is `false`, otherwise we execute the code in the for-loop to do 
```java
for(int i = 0; i < 10; i++) {
      makeSandwich();
}
```

##do-while loops

# Practice Project