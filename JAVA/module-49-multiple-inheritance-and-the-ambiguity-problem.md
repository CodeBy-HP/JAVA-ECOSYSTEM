## Module 49: Multiple Inheritance and the Ambiguity Problem

### 1. The Core Concept: The Java Restriction

We know that **Single Inheritance** (`B extends A`) and **Multi-Level Inheritance** (`C extends B extends A`) are fully supported because the hierarchy is a clean, straight line.

**Multiple Inheritance** occurs when one child class attempts to extend two or more parent classes simultaneously (e.g., `class C extends A, B`).

* Languages like C++ and Python support this feature.
* **Java absolutely rejects it for classes.** If you attempt to write a comma separated list of parents in the `extends` clause, the Java compiler will immediately throw an error.

### 2. Deep-Dive Mechanics: The Ambiguity Problem

The reason Java's architects removed this feature is to prevent a fatal logical flaw known as the **Ambiguity Problem** (often referred to in computer science as the *Diamond Problem*).

Imagine this scenario:

1. Class `A` has a method called `show()`.
2. Class `B` also has a method called `show()`.
3. Class `C` inherits from both `A` and `B`.
4. You write the code: `new C().show();`

**The Collision:** Which `show()` method is the JVM supposed to execute? The one from `A`, or the one from `B`? Because the JVM cannot definitively choose which parent's logic to prioritize, the execution would panic. To completely eliminate the possibility of this runtime confusion, Java simply banned multiple inheritance for classes altogether.

### 3. Production-Grade Code: The Compiler Wall

Here is the exact syntax that Java will reject, and the thought process behind why.

```java
class ParentA {
    public void executeTask() {
        System.out.println("Executing Task from Parent A");
    }
}

class ParentB {
    public void executeTask() {
        System.out.println("Executing Task from Parent B");
    }
}

// 1. The Forbidden Syntax
// The compiler immediately flags this line: "Syntax error on token ',', expected {"
class Child extends ParentA, ParentB {
    
    // If this were allowed, and someone called this child object...
    public void test() {
        
        // ...which executeTask() would run? 
        // This unresolvable conflict is the Ambiguity Problem.
        // executeTask(); 
    }
}

```

*Note: The instructor teases that there is an "indirect" way to achieve this behavior in modern Java. This is done using **Interfaces**, which completely bypass the Ambiguity Problem because interfaces (traditionally) only declare method names without providing the actual method logic.*

### 4. Quick-Scannable Summary Table

| Inheritance Type | Hierarchy Structure | Supported in Java Classes? |
| --- | --- | --- |
| **Single** | `Child` $\rightarrow$ `Parent` | **Yes** |
| **Multi-Level** | `Child` $\rightarrow$ `Parent` $\rightarrow$ `Grandparent` | **Yes** |
| **Multiple** | `Child` $\rightarrow$ `ParentA`, `ParentB` | **No** (Causes Ambiguity Problem) |


This module covers one of the trickiest but most essential mechanisms in object-oriented architecture: **Constructor Chaining**.

When you build complex systems, knowing exactly *what* initializes *when* prevents massive bugs. Here are your notes for Module 50, breaking down how the JVM handles object creation across inheritance hierarchies.

---

