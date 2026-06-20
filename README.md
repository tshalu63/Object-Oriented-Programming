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


# 1️⃣5️⃣ Compile-Time Polymorphism (Static Polymorphism)

## Definition

Compile-Time Polymorphism is the type of polymorphism where the method to be executed is decided by the compiler during compilation.

It is also known as:

* Static Polymorphism
* Early Binding
* Compile-Time Binding

---

## How is it Achieved?

### Method Overloading

Multiple methods having:

* Same name
* Different parameters

---

## Example

```java
class Calculator {

    int add(int a, int b){
        return a + b;
    }

    int add(int a, int b, int c){
        return a + b + c;
    }

    double add(double a, double b){
        return a + b;
    }
}
```

---

## Characteristics

* Decision made at compile time
* Faster execution
* Achieved using method overloading
* Improves code readability

---

## Advantages

* Faster than runtime polymorphism
* Easy implementation
* Better performance
* Increased flexibility

---

# 1️⃣6️⃣ Runtime Polymorphism (Dynamic Polymorphism)

## Definition

Runtime Polymorphism is the type of polymorphism where the method to be executed is decided during program execution.

It is also known as:

* Dynamic Polymorphism
* Late Binding
* Dynamic Binding

---

## How is it Achieved?

### Method Overriding

A child class provides its own implementation of a method already present in the parent class.

---

## Example

```java
class Animal {

    void sound(){
        System.out.println("Animal Sound");
    }
}

class Dog extends Animal {

    @Override
    void sound(){
        System.out.println("Dog Barks");
    }
}

public class Main {

    public static void main(String[] args){

        Animal a = new Dog();

        a.sound();
    }
}
```

### Output

```text
Dog Barks
```

---

## Characteristics

* Decision made during execution
* Achieved using method overriding
* Provides flexibility
* Supports dynamic behavior

---

## Advantages

* Dynamic method execution
* Better extensibility
* Supports loose coupling
* Flexible design

---

# 1️⃣7️⃣ How Does C++ Support Polymorphism?

C++ supports both compile-time and runtime polymorphism.

---

## Compile-Time Polymorphism in C++

Achieved through:

### Function Overloading

```cpp
int add(int a, int b);
int add(int a, int b, int c);
```

### Operator Overloading

```cpp
operator+
operator-
operator*
```

### Templates

```cpp
template<typename T>
```

---

## Runtime Polymorphism in C++

Achieved through:

### Virtual Functions

```cpp
virtual void display();
```

Virtual functions allow method calls to be resolved during runtime.

---

## Benefits

* Dynamic behavior
* Code flexibility
* Better reusability

---

# 1️⃣8️⃣ Inheritance

## Definition

Inheritance is the process by which one class acquires properties and behaviors of another class.

The class that inherits is called the Child Class.

The class whose properties are inherited is called the Parent Class.

---

## Real-Life Example

A child inherits:

* Name
* Properties
* Characteristics

from parents.

Similarly, classes inherit properties from other classes.

---

## Example

```java
class Vehicle {

    void run(){
        System.out.println("Vehicle Running");
    }
}

class Car extends Vehicle {

}
```

---

## Object Creation

```java
Car c = new Car();

c.run();
```

### Output

```text
Vehicle Running
```

---

## Advantages of Inheritance

### Code Reusability

Existing code can be reused.

### Easy Maintenance

Changes need to be made only once.

### Reduced Redundancy

Duplicate code is avoided.

### Better Organization

Related classes stay connected.

---

# 1️⃣9️⃣ Types of Inheritance

---

## 1. Single Inheritance

One child inherits from one parent.

```text
A
|
B
```

### Example

```java
class A {

}

class B extends A {

}
```

---

## 2. Multilevel Inheritance

Inheritance chain is formed.

```text
A
|
B
|
C
```

### Example

```java
class A {

}

class B extends A {

}

class C extends B {

}
```

---

## 3. Hierarchical Inheritance

