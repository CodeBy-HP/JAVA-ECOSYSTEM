## Module 70: Annotations (Metadata in Java)

### 1. The Core Concept: Communicating Intent

An **Annotation** (marked by the `@` symbol) is metadata added to your code. It does not actively change the core logic of how your application runs. Instead, it supplies supplemental instructions or context to either the Java Compiler (during compilation) or the JVM (during execution).

You use annotations to explicitly state your *intent*. If your code accidentally violates that intent, the compiler acts as a safety net and throws an error before the code ever runs.

### 2. Deep-Dive Mechanics: The `@Override` Safety Net

The most common core Java annotation is `@Override`.

**The Silent Bug Problem:**
Imagine you are trying to override a Parent class method named `showTheData()`. In your Child class, you accidentally type `showTheDate()`.

* Because the names do not match exactly, the JVM assumes you are just creating a brand new, unrelated method in the Child class.
* It compiles perfectly. No errors are thrown.
* When you execute the program, the Parent's version of the method runs instead of your new logic. This is a **Logical Bug**, which is incredibly difficult to track down in massive codebases.

**The Annotation Fix:**
If you place `@Override` directly above your method, you are officially telling the compiler: *"I intend to override a method from my parent class."* The compiler will cross-reference the Parent class. If it doesn't find a perfectly matching `showTheDate()` method to override, it instantly throws a compilation error, saving you hours of debugging.

### 3. Production-Grade Code: Preventing the Bug

```java
class A {
    public void showTheData() {
        System.out.println("Executing Parent Logic");
    }
}

class B extends A {
    
    // By adding this annotation, the compiler strictly verifies the method signature.
    @Override
    public void showTheDate() { // <- TYPO IN METHOD NAME
        System.out.println("Executing Child Logic");
    }
    
    // FATAL COMPILATION ERROR: 
    // The compiler checks class 'A' and says: "There is no showTheDate() method to override!"
    // The bug is caught instantly before the code is ever deployed.
}

public class AnnotationDemo {
    public static void main(String[] args) {
        A obj = new B();
        obj.showTheData(); 
    }
}

```

### 4. Quick-Scannable Summary Table

While `@Override` is the most common in standard Java, you will encounter others as your architecture scales. Annotations can be configured to persist only during compilation (Source level) or remain active while the program is running (Runtime level).

| Annotation | Target Level | Architectural Purpose |
| --- | --- | --- |
| **`@Override`** | Method | Forces the compiler to verify that a method is genuinely overriding a parent method. |
| **`@Deprecated`** | Class / Method | Warns other developers that this code is outdated and will likely be removed in a future update. |
| **`@SuppressWarnings`** | Method | Instructs the compiler to ignore and hide specific warnings (like unused variables) to keep logs clean. |
| **`@FunctionalInterface`** | Interface | Ensures an interface strictly contains only one abstract method (critical for modern Lambda expressions). |



Here are your notes for Module 71.

When building complex backend architecturesâ€”whether it is a FastAPI microservice or a Java-based multi-agent routing systemâ€”you will encounter interfaces used in completely different ways. Not all interfaces act as simple blueprints; some exist solely to trigger specific JVM behaviors.

This module categorizes the three distinct structural types of interfaces in Java.

---

