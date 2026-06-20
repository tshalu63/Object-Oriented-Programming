# 🚀 Object-Oriented Programming (OOPs) Complete Notes

> Beginner-Friendly • Interview Preparation • Revision Notes

---

# 📚 Table of Contents

* Introduction to OOPs
* Need of OOPs
* OOP Languages
* Programming Paradigms
* Structured Programming
* Features of OOPs
* Advantages of OOPs
* Why OOPs is Popular
* Class
* Object
* Class vs Object
* Memory Allocation in Class and Object
* Encapsulation
* Polymorphism

---

# 1️⃣ Introduction to OOPs

## What is OOPs?

OOPs stands for **Object-Oriented Programming System**.

It is a programming paradigm that uses **objects** to design and develop software applications.

An object represents a real-world entity that contains:

### Properties (Data)

* Name
* Color
* Age
* Speed

### Behaviors (Methods)

* Start()
* Stop()
* Display()
* Calculate()

### Key Points

* Based on classes and objects.
* Represents real-world entities.
* Makes code reusable.
* Improves maintainability.
* Provides security and flexibility.

---

## Real-World Example

### Car

#### Properties

* Brand
* Color
* Speed
* Model

#### Behaviors

* Start()
* Stop()
* Accelerate()
* Brake()

Here:

* Car Blueprint = Class
* Actual Car = Object

---

# 2️⃣ Need of OOPs

As software applications became larger, procedural programming faced several problems.

### Problems in Traditional Programming

* Code duplication
* Difficult maintenance
* Poor security
* Difficult debugging
* Complex code management

OOPs was introduced to solve these issues.

---

## Why Do We Need OOPs?

### 1. Better Code Organization

Large applications can be divided into classes and objects.

### 2. Code Reusability

Existing code can be reused using inheritance.

### 3. Data Security

Data can be protected using encapsulation.

### 4. Easy Maintenance

Changes can be made easily without affecting the entire project.

### 5. Easy Testing and Debugging

Errors can be identified and fixed more efficiently.

### 6. Real-World Mapping

Software entities can be modeled like real-world objects.

---

## Benefits of OOPs

* Reusability
* Security
* Scalability
* Maintainability
* Flexibility
* Modularity
* Reduced Complexity

---

# 3️⃣ Major OOP Programming Languages

The following programming languages support Object-Oriented Programming.

## Java

### Features

* Platform Independent
* Secure
* Robust
* Portable

### Applications

* Enterprise Applications
* Android Development
* Web Applications

---

## C++

### Features

* High Performance
* Supports OOP and Procedural Programming
* Fast Execution

### Applications

* Game Development
* Operating Systems
* Embedded Systems

---

## Python

### Features

* Easy Syntax
* Readable Code
* Rapid Development

### Applications

* AI
* Machine Learning
* Data Science
* Web Development

---

## JavaScript

### Features

* Object-Based Language
* Dynamic Typing

### Applications

* Frontend Development
* Backend Development (Node.js)

---

## PHP

### Features

* Server-Side Language
* Supports OOP Concepts

### Applications

* Dynamic Websites
* Web Applications

---

# 4️⃣ Programming Paradigms

## What is a Programming Paradigm?

A Programming Paradigm is a style or method of programming.

It defines how programmers write and organize code.

---

## Types of Programming Paradigms

### 1. Imperative Programming Paradigm

### Definition

Focuses on:

**HOW to solve a problem**

Programmers write step-by-step instructions.

---

### Characteristics

* Uses statements
* Uses variables
* Uses loops
* Uses conditions

---

### Types of Imperative Programming

#### A. Procedural Programming

Program is divided into functions and procedures.

##### Examples

* C
* Pascal

##### Advantages

* Easy for small projects
* Simple structure

##### Disadvantages

* Difficult maintenance
* Less reusable

---

#### B. Object-Oriented Programming

Program is divided into classes and objects.

##### Examples

* Java
* C++
* Python

##### Advantages

* Reusability
* Security
* Better maintenance

---

#### C. Parallel Programming

Multiple tasks run simultaneously.

##### Advantages

* Faster execution
* Better CPU utilization

##### Applications

* Scientific Computing
* Data Processing

---

### 2. Declarative Programming Paradigm

### Definition

Focuses on:

**WHAT to solve**

The programmer specifies the desired result rather than detailed steps.

---

### Types of Declarative Programming

#### A. Functional Programming

Program is built using functions.

##### Examples

* Haskell
* Lisp

##### Advantages

* Easier testing
* Fewer side effects

---

#### B. Logical Programming

Program is based on rules and facts.

##### Example

* Prolog

##### Applications

* Artificial Intelligence
* Expert Systems

---

#### C. Database Programming

Used to manage and retrieve data.

##### Example

* SQL

##### Advantages

* Efficient Data Handling
* Data Management

---

# 5️⃣ Structured Programming

## Definition

Structured Programming is a programming approach where code is organized into well-defined blocks.

The control flow follows a structured pattern.

---

## Main Structures

### 1. Sequence

Statements execute one after another.

```java
int a = 10;
int b = 20;
System.out.println(a + b);
```

### 2. Selection

Used for decision making.

Examples:

```java
if
if-else
switch
```

### 3. Iteration

Used for repeating statements.

Examples:

```java
for
while
do-while
```

---

## Advantages of Structured Programming

* Better readability
* Easier debugging
* Easier maintenance
* Better organization

---

## Relation with OOPs

OOP languages still use structured programming concepts internally.

Examples:

* if-else
* switch
* loops
* methods

---