Multiple child classes inherit from one parent.

```text
      A
     / \
    B   C
```

### Example

```java
class A {

}

class B extends A {

}

class C extends A {

}
```

---

## 4. Multiple Inheritance

One child inherits from multiple parents.

```text
A   B
 \ /
  C
```

### Note

Java does not support multiple inheritance through classes.

Java supports it using interfaces.

---

## 5. Hybrid Inheritance

Combination of two or more inheritance types.

Example:

* Hierarchical + Multiple
* Single + Multiple

---

# 2️⃣0️⃣ Limitations of Inheritance

Although inheritance is powerful, it has some drawbacks.

---

## Tight Coupling

Parent and child classes become dependent.

---

## Complex Structure

Deep inheritance hierarchy becomes difficult to understand.

---

## Maintenance Issues

Changes in parent class may affect child classes.

---

## Increased Processing Time

Multiple inheritance levels require extra navigation.

---

# 2️⃣1️⃣ Superclass

## Definition

Superclass is the class whose properties are inherited by another class.

It is also called:

* Parent Class
* Base Class

---

## Example

```java
class Vehicle {

}
```

Vehicle is the Superclass.

---

## Characteristics

* Provides common functionality
* Acts as a base for child classes
* Promotes code reuse

---

# 2️⃣2️⃣ Subclass

## Definition

Subclass is the class that inherits from another class.

It is also called:

* Child Class
* Derived Class

---

## Example

```java
class Car extends Vehicle {

}
```

Car is the Subclass.

---

## Characteristics

* Inherits parent properties
* Can add new functionality
* Can override methods

---

# 2️⃣3️⃣ Abstraction

## Definition

Abstraction is the process of hiding implementation details and showing only essential information to users.

Users focus on:

### What the system does

not

### How the system works internally

---

## Real-Life Examples

### ATM Machine

You know:

* Withdraw money
* Check balance

You don't know:

* Internal banking process

---

### Car

You know:

* Start
* Stop
* Drive

You don't know:

* Internal engine mechanism

---

### Mobile Phone

You know:

* Call
* Message
* Browse

You don't know:

* Internal hardware processing

---

## Advantages of Abstraction

### Reduces Complexity

Only important information is visible.

### Better Security

Implementation details remain hidden.

### Easier Maintenance

Internal changes do not affect users.

### Improved Flexibility

Implementation can change without affecting usage.

---

## How is Abstraction Achieved?

### Abstract Class

### Interface

Both help hide implementation details.

---

# 2️⃣4️⃣ Abstract Class

## Definition

An Abstract Class is a class that contains one or more abstract methods.

An abstract method has:

* Declaration
* No implementation

---

## Syntax

```java
abstract class Animal {

    abstract void sound();
}
```

---

## Characteristics

* Cannot create objects
* Can contain abstract methods
* Can contain normal methods
* Can contain constructors

---

## Example

```java
abstract class Animal {

    abstract void sound();
}

class Dog extends Animal {

    void sound(){
        System.out.println("Bark");
    }
}
```

---

## Advantages

* Supports abstraction
* Code reusability
* Better structure
* Partial implementation possible

---

# 2️⃣5️⃣ How Abstraction is Different from Encapsulation?

| Abstraction                             | Encapsulation                   |
| --------------------------------------- | ------------------------------- |
| Hides implementation                    | Hides data                      |
| Focuses on what                         | Focuses on how                  |
| Achieved using abstract class/interface | Achieved using access modifiers |
| Reduces complexity                      | Provides security               |

---

## Interview Quick Revision

### What is Compile-Time Polymorphism?

Method execution decided during compilation.

### What is Runtime Polymorphism?

Method execution decided during runtime.

### What is Inheritance?

Acquiring properties from another class.

### What is Superclass?

Parent class.

### What is Subclass?

Child class.

### What is Abstraction?

Hiding implementation details.

### What are the ways to achieve abstraction?

* Abstract Class
* Interface

