## Module 40: Encapsulation and Data Hiding

### 1. The Core Concept: The Privacy Shield

Think of an object like a digital capsule. Inside the capsule is the data (variables), and the shell of the capsule is made up of behaviors (methods).

**Encapsulation** is the practice of binding the data and the methods together, while strictly hiding the internal data from the outside world.

* **The Problem:** If you leave your variables publicly accessible (obj.age = -500;), any other part of the application can accidentally corrupt or maliciously alter the object's state.
* **The Industry Standard:** Going forward, every single instance variable you create in a Class should be marked as private.

### 2. Deep-Dive Mechanics: Getters and Setters

When you mark a variable as private, it becomes completely invisible to any other class. To allow the rest of your application to interact with this data safely, you must provide controlled access points.

We do this using specialized public methods known as **Getters** and **Setters**.

* **Setters (Mutators):** A method that accepts a value, optionally validates it, and then assigns it to the private variable.
* **Getters (Accessors):** A method that simply returns the current value of the private variable to whoever asked for it.

By forcing other classes to use methods instead of accessing the variables directly, you maintain total control over how your data is modified and retrieved.

### 3. Production-Grade Code: Implementing Encapsulation

```java
// 1. The Encapsulated Class
class Human {
    
    // --- Data Hiding ---
    // These variables are completely sealed off from the outside world.
    private int age;
    private String name;

    // --- Setter Methods ---
    // The only way to modify the 'age'.
    public void setAge(int a) {
        // In a real backend, you would add validation here (e.g., if a < 0, throw error)
        age = a;
    }

    public void setName(String n) {
        name = n;
    }

    // --- Getter Methods ---
    // The only way to retrieve the 'age'.
    public int getAge() {
        return age;
    }

    public String getName() {
        return name;
    }
}

// 2. The Execution
public class EncapsulationDemo {
    public static void main(String[] args) {
        
        Human user = new Human();
        
        // user.age = 30; 
        // ^ FATAL ERROR: 'age' has private access in 'Human'.

        // We successfully interact with the object through its controlled methods.
        user.setAge(30);
        user.setName("Naveen");
        
        System.out.println(user.getName() + " is " + user.getAge() + " years old.");
    }
}

```

### 4. Quick-Scannable Summary Table

| Concept | Keyword/Syntax | Backend Implication |
| --- | --- | --- |
| **Encapsulation** | OOP Pillar | Binding data and methods together to prevent external interference. |
| **Data Hiding** | private | Secures instance variables so they cannot be accessed via the dot operator (obj.name). |
| **Getter Method** | public Type getVar() | A safe read-only gateway to access private data. |
| **Setter Method** | public void setVar(Type val) | A safe write-only gateway to modify private data. |

This module covers a fundamental naming convention in Java and introduces the mechanism that makes it possible. In professional development, giving your method parameters the exact same name as your instance variables is the industry standard.

Here are your notes for Module 41.

---

