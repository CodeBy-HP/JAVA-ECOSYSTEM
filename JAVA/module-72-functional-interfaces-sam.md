## Module 72: Functional Interfaces (SAM)

### 1. The Core Concept: Single Abstract Method

A **Functional Interface** is an interface that strictly contains **exactly one** abstract method.

* In industry architecture, this is commonly referred to as a **SAM Interface** (Single Abstract Method).
* **Why is this special?** Because there is only one method to implement, the Java compiler never has to guess *which* method you are trying to override. This lack of ambiguity is the foundation that allows modern Java to use Lambda Expressions (which we will cover next).

### 2. Deep-Dive Mechanics: The `@FunctionalInterface` Guardrail

Just like the `@Override` annotation prevents accidental typos, Java provides a dedicated annotation to protect your SAM interfaces.

If your intent is to create a Functional Interface, you should always place the `@FunctionalInterface` annotation above it.

* **The Safety Net:** If another developer comes along and accidentally tries to add a second abstract method to the interface, the compiler will instantly throw an error: *"Invalid '@FunctionalInterface' annotation; is not a functional interface."*
* It locks the interface design, ensuring it remains compatible with Lambda Expressions forever.

### 3. Production-Grade Code: The Setup for Java 8

Right now, the most concise way we know how to implement a Functional Interface is by using an Anonymous Inner Class. While this works perfectly, it is still considered "verbose" (wordy) by modern standards.

```java
// 1. The Safety Annotation
// Enforces the strict rule that only ONE abstract method is allowed here.
@FunctionalInterface
interface A {
    void show();
    
    // void config(); 
    // ^ FATAL ERROR: If uncommented, the @FunctionalInterface annotation will break.
}

public class FunctionalInterfaceDemo {
    public static void main(String[] args) {
        
        // 2. The Pre-Java 8 Implementation
        // Using an Anonymous Inner Class to instantiate the interface on the fly.
        A obj = new A() {
            @Override
            public void show() {
                System.out.println("Executing in show method");
            }
        }; // Semicolon required
        
        obj.show(); // Output: Executing in show method
    }
}

```

### 4. Quick-Scannable Summary Table

| Feature | Definition | Architectural Purpose |
| --- | --- | --- |
| **Functional Interface** | An interface with exactly ONE abstract method. | Forms the baseline contract required to write modern, functional-style Java. |
| **`@FunctionalInterface`** | Annotation that enforces the one-method rule. | Prevents other developers from accidentally breaking the interface by adding more methods. |
| **Verbosity** | Writing code that is overly detailed or long (like Anonymous Inner Classes). | The exact problem that Java 8 sought to fix by introducing Lambda Expressions. |

Here are your notes for Module 73.

This module covers one of the most significant upgrades in Java's history: **Lambda Expressions** (introduced in Java 8). If you are building modern backend applications or working with data streams, mastering this syntax is mandatory. It eliminates "boilerplate" codeâ€”repetitive, wordy syntax that clutters your logic.

---

