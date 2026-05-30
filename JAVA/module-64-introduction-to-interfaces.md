## Module 64: Introduction to Interfaces

### 1. The Core Concept: The Pure Blueprint

In the previous modules, we learned that an Abstract Class can contain a mix of both abstract methods (no body) and concrete methods (with a body).

If you design an Abstract Class where *every single method* is abstract, Java provides a cleaner, more dedicated structure for this: the **Interface**. An interface is not a class; it is a strict blueprint that provides directions, much like a map telling you the route, but forcing you to actually walk the path yourself.

### 2. Deep-Dive Mechanics: Implicit Modifiers

Because interfaces are designed to be strict, universal blueprints, Java automatically injects specific modifiers into your code, even if you don't type them.

#### 1. The Methods (`public abstract`)

* When you write `void show();` inside an interface, the Java compiler automatically converts it to `public abstract void show();`.
* **The Rule:** You cannot define a method body inside a standard interface method. You can only declare the signature.

#### 2. The Implementation (`implements`)

* You cannot use the `extends` keyword to connect a class to an interface. You must use the **`implements`** keyword.
* **The Contract:** Just like with abstract classes, the implementing class (e.g., `Class B`) is legally required to provide the code for *all* the methods declared in the interface. If it fails to do so, `Class B` must also be marked as `abstract`.

#### 3. The Variables (`public static final`)

* You can declare variables inside an interface, but you **must** initialize them immediately (e.g., `int age = 44;`).
* The compiler automatically makes every variable `public static final`.
* **Why?** Because you cannot instantiate an interface, it has no Heap memory of its own to store instance variables. Therefore, the variables must belong to the interface itself (`static`), and to prevent arbitrary modification, they are locked as constants (`final`).

### 3. Production-Grade Code: The Interface Contract

Notice how we use the Interface name to access the static variable, and the polymorphic reference to execute the object's methods.

```java
// 1. The Interface (The Blueprint)
interface A {
    
    // Implicitly: public static final int age = 44;
    // Implicitly: public static final String area = "Mumbai";
    int age = 44;
    String area = "Mumbai";

    // Implicitly: public abstract void show();
    // Implicitly: public abstract void config();
    void show();
    void config();
}

// 2. The Concrete Class (The Implementation)
class B implements A {
    
    // We MUST use the 'public' modifier here because we are overriding 
    // a method that is implicitly 'public' in the interface.
    @Override
    public void show() {
        System.out.println("Executing in B: show()");
    }

    @Override
    public void config() {
        System.out.println("Executing in B: config()");
    }
}

public class InterfaceDemo {
    public static void main(String[] args) {
        
        // 3. Accessing Interface Variables
        // Accessed directly via the Interface name because they are static.
        System.out.println("Area Location: " + A.area); 
        
        // A.area = "Hyderabad"; 
        // ^ FATAL ERROR: Cannot assign a value to a final variable.

        // 4. Execution via Polymorphism
        // Reference of the Interface, Object of the Implementing Class.
        A obj = new B();
        
        obj.show();   // Output: Executing in B: show()
        obj.config(); // Output: Executing in B: config()
    }
}

```

### 4. Quick-Scannable Summary Table

| Feature | Abstract Class | Interface |
| --- | --- | --- |
| **Connection Keyword** | `extends` | `implements` |
| **Method Modifiers** | Can be anything (`public`, `protected`, etc.). | Implicitly `public abstract`. |
| **Variable Modifiers** | Can be anything. Can be left uninitialized. | Implicitly `public static final`. Must be initialized. |
| **Instantiable?** | No (`new AbstractClass()` is invalid). | No (`new Interface()` is invalid). |

In advanced multi-agent systems, this is arguably the most important architectural concept you will use. Interfaces are the exact mechanism that allows you to seamlessly swap an OpenAI model for an AzureOpenAI model without rewriting your core RAG logic. The core agent depends on a general `LLMProvider` interface, rather than being hardcoded to a specific API.

Here are your notes for Module 65, focusing on how interfaces solve the problem of rigid architecture.

---

