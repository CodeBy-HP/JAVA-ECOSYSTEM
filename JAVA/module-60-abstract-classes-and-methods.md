## Module 60: Abstract Classes and Methods

### 1. The Core Concept: Designing the Blueprint

Think of an interface or an abstract class as a legal contract.
If you define a general concept like a `Car`, you know every car must have an engine and must be able to `drive()`. However, you cannot write the code for `drive()` inside the `Car` class itself, because driving a Porsche involves completely different logic than driving a Tesla.

Instead of writing an empty method, you **declare** the method using the `abstract` keyword. This tells the JVM: *"I am not going to write the code for this. But any class that extends this class is legally required to write the code for it."*

### 2. Deep-Dive Mechanics: The Rules of Abstraction

#### Abstract Methods

* **Syntax:** `public abstract void drive();` (Notice the semicolon instead of curly braces).
* **The Rule:** An abstract method has no body. It only defines the method name, return type, and parameters.
* **The Catch:** If a class contains even *one* abstract method, the entire class itself must be marked as `abstract`.

#### Abstract Classes

* **Syntax:** `public abstract class Car { }`
* **The Primary Restriction:** You can **never** instantiate an abstract class. Writing `new Car()` will instantly throw a compilation error. You can only instantiate child classes (concrete classes) that inherit from the abstract class.
* **The Mix:** An abstract class is allowed to contain both abstract methods (no body) and concrete methods (with a body). For example, `Car` might leave `drive()` abstract, but provide a fully written `playMusic()` method that all cars can use.

### 3. Production-Grade Code: The Concrete Implementation

Notice how the `Car` class provides the blueprint, but `Tesla` provides the actual logic (the Concrete Class).

```java
// 1. The Abstract Blueprint
// Cannot be instantiated: 'new Car()' is illegal.
abstract class Car {
    
    // Abstract Method: No body. Must be overridden by subclasses.
    public abstract void drive();
    public abstract void refuel();

    // Concrete Method: Has a body. Inherited by all subclasses normally.
    public void playMusic() {
        System.out.println("Playing generic radio...");
    }
}

// 2. The Concrete Class
// Because Tesla extends an abstract class, it is FORCED to implement ALL abstract methods.
class Tesla extends Car {
    
    // Must provide logic for drive()
    public void drive() {
        System.out.println("Activating Autopilot sensors...");
    }

    // Must provide logic for refuel()
    public void refuel() {
        System.out.println("Connecting to Supercharger network...");
    }
}

public class AbstractDemo {
    public static void main(String[] args) {
        
        // 3. Execution via Dynamic Method Dispatch
        // Parent Reference, Child Object.
        Car myCar = new Tesla(); 
        
        myCar.drive();     // Output: Activating Autopilot sensors...
        myCar.playMusic(); // Output: Playing generic radio...
    }
}

```

### 4. The Half-Implementation Scenario

If `Tesla` implements `drive()` but forgets to implement `refuel()`, the compiler will throw an error.

If `Tesla` *cannot* implement `refuel()`, then `Tesla` itself must be marked as an `abstract class`, pushing the responsibility down to yet another subclass. A class is only considered a **Concrete Class** (meaning it can be instantiated) when *every single* abstract method in its entire inheritance chain has been given a body.

### 5. Quick-Scannable Summary Table

| Feature | Abstract Class | Concrete Class |
| --- | --- | --- |
| **Instantiable (`new`)** | **No.** Cannot create objects directly. | **Yes.** Can create objects. |
| **Method Types Allowed** | Both abstract (no body) and concrete (with body). | Strictly concrete methods only. |
| **Primary Purpose** | Defining a blueprint or contract for subclasses. | Executing actual application logic. |

Here are your notes for Module 61.

This module introduces **Inner Classes** (also known as Nested Classes). In enterprise architecture, if a specific class is only ever going to be used by one other class in the entire system, you shouldn't leave it floating around in the global package. You tightly couple it by physically placing it inside the class that needs it.

---