### Can we create an object of an abstract class?

No.

### Does Java support Multiple Inheritance?

Not through classes.

Yes, through interfaces.


# 2️⃣6️⃣ Constructor

## Definition

A Constructor is a special method that is automatically called when an object is created.

Its main purpose is:

* Initialize object data
* Allocate memory
* Set default values

---

## Characteristics of Constructor

### Same Name as Class

Constructor name must be exactly the same as the class name.

### No Return Type

Constructors do not have any return type.

### Automatically Invoked

Called automatically when an object is created.

### Used for Initialization

Used to initialize variables and resources.

---

## Example

```java
class Student {

    Student() {
        System.out.println("Constructor Called");
    }
}

public class Main {

    public static void main(String[] args) {

        Student s1 = new Student();
    }
}
```

### Output

```text
Constructor Called
```

---

# 2️⃣7️⃣ Types of Constructors

There are mainly three types of constructors.

* Default Constructor
* Parameterized Constructor
* Copy Constructor

---

## 1. Default Constructor

### Definition

A constructor that takes no arguments.

---

### Example

```java
class Student {

    Student() {
        System.out.println("Default Constructor");
    }
}
```

### Output

```text
Default Constructor
```

---

### Advantages

* Easy initialization
* Automatically assigns default values
* Useful for simple objects

---

## 2. Parameterized Constructor

### Definition

A constructor that accepts parameters.

Used to initialize objects with specific values.

---

### Example

```java
class Student {

    String name;

    Student(String name) {
        this.name = name;
    }

    void display() {
        System.out.println(name);
    }
}
```

---

### Object Creation

```java
Student s1 = new Student("Shalu");
```

---

### Advantages

* Flexible initialization
* User-defined values
* Better control

---

## 3. Copy Constructor (C++)

### Definition

A constructor that creates a new object by copying values of another object.

---

### Example

```cpp
class Student {

    int age;

public:

    Student(int a) {
        age = a;
    }

    Student(Student &s) {
        age = s.age;
    }
};
```

---

### Advantages

* Object cloning
* Easy duplication
* Reduces repeated initialization

---

# 2️⃣8️⃣ Copy Constructor

## Definition

A Copy Constructor initializes one object using another object of the same class.

---

## Why Use Copy Constructor?

* Duplicate objects
* Clone data
* Efficient object creation

---

## Example

```cpp
class Demo {

public:

    int x;

    Demo(int a) {
        x = a;
    }

    Demo(Demo &obj) {
        x = obj.x;
    }
};
```

---

## Benefits

* Saves time
* Reuses object data
* Easy object copying

---

# 2️⃣9️⃣ Destructor

## Definition

A Destructor is a special method that automatically destroys objects and releases memory.

It performs cleanup operations before an object is removed.

---

## Characteristics

### Same Name as Class

Uses (~) symbol before class name.

### No Return Type

Destructor does not return anything.

### Automatically Called

Invoked automatically when object goes out of scope.

### Releases Resources

Frees memory and resources.

---

## Syntax

```cpp
~Student() {

}
```

---

## Example

```cpp
class Student {

public:

    ~Student() {
        cout << "Object Destroyed";
    }
};
```

---

## Advantages

* Prevents memory leaks
* Resource cleanup
* Better memory management

---

# 3️⃣0️⃣ Class vs Structure

## Definition of Structure

Structure is a user-defined data type used to group variables.

---

## Structure Example

```cpp
struct Student {

    int age;
    char name[20];
};
```

---

## Difference Between Class and Structure

| Class                     | Structure                    |
| ------------------------- | ---------------------------- |
| Supports OOP Concepts     | Limited OOP Support          |
| Used for Complex Programs | Used for Simple Data Storage |
| Supports Abstraction      | No Complete Abstraction      |
| Supports Encapsulation    | Limited Encapsulation        |
| More Secure               | Less Secure                  |

---

## Interview Point

