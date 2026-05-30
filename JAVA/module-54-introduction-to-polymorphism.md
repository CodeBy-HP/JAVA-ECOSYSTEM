## Module 54: Introduction to Polymorphism

### 1. The Core Concept: Many Forms

The word polymorphism is derived from Greek: **Poly** (many) and **Morphism** (forms or behaviors).

In object-oriented design, it refers to the ability of a single object, reference variable, or method to behave completely differently depending on the specific context in which it is used.

* *Real-World Analogy:* A person acts as an employee in an office, a customer in a store, and a parent at home. The entity is the same, but the behavior shifts entirely based on the environment.

### 2. Deep-Dive Mechanics: The Two Branches

In Java, polymorphism is split into two distinct categories based on **when** the JVM makes the decision about which behavior to execute.

#### Compile-Time Polymorphism (Early Binding)

* **The Mechanism:** Method Overloading.
* **How it works:** You have two methods with the exact same name, but different parameters (e.g., `add(int, int)` vs. `add(int, int, int)`).
* **Why it is "Compile-Time":** When you write `add(5, 10)`, the Java compiler looks at the two arguments you provided, instantly matches it to the `add(int, int)` method, and locks in that decision before the program even runs. There is zero ambiguity.

#### Run-Time Polymorphism (Late Binding)

* **The Mechanism:** Method Overriding.
* **How it works:** A Parent class and a Child class both possess a method with the exact same name and the exact same parameters (e.g., `Parent.show()` and `Child.show()`).
* **Why it is "Run-Time":** During compilation, the compiler simply verifies that a `show()` method exists. However, it cannot definitively lock in which version to execute until the program is actually running and the object is physically built in the Heap memory.

### 3. Quick-Scannable Summary Table

This mapping is one of the most fundamental concepts to memorize for backend architecture discussions.

| Phase | Polymorphism Type | OOP Mechanism | Industry Term | How the JVM Decides |
| --- | --- | --- | --- | --- |
| **During Compilation** | Compile-Time Polymorphism | Method Overloading | Early Binding / Static Binding | Based on the **parameters** passed to the method. |
| **During Execution** | Run-Time Polymorphism | Method Overriding | Late Binding / Dynamic Binding | Based on the **actual object type** created in Heap memory. |

Here are your notes for Module 55.

This is the exact mechanism that makes Run-Time Polymorphism work under the hood. In advanced backend systems, this principle allows you to write incredibly flexible, modular code where a main program doesn't even need to know exactly what specific objects it is interacting with, as long as they follow a general blueprint.

---

