# What is Inheritance
Inheritance is a programming concept where we make a class a child of another class giving it the **attributes** and **behaviors** of the parent class. By doing this you give the class access to all the `protected`, `public`, and `default` **attributes** and **behaviors** of the parent class.

## Why would you use Inheritance
Suggest you designed an object called bee, the bee has a bunch of attributes like their venomous stinger, compound eyes, and other specific features. Now you need a sweat bee that has a couple different attributes, then a bumble bee, then a carpenter bee and so on. You don't want to rewrite all the features that are the same across all the bees like wings, stingers and eusociality.

### Extending the limits
Using inheritance is quick, all you do is put the `extends` keyword on a class's declaration and the class that you wish to be the parent

```java
public class SweatBee extends Bee {

}
```

By doing this you give the class `SweatBee` access to all the `protected`, `public`, and `default` **attributes** and **behaviors** of Bee as if you declared them in `SweatBee`

### Instanceof tool 
When you make a child class extend a parent class you make the child class share a type with the parent. Let's say you're trying to design an animal that will eat bees as it's main source of food, The animal you design would probably have a method to decide if something is a bee ignoring what type of bee it is. For this reason there is a comparison operator, called `instanceof` that does this. It will check if a child object's parent to see if it's the desired class and provide a true or false statement based on that.
```java
    private SweatBee sweatBee = new SweatBee();

    if(sweatBee instanceof Bee) {
       System.out.println("Sweat bees aren't flies they are bees");
    } else {
       System.out.println("Why in the world are they called sweat BEES!");
    }
```
Of course the if statement will always print true due to the fact Sweat Bees are in fact a type of bee...(I double checked). But this can help if you're designing an object to take in specific objects in variables, like bee hive only accepting Bees of the same species.

## Abstraction
Sometimes the parent class is not a clear cut object that can hold values, such as the concept of an insect. There are examples of insects like ants, flies and bees but just vehicles without any definable traits don't exist. So in programming we use abstract classes to define umbrella terms like an insect so that when we make more defined child classes like bees that are also insects.

```java
public abstract class Insect {
   abstract double mass;
   abstract boolean winged;
   private int numLegs = 6;

   public Insect() {
      
   }

   public abstract void move();
}
```

The abstract class above is a bare minimum representation of an abstract Insect class that may be extended, though we can't instantiate abstract objects because it is the concept of an insect. It is instead used as a parent class for things that may fall under the attributes of the parent Insect class.

### Abstract Attributes
These are attributes in an abstract class that are also abstracted for child classes to determine. See the variables **mass** and **winged**? These are attributes that an insect can have but is not decided for all insects; all insects may or may not have wings and all insects have mass. On the other hand, do you see the **numLegs** variable? This one is already set and not abstracted as all insects have 6 legs.

### Abstract Methods
Abstract methods are similar in that they are defined by the children of whatever class they are abstracted in. The above **move** method is decided the children of the Insect class, as not all insects move the same way; some may fly, some may walk, some may do both in different ways from others.

## Super Keyword
```java
public class Bee extends Insect {

   public Bee(double m) {
      super(m);
   }
}
```

## Interfaces
# Practice Project
# Practice Project x2