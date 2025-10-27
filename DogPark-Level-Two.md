This is a multi-part project aimed at testing your ability to read UML and understand programming principles and concepts

## UML of Dog Park
Topics: ArrayList and listIterator, Class variables, Enumeration, Inheritance, and polymorphism.

This is a four class exercise where we design and implement a Dog class that will be stored in our DogPark classes whilst keeping all of the other functionality of DogPark.

```mermaid
---
title: DogPark UML Level 2
---
classDiagram
    class DogPark {
        -String name
        -int maxCapacity
        -int currentCapacity
        +DogPark(String name)
        +DogPark(String name, int maxCapacity)
```