Methods are blocks of code that execute everything they contain. We use methods when we want to call a single block of code multiple times in a program without rewriting that block of code.

# Method Syntax
When you declare a method you provide it a method signature, this decides what can use the method and how, the inputs and outputs of the method and the name of the method.

## Method Signature and Declaring Methods
```java
AccessorType static ReturnType methodName(ParameterType varName){
    return var;
}
```
* **Accessor Type** - The well known `Public`, `Private`, `Protected` and `Default`.
* **Static** - The keyword static is optional, by using it in the signature, the method can be used without the class it is in being instantiated.
* **Return Type** - The return type is the object or data type that is being returned by the method. If your method doesn't return a value you can instead use the `void` keyword. A method with a return type must return a variable of the same type at some point in the method.
* **Method Name** - This is the name of the method, there are conventions that programmers use when naming methods to make them more recognizable to other programmers. These conventions are to use camelCase and that methods are verbs or verbal phrases.
* **Parameters** - This is the inputs of a method, you declare them like variables in the method's parentheses. When calling the method you assign the parameters values so that they can be referred to inside the method.

## Calling Methods
After you've declared your method you can call the method by writing it's name and putting in the requested parameters for the program to run the code block in the method.
```java
   methodName(parameter);
```

## Return Statements
Methods don't only have inputs, they also have storable outputs called returns. A method with a return type in it's signature must return a variable with the same type in the code block.
```java
public int openDogPark(){
   this.isOpen = true;
}
```
Whenever you return a value the method code block instantly ends. This means you can return a value while in a loop to break the loop, like so.
```java
private int currentCapacity = 4;

private int getCurrentCapacity(){
   return 0;
   return currentCapacity;
}
```
The method `getCurrentCapacity()` will always return 0 because it is the first return statement that will run ending the `currentCapacity()` method

## Parameters
The inputs of a method 

### Parameters and Constructors
In the Java Class page we talked about a constructor, which we described as "special methods" and like methods Constructors have Parameters
```java
Public class DogPark{
   int maxCapacity;
   
   public DogPark(int maxCapacity){
       this.maxCapacity= maxCapacity;
   }
}
```
This means when we call a constructor of a class you can set values of the class as you instantiate it. A problem with this however is that if we make multiple objects they will all have the same maxCapacity. To get around this issue there is a keyword for objects to be able to refer to themselves. The keyword is 'this' the 'this' keyword references the instance variable of the current object and not the passed in parameter.

## Accessor Methods

Accessor Methods are how we use private variables. We often make variables private in order to prevent other classes from using them when they are not supposed to. The way we do this is by making methods called getter and setter methods. 

### Getter Methods

Getter methods are how we get the value of different variables that are private
 ``` java
public class DogPark {
    private int maxCapacity;

    public int getMaxCapacity() {
        return maxCapacity;
    }
}
```

### Setter Methods 

Setter Methods are methods that we use in order to set the value of our private variables. These methods have a parameter of the same value we are setting so we are able to pass in whatever value we want our variable to be.

```java
public class DogPark {
    private int maxCapacity;

    public void setMaxCapacity(int maxCapacity) {
        this.maxCapacity = maxCapacity;
    }
}
```
## Practice Project