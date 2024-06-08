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

An if/then statement are types of conditionals 
An example of this would be, if I have peanut butter and bread, make a peanut butter sandwich 

    if(peanutButter && bread) {
        makeSandwich();
    }

An if/else statement are the same thing as if/then statemtns except its multiple combined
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

A switch case is like a fancy if else statemnt so you can write if else statements easily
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

[xyz]

## Practice Project

