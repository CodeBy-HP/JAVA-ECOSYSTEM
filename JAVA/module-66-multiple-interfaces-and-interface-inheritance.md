## Module 66: Multiple Interfaces and Interface Inheritance

### 1. The Core Concept: Multiple Inheritance Reimagined

We established earlier that Java strictly forbids Multiple Inheritance for classes (the Ambiguity/Diamond Problem).

However, Java **does** allow a class to implement multiple interfaces simultaneously.

* **Syntax:** `class B implements A, X { }`
* **Why is this safe?** Because interfaces only *declare* methods without providing bodies, there is no confusion about which logic the JVM should execute. The concrete class (`B`) provides a single, unified implementation for the methods mandated by both interfaces.

### 2. Deep-Dive Mechanics: Interfaces Extending Interfaces

Interfaces can actually inherit from other interfaces. This allows you to build layered contracts.

* If `interface Y extends X`, any class that implements `Y` is legally forced to provide the code for the methods declared in both `Y` and `X`.

**The Keyword Matrix:**
This exact mapping is crucial for backend development and frequently trips developers up:

* **Class $\rightarrow$ Class:** `extends`
* **Class $\rightarrow$ Interface:** `implements`
* **Interface $\rightarrow$ Interface:** `extends`

### 3. Deep-Dive Mechanics: Reference Visibility Limits

When a class implements multiple interfaces, the reference variable you choose dictates exactly which methods you are allowed to call.

* If `Class B` implements both `Interface A` (which has `show()`) and `Interface X` (which has `run()`).
* If you create the object using an `A` reference: `A obj = new B();`, the JVM puts blinders on. You can **only** call `obj.show()`.
* If you try to call `obj.run()`, the compiler will throw an error because the `A` reference has no idea what `run()` is, even though the `B` object in memory fully supports it.

### 4. Production-Grade Code: The Multi-Contract Architecture

```java
// 1. First Interface
interface A {
    void show();
    void config();
}

// 2. Second Interface
interface X {
    void run();
}

// 3. Interface Inheritance (Y inherits X's run method)
interface Y extends X {
    void walk();
}

// 4. The Concrete Class implementing multiple interfaces
class B implements A, X {
    
    // Fulfilling Interface A's contract
    @Override
    public void show() {
        System.out.println("Executing in B: show()");
    }

    @Override
    public void config() {
        System.out.println("Executing in B: config()");
    }

    // Fulfilling Interface X's contract
    @Override
    public void run() {
        System.out.println("Executing in B: run()");
    }
}

public class MultiInterfaceDemo {
    public static void main(String[] args) {
        
        // 5. Visibility Restrictions
        
        // Creating the object using Interface A as the reference
        A objA = new B();
        objA.show();   // Works perfectly
        objA.config(); // Works perfectly
        // objA.run(); // FATAL ERROR: Interface A does not contain run()
        
        // To use run(), you must use a reference that knows about it.
        X objX = new B();
        objX.run();    // Works perfectly
        // objX.show(); // FATAL ERROR: Interface X does not contain show()
    }
}

```

### 5. Quick-Scannable Summary Table

| Relationship | Valid Keyword | Can it be multiple? |
| --- | --- | --- |
| **Class to Class** | `extends` | **No** (Single inheritance only). |
| **Class to Interface** | `implements` | **Yes** (`implements A, X, Y`). |
| **Interface to Interface** | `extends` | **Yes** (Interfaces can extend multiple interfaces). |


In advanced architectures like multi-agent systems, managing the execution state of different agents can quickly become messy and error-prone if you rely on raw strings (e.g., `"running"`) or integers (e.g., `1` for success, `0` for failed). A simple typo in a string can crash a deployment.

To solve this, Java provides the **`enum`** (enumeration)â€”a specialized structure designed exclusively to handle grouped, named constants.

Here are your notes for Module 67.

---

