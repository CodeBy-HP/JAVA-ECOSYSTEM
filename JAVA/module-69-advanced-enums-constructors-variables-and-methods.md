## Module 69: Advanced Enums (Constructors, Variables, and Methods)

### 1. The Core Concept: Enums are Classes

In Java, an `enum` is not just a list of constant strings or integers. Behind the scenes, every enum you create implicitly extends a built-in abstract class called `java.lang.Enum`.

* **The Inheritance Rule:** Because Java does not support multiple inheritance, and your enum already extends `java.lang.Enum`, you **cannot** use the `extends` keyword on an enum.
* **The Object Rule:** Every constant you define inside an enum (e.g., `MacBook`, `XPS`) is actually a `public static final` object of that enum class.

### 2. Deep-Dive Mechanics: Adding State to Enums

Because Enums are classes, they can contain almost everything a standard class can: instance variables, methods, and constructors.

#### Instance Variables & Methods

You can define private variables (like `price`) inside your enum and write standard Getter and Setter methods to access or modify those variables for each specific constant.

#### The Private Constructor

If your enum constants need data attached to them (e.g., `MacBook(2000)`), you must create a constructor to handle that data.

* **The Restriction:** Enum constructors are strictly `private`. You do not need to type the `private` keyword; the JVM enforces it automatically.
* **Why?** Because enum constants are pre-defined singleton objects. The JVM calls the constructor exactly once for each constant when the class is loaded into memory. You cannot write `new Laptop()` anywhere in your application.

#### The Default Constructor Fallback

If you define a parameterized constructor (to catch the `2000` for `MacBook(2000)`), but you leave one of your constants blank (like `Surface`), the compiler will throw an error. You must explicitly define a no-argument (default) constructor to handle any constants that don't pass a value.

### 3. Production-Grade Code: The Configured Enum

Notice how the `Laptop` enum acts as a highly structured data store. Each constant maintains its own independent state.

```java
// 1. The Enum Definition
enum Laptop {
    
    // 2. The Constants (These act as the actual objects)
    // Invokes the parameterized constructor
    MacBook(2000), 
    XPS(2200), 
    ThinkPad(1800), 
    
    // Invokes the default constructor
    Surface; 

    // 3. Instance Variable
    private int price;

    // 4. Default Constructor (Used by Surface)
    Laptop() {
        this.price = 500; // Base default price
        System.out.println("Default Constructor called for " + this.name());
    }

    // 5. Parameterized Constructor (Used by MacBook, XPS, ThinkPad)
    Laptop(int price) {
        this.price = price;
        System.out.println("Parameterized Constructor called for " + this.name());
    }

    // 6. Standard Methods
    public int getPrice() {
        return price;
    }

    public void setPrice(int price) {
        this.price = price;
    }
}

public class AdvancedEnumDemo {
    public static void main(String[] args) {
        
        // Fetching a specific enum constant and its assigned data
        Laptop myMachine = Laptop.MacBook;
        System.out.println(myMachine + " costs: $" + myMachine.getPrice()); 
        // Output: MacBook costs: $2000

        System.out.println("\n--- Complete Inventory ---");
        
        // Iterating through all constants to print their customized data
        for (Laptop lap : Laptop.values()) {
            System.out.println(lap + " : $" + lap.getPrice());
        }
    }
}

```

### 4. Quick-Scannable Summary Table

| Feature | Behavior in a Java Enum | Architectural Purpose |
| --- | --- | --- |
| **Inheritance** | Cannot `extends` another class. | Guaranteed to safely inherit from `java.lang.Enum`. |
| **Constants** | Act as pre-instantiated, `static final` objects. | Ensuring strict memory efficiency and type safety. |
| **Variables** | Each constant holds its own unique copy of the variables. | Attaching specific configuration data to a constant state. |
| **Constructors** | Strictly `private`. Called automatically upon class load. | Initializing the internal state of the constants without allowing external instantiation. |


Here are your notes for Module 70.

As you transition into using enterprise frameworks like Spring Boot or Hibernate, you will see less traditional configuration code and a heavy reliance on Annotations. This module introduces what they are and how they prevent catastrophic logical errors.

---

