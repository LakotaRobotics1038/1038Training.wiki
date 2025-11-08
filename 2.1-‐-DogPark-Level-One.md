This is a multi-part project aimed at testing your ability to read UML and understand programming principles and concepts

## UML of Dog Park
Topics: Class and Primitive Variables, Control Statements, Methods and encapsulation

This is a two class activity where we build and design a DogPark class that we utilize and manipulate in the Main class.

```mermaid
---
title: DogPark UML Level 1
---
classDiagram
    class DogPark {
        -String name
        -int maxCapacity
        -int currentCapacity
        +DogPark(String name)
        +DogPark(String name, int maxCapacity)
        +addDog() void
        +removeDog() void
        +closeDogPark() void
        +getName() String
        +setName(String name) void
        +getMaxCapacity() int
        +getCurrentCapacity() int
    }
```
Your DogPark should have a maxCapacity and a currentCapacity to simulate the number of dogs in the park as well as the maximum number of dogs that are allowed in at a time. We want the Main class to be able to instatiate two DogParks one using a default value, and the other using a given value. Then we want tolimit the Main class’ way of interacting with the DogPark objects to be through methods to simulate the idea of dogs entering and leaving one at a time.

## Apply DogPark in Main
- Declare & Instantiate
  - 2 DogParks, 1 for each constructor
- Populate Dog Parks
  - 49 dogs in your first park
  - 20 dogs in your second park
- Output both maxCapacity and currentCapacity for both parks in terminal
- Remove dogs from park
  - 5 in either park
  - 15 in the other park
- Output currentCapacity for both parks
- Close both parks
- Output currentCapacity for both parks