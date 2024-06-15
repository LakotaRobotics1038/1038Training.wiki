1. # Loops
Loops are features used to run through the same block of code multiple times. 

There are two main types of loops, while loops and for loops for our purposes we mostly
use for loops but you will still learn while loops as those are still used

while loops are the simplist, they are while one thing is true it does another thing.

     while(conditional){
         result;
     }

An example of this would be while you have more than 1 cup of cookie dough you make more cookies

    while(cupsOfCookieDough > 1) {
       makeCookies();
    }

for loops are loops used when the number of times that you have been through the loop is important
There is a varaible called i included in most but it may also be named k or j, this varaible usually
the number of times you've been through the loop but could also be the number of times you have left or another number
the i++ or i-- is iteritive, so everytime you go through the loop the i is changed by a value of 1 either greater or less 

     for(int i = 0; i < 10; i++) {
          code;
     }

An example of this is that you could want to make 10 sandwiches

     for(int i = 0; i < 10; i++) {
          makeSandwich();
     }

Another way you could do it is

     for(int i = 10; i > 0; i--) {
          makeSandwich();
     }

# robot code uses

# Practice Project