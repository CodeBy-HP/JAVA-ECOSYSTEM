## Module 22: Creating Classes and Objects in Code

### 1. The Core Concept: Moving from Script to System

If you put all your logic (addition, database calls, API requests) inside the `public static void main` method, your code is just a script. It will become thousands of lines long and impossible to maintain.

To build a true system, you must separate your logic into independent tools (Classes) and have the main method call those tools.

### 2. Deep-Dive Mechanics: Class Creation and Memory Allocation

#### Defining the Class

When you create a class, you are writing a blueprint. The JVM does not execute this file immediately; it simply reads it to understand the rules.

* **Access Modifiers:** You must use keywords like `public` to dictate what parts of the system are allowed to see or use your class and its methods.
* **Return Types:** A method must explicitly declare what type of data it will hand back when it finishes (e.g., `int`, `String`, or `void` if it returns nothing).

#### Instantiating the Object (The `new` Keyword)

To actually use the tools inside your blueprint, you must ask the JVM to physically construct a working Object in the server's RAM.

* **The Blueprint Side:** `Calculator calc` tells the compiler, "I am making a variable named 'calc', and it will hold a Calculator object."
* **The Construction Side:** `= new Calculator();` is the actual command to the JVM. The **`new`** keyword forces the JVM to carve out physical space in the Heap Memory, build the object according to the blueprint, and return the memory address to your variable.

#### Passing Arguments

Objects are independent. The `Calculator` object has no idea that variables named `num1` and `num2` exist in the `main` method. To give the `Calculator` data, you must pass those variables as arguments through the method's parentheses `()`.

### 3. Production-Grade Code: Object Instantiation

Here is how you separate the Main entry point from the Business Logic (the Calculator class).

```java
// --- 1. The Blueprint (Business Logic Class) ---
// This class does not have a main method. It just sits and waits to be used.
class Calculator {
    
    // A Method that accepts two integers, processes them, and returns an integer.
    public int add(int n1, int n2) {
        
        int result = n1 + n2; // Processing
        
        // 'return' hands the final value back to whoever called this method
        return result; 
    }
}

// --- 2. The Entry Point (Main Class) ---
public class DemoApplication {
    public static void main(String[] args) {
        
        int num1 = 4;
        int num2 = 5;
        
        // 1. Instantiation: Commanding the JVM to build a Calculator object in RAM.
        // Type -> Variable Name -> Assignment -> The 'new' keyword -> Constructor
        Calculator calc = new Calculator();
        
        // 2. Execution: Using the object reference to call the method.
        // We pass the data (num1, num2) into the method and capture the return value.
        int finalResult = calc.add(num1, num2);
        
        System.out.println("The result is: " + finalResult);
        
    }
}

```

### 4. Quick-Scannable Summary Table

| Syntax / Concept | Definition in Backend Engineering | What it actually does |
| --- | --- | --- |
| `class Name { }` | The Blueprint. | Defines what an object will look like when built. |
| `public` | Access Modifier. | Allows the method or class to be accessed globally by other classes. |
| `return` | The Delivery Keyword. | Exits the method and passes the computed value back to the caller. |
| `new` | The Memory Allocator. | Forces the JVM to reserve RAM and build a physical object. |
| `calc.add()` | Method Invocation. | Using the `.` (dot operator) on an object variable to trigger one of its behaviors. |

