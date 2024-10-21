Methods are a block of code that once declared runs. We use methods when we want to call a single block of code multiple times in a program without rewriting that block of code.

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
   methodName(Parameter)
```

## Return Statements
Methods don't only have inputs, they also have storable outputs called returns. A method with a return type in it's signature must return a variable with the same type in the code block.
```java
public int usePhysicalMove(){
   int damage = 50;
   return damage;
}
```
Whenever you return a value the method code block instantly ends. This means you can return a value while in a loop to break the loop, like so.
```java
private Object searchBox(){
   String boxContents = "Orange Note"
   return "Empty";
   return boxContents;
}
```
The method `searchBox()` will always return "Empty" because it is the first return statement that will run ending the `searchBox()` method

## Parameters
The inputs of a method 

### Parameters and Constructors
In the Java Class page we talked about a constructor, which we described as "special methods" and like methods Constructors have Parameters
```java
Public class SeriousObj{
   Type lvlOfSeriousness;
   
   public seriousObj(Type lvlOfSeriousness){
       this.lvlOfSeriousness = lvlOfSeriousness;
   }
}
```
This means when we call a constructor of a class you can set values of the class as you instantiate it. A problem with this however is that if we make multiple objects they will all have the same level seriousness. To get around this issue there is a keyword for objects to be able to refer to themselves.

## Accessor Methods


## Practice Project

## Practice Project 2