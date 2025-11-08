This is a multi-part project aimed at testing your ability to read UML and understand programming principles and concepts

## UML of Dog Park
Topics: Class and Primitive Variables, Control Statements, Methods and encapsulation

This is a nine class activity where we build and design a DogPark class that we utilize and manipulate in the Main class.

```mermaid
---
title: DogPark UML Level 3
---
classDiagram
    class DogPark {
        -String name
        -List<Dog> dogs
        -int maxCapacity
        +DogPark(String name, int maxCapacity)
        +getName() void
        +setName(String name) void
        +getDogs() List<Dog>
        +addDog(Dog dog) void
        +addDogs(Dog[] dogs) void
        +removeDog(Dog dog) void
        +removeDogs(Dog[] dogs) void
        +getMaxCapacity() void
        +setMaxCapacity(int maxCapacity) void
    }
    class WaterTheme {
        slide(Animal animal) void
    }
    class DogWaterPark {
        +DogWaterPark(String name, int maxCapacity)
        +slide(Animal animal) void
    }
    DogPark <|-- DogWaterPark
    WaterTheme <-- DogWaterPark
    class Size {
        SMALL,
        MEDIUM,
        LARGE
    }
    class Animal {
        #String name
        #String gender
        #int age
        #UUID id
        #Animal(String name, String gender, int age)
        +getName() String
        +setName(String name) void
        +getGender() String
        +setGender(String gender) void
        +getAge() int
        +setAge(int age) void
        +getUUID() UUID
        +setUUID(UUID id) void
        +hashCode() int
        +equals(Object obj) boolean
        +toString() String
    }
    class Dog {
        -Size size
        -String breed
        #Dog(String name, String gender, int age, Size size, String breed)
        +getSize() Size
        +setSize(Size size) void
        +getBreed() String
        +toString() String
    }
    Animal <|-- Dog
    class Boxer {
        +Boxer(String name, String gender, int age, Size size)
    }
    Dog <|-- Boxer
    class Poodle {
        +Poodle(String name, String gender, int age, Size size)
    }
    Dog <|-- Poodle
```
Your DogPark should have a maxCapacity and a currentCapacity to simulate the number of dogs in the park as well as the maximum number of dogs that are allowed in at a time. We want the Main class to be able to instatiate two DogParks one using a default value, and the other using a given value. Then we want to limit the Main class’ way of interacting with the DogPark objects to be through methods to simulate the idea of dogs entering and leaving one at a time.