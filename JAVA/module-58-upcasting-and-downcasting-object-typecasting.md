## Module 58: Upcasting and Downcasting (Object Typecasting)

### 1. The Core Concept: Primitive vs. Object Casting

You are likely familiar with primitive typecastingâ€”forcing a larger data type into a smaller one by explicitly stating the type. For example, storing a `double` (4.5) inside an `int` requires explicit casting: `int i = (int) 4.5;`, which drops the decimal to avoid a type mismatch error.

In Object-Oriented Programming, casting applies to **Reference Variables**. When dealing with inheritance (a Parent and Child class), you can cast a reference variable up or down the inheritance tree to change how the JVM interacts with the object in Heap memory.

### 2. Deep-Dive Mechanics: Moving Through the Hierarchy

#### Upcasting (Implicit)

Upcasting is creating a Child object and assigning it to a Parent reference variable.

* **How it works:** You are moving "up" the inheritance chain. Because a Child *is a* Parent, the JVM handles this automatically.
* **The Limitation:** Even though the object in memory is a Child, the Parent reference acts as a filter. You can **only** call methods that are explicitly defined in the Parent class. Any unique methods written exclusively in the Child class are hidden and inaccessible.

#### Downcasting (Explicit)

Downcasting is taking a Parent reference (that is secretly holding a Child object) and explicitly converting it back into a Child reference.

* **How it works:** You are moving "down" the inheritance chain. Because a Parent reference *might* just be holding a Parent object, the JVM will not do this automatically. You must explicitly declare the cast.
* **The Purpose:** Downcasting removes the Parent filter, unlocking the ability to call the Child's unique, specialized methods again.

### 3. Production-Grade Code: The Casting Workflow

Notice how the actual object in Heap memory (`new B()`) never changes during this entire process. We are only changing the "lens" (the reference variable) through which we view it.

```java
class A {
    public void show1() {
        System.out.println("Executing Parent Method: show1()");
    }
}

class B extends A {
    public void show2() {
        System.out.println("Executing Child Method: show2()");
    }
}

public class CastingDemo {
    public static void main(String[] args) {
        
        // --- 1. UPCASTING ---
        // Implicitly happens: A obj = (A) new B();
        A obj = new B(); 
        
        obj.show1(); // Works perfectly.
        
        // obj.show2(); 
        // ^ FATAL ERROR: The reference type is 'A'. Class A has no idea what show2() is.


        // --- 2. DOWNCASTING ---
        // Explicitly forcing the 'A' reference back into a 'B' reference.
        B obj1 = (B) obj; 
        
        // Now that the reference matches the Child object, the unique method is unlocked!
        obj1.show2(); 
    }
}

```

### 4. Quick-Scannable Summary Table

| Concept | Action | Syntax Example | Implicit or Explicit? |
| --- | --- | --- | --- |
| **Primitive Casting** | Converting one raw data type into another. | `int i = (int) 4.5;` | **Explicit** (if losing data). |
| **Upcasting** | Assigning a Child object to a Parent reference. | `Parent p = new Child();` | **Implicit** (Handled automatically). |
| **Downcasting** | Forcing a Parent reference into a Child reference. | `Child c = (Child) p;` | **Explicit** (Must specify the class). |
| **Visibility** | What methods a reference variable can execute. | `obj.methodName();` | Dictated strictly by the Reference Type, not the object. |

Here are your notes for Module 59.

This module addresses a fundamental architectural design choice in Java: why it is not considered a "100% pure" object-oriented language, and how it bridges the gap between high-performance data and object-oriented frameworks.

---

