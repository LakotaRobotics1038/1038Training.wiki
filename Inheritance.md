### What is Inheritance
Inheritance is a programming concept where we make a class a child if another class giving it the attributes and behaviors of the parent class.

### Why would you use Inheritance
Suggest you designed an object called bee, the bee has a bunch of attributes like their venomous stinger, compound eyes, and other specific features. Now you need a sweat bee that has a couple different attributes, then a bumble bee, then a carpenter bee  and so on. You don't want to rewrite all the features that are the same across all the bees like wings, stingers and eusociality.

### Extending the limits
Using inheritance is quick, all you do is put the extend keyword on a class's declaration and the class that you wish to be the parent


    public class SweatBee extend Bee {
    
    
    }


By doing this you give the class SweatBee access to all the protected, public, and default attributes and behaviors of Bee.