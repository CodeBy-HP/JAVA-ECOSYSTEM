## Module 63: Abstract and Anonymous Inner Classes

### 1. The Core Concept: The Instantiation Loophole

We established a strict rule in previous modules: **You cannot instantiate an abstract class.** Writing `new A();` when `A` is abstract will always cause a compilation error.

However, you *can* use an Anonymous Inner Class to bypass this restriction. By writing `new A() { ... }`, you are not actually instantiating the abstract class `A`. Instead, you are simultaneously:

1. Creating an invisible, anonymous subclass that inherits from `A`.
2. Providing the mandatory logic for the abstract methods right there inside the curly braces.
3. Instantiating an object of that new, anonymous subclass.

### 2. Deep-Dive Mechanics: Why do this?

If an abstract class (or interface) requires implementation, the traditional approach is to create a new concrete `.java` file (e.g., `Class B extends A`).

If you are only ever going to use that specific implementation *once* in the entire lifecycle of your application, creating a dedicated `Class B` wastes file space and makes the system harder to navigate. The Anonymous Inner Class allows you to fulfill the abstract contract "on the fly" exactly where you need it, and nowhere else.

### 3. Production-Grade Code: Implementing on the Fly

Notice how the IDE will force you to implement *every* abstract method defined in the parent class inside the anonymous block.

```java
// 1. The Abstract Blueprint
abstract class A {
    public abstract void show();
    public abstract void config();
}

public class AbstractAnonymousDemo {
    public static void main(String[] args) {
        
        // 2. The Anonymous Implementation
        // We appear to be instantiating 'A', but we are actually instantiating an anonymous subclass.
        A obj = new A() {
            
            // We MUST provide concrete bodies for all abstract methods here.
            @Override
            public void show() {
                System.out.println("Executing custom inline show() logic");
            }

            @Override
            public void config() {
                System.out.println("Executing custom inline config() logic");
            }
        }; // The mandatory semicolon closing the anonymous class definition.
        
        // 3. Execution
        obj.show();   // Output: Executing custom inline show() logic
        obj.config(); // Output: Executing custom inline config() logic
    }
}

```

### 4. Quick-Scannable Summary Table

| Approach | File Structure | Instantiation Syntax | When to Use |
| --- | --- | --- | --- |
| **Concrete Subclass** | Requires a separate `.java` file (e.g., `class B extends A`). | `A obj = new B();` | When the implementation will be reused by multiple parts of the application. |
| **Anonymous Inner Class** | No separate file. Logic is written inline. | `A obj = new A() { ... };` | When you need a "one-off" implementation of an abstract class or interface for a single operation. |


Here are your notes for Module 64.

In modern backend architecture, you will rarely see systems built entirely out of standard classes. Instead, the architecture is usually defined by **Interfaces**. An interface acts as a pure, 100% abstract contract that dictates exactly what a system *should* do, leaving the *how* to the concrete classes.

---

