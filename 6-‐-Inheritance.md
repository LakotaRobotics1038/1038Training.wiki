# What is Inheritance
Inheritance is a programming concept where we make a class a child of another class giving it the **attributes** and **behaviors** of the parent class. By doing this you give the class access to all the `protected`, `public`, and `default` **attributes** and **behaviors** of the parent class.

## Why would you use Inheritance
Suggest you designed an object called bee, the bee has a bunch of attributes like their venomous stinger, compound eyes, and other specific features. Now you need a sweat bee that has a couple different attributes, then a bumble bee, then a carpenter bee and so on. You don't want to rewrite all the features that are the same across all the bees like wings, stingers and eusociality.

### Extending the limits
Using inheritance is quick, all you do is put the extend keyword on a class's declaration and the class that you wish to be the parent

```java
public class SweatBee extend Bee {

}
```

By doing this you give the class `SweatBee` access to all the `protected`, `public`, and `default` **attributes** and **behaviors** of Bee as if you declared them in `SweatBee`

### Instanceof tool 
When you make a child class extend a parent class you make the child class share a type with the parent. Let's say you're trying to design an animal that will eat bees as it's main source of food, The animal you design would probably have a method to decide if something is a bee ignoring what type of bee it is. For this reason there is a comparison operator, called `instanceof` that does this. It will check if a child object's parent to see if it's the desired class and provide a true or false statement based on that.
```java
    private SweatBee sweatBee = new SweatBee();

    if(sweatBee instanceof Bee){
       System.out.println("Sweat bees aren't flies they are bees");
    } else {
       System.out.println("Why in the world are they called sweat BEES!");
    }
```
Of course the if statement will always print true due to the fact Sweat Bees are in fact a type of bee...(I double checked). But this can help if you're designing an object to take in specific classes, like a zoo exhibit only accepting animals from the felis genus.

## Abstraction
Sometimes the parent class is not a clear cut object that doesn't hold any values or .

### Defining the Hive
An insectologist wants an application that can store data on different types of bees in the laboratory, of course bees come with a lot of data. Many attributes and features all bees have in common like wings and eusocial behaviors, but each type of bee has slightly different classifications, habitats and behaviors. It's your job to design and program an application to be able to house features of generic bees and store data of sub species properly.

First let's make a `main` class and call it `App.java`, this is where we will be calling the majority of our methods and data. Second let's make a class called `LabSpecimens.java`, this is where our bee objects will be stored to give us a centralized place to store bees. Make `LabSpecimens.java` a singleton and declare an `arraylist` called `bees` that can store `bee` objects. Make sure there is a getter method for `bees` and because it's an `arraylist` we don't need to make a setter method for it.