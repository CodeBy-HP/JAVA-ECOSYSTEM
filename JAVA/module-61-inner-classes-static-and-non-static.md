## Module 61: Inner Classes (Static and Non-Static)

### 1. The Core Concept: Extreme Encapsulation

An Inner Class is simply a class written inside the curly braces of another class.

* Just as an outer class can have variables and methods, it can also have internal classes.
* **The Backend Use Case:** Imagine you have a `DatabaseConnection` class, and you need a small `ConnectionCredential` class to bundle a username and password. If no other part of the system should ever create or touch a `ConnectionCredential`, you make it an inner class of `DatabaseConnection` to hide it from the rest of the application.

### 2. Deep-Dive Mechanics: Instantiation Rules

Because an inner class lives inside an outer class, creating an object of it requires specialized syntax.

#### The Non-Static Inner Class

By default, an inner class is non-static. This means it behaves like an instance variable or instance methodâ€”it belongs to a *specific object* of the outer class.

* **The Rule:** You cannot create an object of a non-static inner class without first creating an object of the outer class.
* **The Compilation Quirk:** When you compile this code, the JVM generates a unique `.class` file for the inner class using a dollar sign: `OuterClass$InnerClass.class`.

#### The Static Inner Class

You can mark an inner class with the `static` keyword. This detaches it from the objects of the outer class, tying it directly to the outer class blueprint itself.

* **The Rule:** You do *not* need an object of the outer class to instantiate a static inner class.
* **The Restriction:** Only *inner* classes can be marked `static`. You can never mark a top-level outer class as `static`.

### 3. Production-Grade Code: The Dual Syntax

Pay close attention to the `new` keyword placement in the `main` method below.

```java
// 1. The Outer Class
class A {
    int age = 25;

    public void show() {
        System.out.println("Executing Outer Class A");
    }

    // 2. The Non-Static Inner Class
    // Tied to an instance of A.
    class B {
        public void config() {
            System.out.println("Executing Non-Static Inner Class B");
        }
    }

    // 3. The Static Inner Class
    // Tied to the blueprint of A, not the objects.
    static class C {
        public void setup() {
            System.out.println("Executing Static Inner Class C");
        }
    }
}

public class InnerClassDemo {
    public static void main(String[] args) {
        
        // Step 1: Create the Outer Class Object
        A objA = new A();
        objA.show();

        // Step 2: Instantiating the Non-Static Inner Class
        // Syntax: OuterType.InnerType var = outerObject.new InnerType();
        A.B objB = objA.new B();
        objB.config();

        // Step 3: Instantiating the Static Inner Class
        // Syntax: OuterType.InnerType var = new OuterType.InnerType();
        A.C objC = new A.C();
        objC.setup();
    }
}

```

### 4. Quick-Scannable Summary Table

| Class Type | Allowed Modifiers | Instantiation Syntax | When to Use |
| --- | --- | --- | --- |
| **Top-Level Outer Class** | `public`, `abstract`, `final`, `default` | `Outer obj = new Outer();` | Standard architectural entities. |
| **Non-Static Inner Class** | Can also be `private` | `Outer.Inner obj = outerObj.new Inner();` | When the inner class needs to directly read/modify the variables of the outer object. |
| **Static Inner Class** | Can also be `private`, `static` | `Outer.Inner obj = new Outer.Inner();` | When the inner class is just a helper grouped inside the outer class for organization, but doesn't need to read outer variables. |

This module introduces **Anonymous Inner Classes**, a syntax structure you will see everywhere in modern Javaâ€”especially when dealing with event listeners, multi-threading, or functional programming constructs. It allows you to override behavior on the fly without cluttering your project directory with single-use files.

Here are your notes for Module 62.

---

