# GoF Design Patterns Implementation

Welcome to the Gang of Four Design Patterns repository. This guide covers all 23 patterns grouped as Creational, Structural, and Behavioral, with implementations and interview answers.

## Table of Contents

### 1. Pattern Basics
- 1.1 [What is a design pattern?](#11-what-is-a-design-pattern)
- 1.2 [Creational vs Structural vs Behavioral](#12-creational-vs-structural-vs-behavioral)

### 2. Creational Patterns
- 2.1 [Singleton](#21-singleton)
- 2.2 [Factory Method vs Abstract Factory](#22-factory-method-vs-abstract-factory)
- 2.3 [Builder](#23-builder)
- 2.4 [Prototype](#24-prototype)

### 3. Structural Patterns
- 3.1 [Adapter vs Facade](#31-adapter-vs-facade)
- 3.2 [Decorator vs Proxy](#32-decorator-vs-proxy)
- 3.3 [Composite, Bridge, Flyweight](#33-composite-bridge-flyweight)

### 4. Behavioral Patterns
- 4.1 [Strategy vs State](#41-strategy-vs-state)
- 4.2 [Observer](#42-observer)
- 4.3 [Command, Chain of Responsibility, Template Method](#43-command-chain-of-responsibility-template-method)
- 4.4 [Iterator, Mediator, Memento, Visitor, Interpreter](#44-iterator-mediator-memento-visitor-interpreter)

### 5. Interview Comparisons
- 5.1 [Proxy vs Decorator vs Adapter](#51-proxy-vs-decorator-vs-adapter)
- 5.2 [Thread-safe Singleton](#52-thread-safe-singleton)

### 6. Study Tracks in This Repo
- 6.1 [Topic index](#61-topic-index)

---

## 1. Pattern Basics

### 1.1 What is a design pattern?
- A named, reusable solution to a recurring design problem.
- Patterns give a shared vocabulary. They are not libraries and should not be forced into every class.

### 1.2 Creational vs Structural vs Behavioral
- **Creational**: object creation.
- **Structural**: composition of classes and objects.
- **Behavioral**: communication and responsibility between objects.

[Back to Top](#table-of-contents)

---

## 2. Creational Patterns

### 2.1 Singleton
- Guarantees one instance and a global access point.
- Use sparingly. It is global state and complicates testing.
- See [Creational/Singleton.md](./Creational/Singleton.md).

### 2.2 Factory Method vs Abstract Factory
- **Factory Method**: subclass decides which concrete product to create.
- **Abstract Factory**: creates families of related products without naming concrete classes.
- See [Factory Method](./Creational/Factory%20Method.md) and [Abstract Factory](./Creational/Abstract%20Factory.md).

### 2.3 Builder
- Constructs a complex object step by step and keeps construction separate from representation.
- See [Creational/Builder.md](./Creational/Builder.md).

### 2.4 Prototype
- Creates new objects by cloning an existing instance.
- Decide whether the clone is shallow or deep.
- See [Creational/Prototype.md](./Creational/Prototype.md).

[Back to Top](#table-of-contents)

---

## 3. Structural Patterns

### 3.1 Adapter vs Facade
- **Adapter**: converts one interface into another expected interface.
- **Facade**: provides a simple entry point over a complex subsystem.

### 3.2 Decorator vs Proxy
- **Decorator**: adds behavior by wrapping the same interface.
- **Proxy**: controls access, lazy loading, remote calls, or protection.

### 3.3 Composite, Bridge, Flyweight
- **Composite**: tree of objects treated uniformly.
- **Bridge**: splits abstraction from implementation so both can vary.
- **Flyweight**: shares intrinsic state across many fine-grained objects.

[Back to Top](#table-of-contents)

---

## 4. Behavioral Patterns

### 4.1 Strategy vs State
- **Strategy**: client selects an interchangeable algorithm.
- **State**: object changes behavior when its internal state changes.

### 4.2 Observer
- One subject notifies many dependents when state changes.
- Watch for leaked listeners if subscribers are not unsubscribed.

### 4.3 Command, Chain of Responsibility, Template Method
- **Command**: encapsulate a request as an object for undo, queue, or log.
- **Chain of Responsibility**: pass a request along handlers until one handles it.
- **Template Method**: base class defines the skeleton; subclasses fill steps.

### 4.4 Iterator, Mediator, Memento, Visitor, Interpreter
- **Iterator**: sequential access without exposing representation.
- **Mediator**: central coordinator reduces many-to-many coupling.
- **Memento**: capture and restore state without breaking encapsulation.
- **Visitor**: add operations to a structure without changing its classes.
- **Interpreter**: represent a grammar and interpret sentences in that language.

[Back to Top](#table-of-contents)

---

## 5. Interview Comparisons

### 5.1 Proxy vs Decorator vs Adapter
- All three wrap another object.
- Adapter changes the interface. Decorator adds responsibilities. Proxy controls access.

### 5.2 Thread-safe Singleton
- Use eager initialization, `Lazy<T>`, or double-checked locking with a volatile/atomic instance.
- In modern C#, `Lazy<T>` is the usual answer.

[Back to Top](#table-of-contents)

---

## 6. Study Tracks in This Repo

### 6.1 Topic index
- [Creational](./Creational/)
- [Structural](./Structural/)
- [Behavioral](./Behavioral/)
- [Language Comparison](./Language-Comparison.md)
- [Interview Questions](./Interview-Questions.md)

[Back to Top](#table-of-contents)

---

Personal Project by Abhinav Jha