# 6️⃣ Main Features of OOPs

The four pillars of OOPs are:

## 1. Encapsulation

Binding data and methods together into a single unit.

---

## 2. Inheritance

Acquiring properties and behaviors from another class.

---

## 3. Polymorphism

One entity behaving in multiple forms.

---

## 4. Abstraction

Hiding implementation details and showing only essential information.

---

# 7️⃣ Advantages of OOPs

## Code Reusability

Inheritance allows reuse of existing code.

---

## Better Security

Encapsulation protects data from unauthorized access.

---

## Modularity

Programs can be divided into independent modules.

---

## Easy Maintenance

Code can be modified easily.

---

## Scalability

Applications can grow without major redesign.

---

## Flexibility

Polymorphism provides dynamic behavior.

---

## Reduced Redundancy

Duplicate code is minimized.

---

## Real-World Modeling

Objects closely resemble real-world entities.

---

# 8️⃣ Why is OOPs So Popular?

OOPs is widely used because it simplifies software development.

### Reasons

#### Better Organization

Classes keep code structured.

#### Reusability

Inheritance avoids rewriting code.

#### Security

Encapsulation protects sensitive data.

#### Simplicity

Abstraction hides complexity.

#### Flexibility

Polymorphism provides multiple implementations.

#### Maintainability

Large systems become easier to manage.

---

# 9️⃣ Class

## Definition

A Class is a blueprint or template used to create objects.

It defines:

* Data Members (Variables)
* Member Functions (Methods)

---

## Example

```java
class Student {

    String name;
    int age;

    void display() {
        System.out.println(name);
    }
}
```

---

## Characteristics of a Class

### Blueprint

Defines structure of objects.

### Logical Entity

Exists only as a definition.

### Reusable

Many objects can be created from one class.

### User Defined Data Type

Classes create custom data types.

---

## Real-Life Example

Blueprint → House

Class → Blueprint

Object → Actual House

---

# 🔟 Object

## Definition

An Object is an instance of a class.

It contains actual values and occupies memory.

---

## Example

```java
Student s1 = new Student();
```

Here:

* Student = Class
* s1 = Object

---

## Characteristics of an Object

### State

Represents data.

Example:

```java
name = "Shalu"
```

### Behavior

Represents actions.

Example:

```java
display()
```

### Identity

Uniquely identifies an object.

---

# 1️⃣1️⃣ Class vs Object

| Class                | Object                    |
| -------------------- | ------------------------- |
| Blueprint            | Instance                  |
| Logical Entity       | Physical Entity           |
| No Memory Allocation | Occupies Memory           |
| Defines Structure    | Contains Actual Data      |
| Created Once         | Multiple Objects Possible |

---

## Example

```java
class Car {

}
```

Objects:

```java
Car c1 = new Car();
Car c2 = new Car();
```

---

# 1️⃣2️⃣ Memory Allocation in Class and Object

## Does Class Occupy Memory?

No.

A class only defines the structure.

It does not allocate memory for data.

---

## Does Object Occupy Memory?

Yes.

Memory is allocated when an object is created.

```java
Student s1 = new Student();
```

---

## Important Interview Question

### How much memory does a class occupy?

Answer:

A class itself does not occupy memory.

Memory is allocated only when objects are created.

---

# 1️⃣3️⃣ Encapsulation

## Definition

Encapsulation is the process of binding data and methods together into a single unit.

It also hides unnecessary details from users.

---

## Simple Meaning

Wrap data and methods together just like a capsule contains medicine.

Users can only access what is necessary.

---

## Two Views of Encapsulation

### 1. Data Hiding

Restricting direct access to variables.

Example:

```java
private int salary;
```

---

### 2. Data Binding

Combining variables and methods inside one class.

---

## Why Encapsulation?

* Data Security
* Data Protection
* Controlled Access
* Better Maintainability

---

## Example

```java
class Student {

    private String name;

    public void setName(String name){
        this.name = name;
    }

    public String getName(){
        return name;
    }
}
```

---

## Advantages of Encapsulation

* Protects data
* Prevents accidental changes
* Improves maintainability
* Supports data hiding
* Increases security

---

# 1️⃣4️⃣ Polymorphism

## Definition

The word Polymorphism comes from:

* Poly = Many
* Morph = Forms

Meaning:

**One entity can take multiple forms.**

---

## Real-World Example

A person can be:

* Student
* Employee
* Teacher

Same person, different roles.

---

## Polymorphism in Programming

One method can behave differently in different situations.

---

## Types of Polymorphism

### 1. Compile-Time Polymorphism

Also known as:

* Static Polymorphism
* Early Binding

Achieved using:

* Method Overloading
* Operator Overloading (C++)

---

### 2. Runtime Polymorphism

Also known as:

* Dynamic Polymorphism
* Late Binding

Achieved using:

* Method Overriding

---

## Compile-Time vs Runtime Polymorphism

| Compile-Time       | Runtime           |
| ------------------ | ----------------- |
| Static Binding     | Dynamic Binding   |
| Faster             | Slightly Slower   |
| Method Overloading | Method Overriding |
| Compiler Decides   | JVM Decides       |
| Compile Time       | Execution Time    |

---

## Interview Quick Revision

### What is OOPs?

Programming based on classes and objects.

### What are the four pillars of OOPs?

* Encapsulation
* Inheritance
* Polymorphism
* Abstraction

### What is a Class?

Blueprint of objects.

### What is an Object?

Instance of a class.

### What is Encapsulation?

Binding data and methods together.

### What is Polymorphism?

One entity behaving in multiple forms.
