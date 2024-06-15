## Main Lesson
A conditional is a code statement that ask if one thing is true then do another thing.

### Different operators that are often used in conditionals

*   `&&` - and
*   `||` - or
*   `!` - not
*   `==` - equals
*   `!=` - not equal
*   `>` - greater than
*   `<` - lesser than
*   `>=` - greater than or equal to
*   `<=` - lesser than or equal to

### if statements
An if/then statement are types of conditionals 

    if(conditional) {
        result;
    }

An example of this would be, if I have peanut butter and bread, make a peanut butter sandwich 

    boolean peanutButter = true or false based on having peanut butter or not;
    boolean bread = true or false based on having bread or not;

    if(peanutButter && bread) {
        makeSandwich();
    }

### if/else statements
An if/else statement are the same thing as if/then statements except its multiple combined

    if(conditional) {
        result;
    } else if(conditional2) {
        result2;
    } else {
        result3;
    }

An example would be, if you have peanut butter and bread than make a peanut butter sandwich
if you dont then if you have jelly and bread then make a jelly sandwich
if you dont then make pancakes

    if(peanutButter && bread) {
        makePeanutButterSandwich();
    } else if(jelly && bread) {
        makeJellySandwich();
    } else {
        makePancakes();
    }

When making an if/else statement you can add as many or as little else if statemtnts as you want even doing 0

     if(peanutButter && Bread) {
        makePeanutButterSandwich();
     } else {
        makePancakes();
     }

### switch/case statements
A switch case is like a fancy if else statemnt so you can write if else statements easily
The subject is first evaluated, then it will go through the cases and see if there is a match, if there is
it will do the code that follows the case. Default is what happens when no case works it is optional

    switch(subject)
        case 1stTry:
            result1;
        case 2ndTry:
            result2;
        default:
            result3;

An example of this would be if you have jelly, make a jelly sandwich, if you have peanut butter make a peanut butter sandwich,
or else make pancakes

    switch(foodSpread) {
        case PeanutButter:
            makePeanutButterSandwich();
        case Jelly:
            makeJellySandwich();
        Default:
            makePancakes();
    }

Loops are another type of control flow, but they were covered sepeartely in the loops category
## Practice Project