Class is preferred in Object-Oriented Programming because it supports:

* Encapsulation
* Inheritance
* Polymorphism
* Abstraction

---

# 3️⃣1️⃣ Interface

## Definition

An Interface is a blueprint of a class.

It contains method declarations but not their implementation.

---

## Why Use Interface?

Interfaces define rules that classes must follow.

---

## Characteristics

### Contains Method Declarations

Only method signatures are provided.

### Supports Abstraction

Implementation remains hidden.

### Supports Multiple Inheritance

Java allows multiple inheritance through interfaces.

### Cannot Create Objects

Interfaces cannot be instantiated.

---

## Example

```java
interface Animal {

    void sound();
}
```

---

## Implementation

```java
class Dog implements Animal {

    public void sound() {
        System.out.println("Bark");
    }
}
```

---

## Advantages

* Loose Coupling
* Better Design
* Supports Multiple Inheritance
* Improves Flexibility

---

# 3️⃣2️⃣ Abstract Class vs Interface

| Abstract Class               | Interface                               |
| ---------------------------- | --------------------------------------- |
| Uses abstract keyword        | Uses interface keyword                  |
| Can contain normal methods   | Traditionally contains abstract methods |
| Supports partial abstraction | Supports full abstraction               |
| Uses extends                 | Uses implements                         |
| Can have constructors        | Cannot have constructors                |
| Single inheritance           | Multiple inheritance                    |

---

## Example of Abstract Class

```java
abstract class Animal {

    abstract void sound();

    void sleep() {
        System.out.println("Sleeping");
    }
}
```

---

## Example of Interface

```java
interface Animal {

    void sound();
}
```

---

# 3️⃣3️⃣ Access Modifiers (Access Specifiers)

## Definition

Access Modifiers control the visibility and accessibility of classes, variables, methods, and constructors.

---

## Types of Access Modifiers

### 1. Public

Accessible from anywhere.

```java
public class Student {

}
```

---

### 2. Private

Accessible only inside the same class.

```java
private int salary;
```

---

### 3. Protected

Accessible within package and subclasses.

```java
protected int age;
```

---

### 4. Default

Accessible only within the same package.

```java
int marks;
```

---

## Access Modifier Table

| Modifier  | Same Class | Same Package | Child Class | Other Package |
| --------- | ---------- | ------------ | ----------- | ------------- |
| Private   | ✅          | ❌            | ❌           | ❌             |
| Default   | ✅          | ✅            | ❌           | ❌             |
| Protected | ✅          | ✅            | ✅           | ❌             |
| Public    | ✅          | ✅            | ✅           | ✅             |

---

# 3️⃣4️⃣ Exception

## Definition

An Exception is an unexpected event that occurs during program execution and interrupts the normal flow of a program.

---

## Common Examples

### Arithmetic Exception

```java
10 / 0
```

---

### Array Index Out Of Bounds

```java
arr[100]
```

---

### Null Pointer Exception

```java
String s = null;
s.length();
```

---

### File Not Found Exception

Attempting to access a file that does not exist.

---

## Why Exceptions Occur?

* Invalid input
* Logical errors
* Missing resources
* Invalid operations

---

# 3️⃣5️⃣ Exception Handling

## Definition

Exception Handling is the process of handling runtime errors so that the program does not terminate abnormally.

---

## Benefits

* Prevents program crash
* Improves reliability
* Provides meaningful error messages
* Ensures smooth execution

---

## Keywords Used

```java
try
catch
finally
throw
throws
```

---

## Example

```java
try {

    int result = 10 / 0;

}
catch(Exception e) {

    System.out.println(e);
}
```

---

## Flow of Exception Handling

```text
Exception Occurs
       ↓
     try
       ↓
    catch
       ↓
   finally
```

---

## Advantages

* Better user experience
* Stable applications
* Easier debugging

---
# 3️⃣6️⃣ Garbage Collection

## Definition

Garbage Collection (GC) is the process of automatically removing unused objects from memory.

