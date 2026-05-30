## Module 57: The `Object` Class (`toString`, `equals`, and `hashCode`)

### 1. The Core Concept: The Ultimate Parent

In Java, every single class you create secretly inherits from a built-in master class called **`Object`**.

* Even if you write `class Laptop { }`, the compiler quietly changes it to `class Laptop extends Object { }`.
* Because of this, every object you instantiate automatically comes with a set of universal built-in methods. The most frequently used are `toString()`, `equals()`, and `hashCode()`.

### 2. Deep-Dive Mechanics: Method Behaviors

#### `toString()`

Whenever you try to print an object directly (e.g., `System.out.println(obj);`), Java actually calls `obj.toString()` behind the scenes.

* **The Default Behavior:** The `Object` class implementation of `toString()` returns a meaningless, hard-to-read string: `ClassName@HexadecimalHashcode`.
* **The Backend Fix:** To make logging and debugging readable, you should almost always **Override** the `toString()` method in your classes to return the actual data inside the object.

#### `equals(Object obj)`

When you use the double equals sign (`==`) to compare two objects, Java does **not** compare the data inside them. It only checks if they point to the exact same memory address in the Heap.

* If you create two laptops with the exact same model and price, `obj1 == obj2` will be **false** because they are two separate objects in memory.
* **The Default Behavior:** The `Object` class implementation of `equals()` does the exact same thing as `==`.
* **The Backend Fix:** You must **Override** the `equals()` method to instruct Java to compare the actual *values* inside the objects (e.g., "Are the prices the same? Are the models the same?").

#### `hashCode()`

A hash code is a unique mathematical integer generated to represent the object, heavily used in data structures like `HashMap`.

* **The Contract:** In Java, if two objects are considered "equal" according to your overridden `equals()` method, they **must** also return the exact same integer when `hashCode()` is called.
* **The Industry Standard:** Never write `equals()` and `hashCode()` logic manually. Every modern IDE (like VS Code, IntelliJ, or Eclipse) has an auto-generator that creates hyper-secure, mathematically sound implementations for you.

### 3. Production-Grade Code: Auto-Generated Overrides

This is what a production-ready data model looks like after you let the IDE generate the `Object` class overrides for you.

```java
class Laptop {
    String model;
    int price;

    public Laptop(String model, int price) {
        this.model = model;
        this.price = price;
    }

    // --- 1. OVERRIDING toString() ---
    // Makes System.out.println(laptop) print the actual data, not memory addresses.
    @Override
    public String toString() {
        return "Laptop [model=" + model + ", price=" + price + "]";
    }

    // --- 2. OVERRIDING equals() ---
    // Teaches the JVM how to check if two laptops have the same data.
    @Override
    public boolean equals(Object obj) {
        if (this == obj) return true;            // Are they the exact same memory address?
        if (obj == null) return false;           // Is the other object empty?
        if (getClass() != obj.getClass()) return false; // Are they even the same Class?
        
        // Cast the generic Object down to a Laptop, then compare values.
        Laptop other = (Laptop) obj;
        return price == other.price && model.equals(other.model);
    }

    // --- 3. OVERRIDING hashCode() ---
    // Uses a prime number algorithm to generate a unique ID based on the object's data.
    @Override
    public int hashCode() {
        int prime = 31;
        int result = 1;
        result = prime * result + ((model == null) ? 0 : model.hashCode());
        result = prime * result + price;
        return result;
    }
}

public class ObjectClassDemo {
    public static void main(String[] args) {
        
        Laptop l1 = new Laptop("MacBook", 1000);
        Laptop l2 = new Laptop("MacBook", 1000);
        
        System.out.println(l1.toString()); // Output: Laptop [model=MacBook, price=1000]
        
        // Output: FALSE. (They are different objects in memory).
        System.out.println("Using == operator: " + (l1 == l2)); 
        
        // Output: TRUE. (They have the same data, and our overridden equals() verified it).
        System.out.println("Using equals() method: " + l1.equals(l2)); 
    }
}

```

### 4. Quick-Scannable Summary Table

| `Object` Class Method | Default JVM Behavior | What Overriding It Achieves |
| --- | --- | --- |
| **`toString()`** | Returns `Class@MemoryAddress`. | Returns a clean, human-readable string of the object's state. |
| **`equals()`** | Compares Heap memory addresses (same as `==`). | Compares the actual data values inside the two objects. |
| **`hashCode()`** | Generates an integer based on memory address. | Generates an integer based on the data values (Required if overriding `equals`). |

Here are your notes for Module 58.

This module expands on the concept of Dynamic Method Dispatch by explaining how to manipulate reference variables to unlock hidden methods in your objects.

---

