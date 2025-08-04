This is a multi-part project aimed at testing your ability to read UML and understand programming principles and concepts

## UML of Dog Park

```mermaid
---
title: DogPark UML
---
classDiagram
    class DogPark {
        -String name
        -!int maxCapacity
        -!int currentCapacity
        +DogPark(String name)
        +DogPark(String name, int maxCapacity)
        +addDog()
        +removeDog()
        +closeDogPark()
        +getName() String
        +setName(String name)
        +getMaxCapacity() int
        +getCurrentCapacity() int
    }
```

## Apply DogPark in Main
- Declare & Instantiate
  - 2 DogParks, 1 for each constructor
- Populate Dog Parks
  - 49 dogs in your first park
  - 20 dogs in your second park
- Output both maxCapacity and currentCapacity for both parks in terminal
- Remove dogs from park
  - 5
  - 15
- Output currentCapacity for both parks
- Close both parks
- Output currentCapacity