It helps free memory occupied by objects that are no longer required.

---

## Why Garbage Collection is Needed?

During program execution, many objects are created.

Some objects become unused after execution.

If these objects are not removed:

* Memory gets wasted
* Performance decreases
* Application may crash

Garbage Collection solves this problem.

---

## How Garbage Collection Works?

### Step 1

Object is created.

```java id="8kpqls"
Student s1 = new Student();
```

### Step 2

Object becomes unreachable.

```java id="pvb7m4"
s1 = null;
```

### Step 3

Garbage Collector removes the object.

---

## Advantages

### Automatic Memory Management

Programmer does not need to free memory manually.

### Prevents Memory Leaks

Unused memory is released automatically.

### Improves Performance

More free memory becomes available.

### Reduces Errors

Less chance of memory-related bugs.

---

## Important Interview Question

### Can we force Garbage Collection?

No.

We can only request it.

```java id="e6lm3w"
System.gc();
```

JVM decides whether to run GC or not.

---

# 3️⃣7️⃣ Can We Run a Java Application Without OOPs?

## Answer

No.

Java is fundamentally based on Object-Oriented Programming.

Every Java program is written inside classes.

---

## Example

```java id="4r6pfk"
class Main {

    public static void main(String[] args) {

    }
}
```

Without a class, Java code cannot execute.

---

## Interview Point

### Java

* Purely Class-Based Language
* Strongly OOP-Oriented

### C++

Can support:

* OOP Programming
* Procedural Programming

---

# 3️⃣8️⃣ OOPs Interview Questions (Theory)

---

## What is OOPs?

Object-Oriented Programming is a programming paradigm that uses classes and objects to design software.

---

## What are the Four Pillars of OOPs?

* Encapsulation
* Inheritance
* Polymorphism
* Abstraction

---

## What is a Class?

A blueprint used to create objects.

---

## What is an Object?

An instance of a class.

---

## What is Encapsulation?

Binding data and methods together into a single unit.

---

## What is Data Hiding?

Restricting direct access to variables using access modifiers.

---

## What is Inheritance?

Acquiring properties and methods from another class.

---

## What is Polymorphism?

One entity behaving in multiple forms.

---

## What is Abstraction?

Hiding implementation details and showing only essential information.

---

## What is a Constructor?

A special method used to initialize objects.

---

## What is a Destructor?

A special method used to destroy objects and release memory.

---

## What is Method Overloading?

Multiple methods having:

* Same Name
* Different Parameters

---

## What is Method Overriding?

A child class providing a new implementation of a parent method.

---

## What is Interface?

A blueprint that contains method declarations.

---

## What is an Abstract Class?

A class containing abstract methods.

---

## Difference Between Interface and Abstract Class?

| Interface            | Abstract Class      |
| -------------------- | ------------------- |
| Full abstraction     | Partial abstraction |
| Implements           | Extends             |
| No constructor       | Constructor allowed |
| Multiple inheritance | Single inheritance  |

---

## What is Runtime Polymorphism?

Method execution decided during runtime.

---

## What is Compile-Time Polymorphism?

Method execution decided during compilation.

---

## What is a Superclass?

Parent class.

---

## What is a Subclass?

Child class.

---

## What is Garbage Collection?

Automatic removal of unused objects from memory.

---

## What is Exception?

An unexpected runtime event that interrupts program execution.

---

## What is Exception Handling?

A mechanism to handle runtime errors.

---

# 3️⃣9️⃣ OOPs Coding Questions

## Question 1

### Multiple Inheritance Constructor Call Order

```cpp id="v4zlyv"
class BaseClass1 {

public:

    BaseClass1() {

        cout << "BaseClass1 constructor called";
    }
};

class BaseClass2 {

public:

    BaseClass2() {

        cout << "BaseClass2 constructor called";
    }
};

class DerivedClass :
public BaseClass1,
public BaseClass2 {

public:

    DerivedClass() {

        cout << "DerivedClass constructor called";
    }
};
```

---

### Output

```text id="hqbx72"
BaseClass1 constructor called
BaseClass2 constructor called
DerivedClass constructor called
```

---

### Reason

Base class constructors are called first.

Execution follows inheritance order from left to right.

Then child constructor executes.

---

# 4️⃣0️⃣ Output Based Question

## Static Block Execution

```java id="j62i39"
class Scaler {

    static {

        System.out.println("a");
    }

    static int i = 100;
}

public class Main {

    static {

        System.out.println("b");
    }

    public static void main(String[] args) {

        System.out.println("c");

        System.out.println(Scaler.i);
    }
}
```

---

### Output

```text id="m1xcnc"
b
c
a
100
```

---

### Reason

1. Main class static block executes first.
2. Main method starts.
3. Scaler class loads.
4. Scaler static block executes.
5. Value of i is printed.

---

# 4️⃣1️⃣ Output Based Question

## Conversion Constructor Example

```cpp id="4ql65c"
class ClassA {

public:

    ClassA(int ii = 0) : i(ii) {}

    void show() {

        cout << "i = " << i;
    }

private:

    int i;
};

class ClassB {

public:

    ClassB(int xx) : x(xx) {}

    operator ClassA() const {

        return ClassA(x);
    }

private:

    int x;
};
```

---

### Output

```text id="yn1xqz"
i = 10
i = 20
```

---

### Reason

ClassA contains a conversion constructor.

ClassB contains a conversion operator.

Therefore both statements execute successfully.

---

# 4️⃣2️⃣ Output Based Question

## Main Method Overloading

```java id="7z2f4v"
public class Demo {

    public static void main(String[] args) {

        System.out.println("Main1");
    }

    public static void main(String args) {

        System.out.println("Main2");
    }
}
```

---

### Output

```text id="h5zlkc"
Main1
```

---

### Reason

JVM recognizes only:

```java id="isw7ei"
public static void main(String[] args)
```

Other overloaded versions are ignored.

---

# 4️⃣3️⃣ Output Based Question

## Diamond Problem Memory Example

```cpp id="cf1svr"
class BaseClass {

    int arr[10];
};

class DerivedBaseClass1 : public BaseClass {

};

class DerivedBaseClass2 : public BaseClass {

};

class DerivedClass :
public DerivedBaseClass1,
public DerivedBaseClass2 {

};
```

---

### Output

```text id="o8m9tw"
80
```

(Assuming int size = 4 bytes)

---

### Reason

BaseClass contains:

```text id="2y2ik7"
10 × 4 = 40 bytes
```

DerivedClass inherits BaseClass twice.

```text id="gmwacn"
40 + 40 = 80 bytes
```

This creates duplicate memory usage.

Virtual Base Class can solve this problem.

---

# 🎯 OOPs Quick Revision Sheet

## Four Pillars

* Encapsulation
* Inheritance
* Polymorphism
* Abstraction

---

## Types of Polymorphism

### Compile-Time

* Method Overloading
* Operator Overloading

### Runtime

* Method Overriding

---

## Types of Inheritance

* Single
* Multilevel
* Hierarchical
* Multiple
* Hybrid

---

## Constructor Types

* Default Constructor
* Parameterized Constructor
* Copy Constructor

---

## Access Modifiers

* Public
* Private
* Protected
* Default

---

## Exception Keywords

```java id="0n8hgh"
try
catch
finally
throw
throws
```

---

## Abstraction Achieved By

* Abstract Class
* Interface

---

## Memory Management

* Garbage Collection
* Destructor (C++)
* JVM Memory Cleanup

---

# ✅ OOPs Complete

After finishing these notes, you should be comfortable with:

* OOP Theory
* Interview Questions
* Viva Questions
* Placement Preparation
* Coding Round Concepts
* Output-Based Questions
* Java OOP Fundamentals
* C++ OOP Fundamentals
