## Module 24: Method Anatomy and Object Interaction

### 1. The Core Concept: Designing Behaviors

An Object in memory is useless if it cannot do anything. **Methods** are the functions embedded inside a Class that define what the object can do.

In a backend system, methods are how objects interact. A `Controller` object calls a method on a `Service` object, which calls a method on a `Database` object.

* A method can **accept data** (parameters) to work with.
* A method can **return data** back to whoever called it.
* A method can simply **perform an action** without returning anything.

### 2. Deep-Dive Mechanics: The Method Signature

Every method must follow a strict blueprint called the **Method Signature**. It tells the compiler exactly how the method can be used.

`[Access Modifier] [Return Type] [Method Name] ( [Parameters] ) {  Body  }`

1. **Access Modifier (`public`):** Who is allowed to trigger this behavior? `public` means any other class in the application can use it.
2. **Return Type (`String`, `int`, `void`):** A strict declaration of what type of data this method will hand back.
* If it returns a word, the type is `String`.
* If the method just performs an action and returns nothing, the type **must** be `void`.


3. **Method Name (`playMusic`):** The identifier. By standard convention, method names in Java are written in `camelCase` (start lowercase, capitalize subsequent words).
4. **Parameters (`int cost`):** The data the method requires to do its job. The caller *must* provide exactly what is requested here. If the method requires no data, leave it empty `()`.

### 3. The "Gotcha" Mechanic: The `return` Keyword

When a method declares a return type (like `String`), the compiler will throw a fatal error if every possible logical path does not end with a `return` statement.

* **The Exit Trigger:** The absolute millisecond the JVM hits a `return` statement, it immediately spits the value back to the caller and **destroys the method execution**. It will completely ignore any code written below the `return` statement. This is often used inside `if` statements to quickly exit a method when a condition is met (known as a "Guard Clause").

### 4. Production-Grade Code: Method Implementation

```java
// --- 1. The Blueprint (Vending Machine Class) ---
class VendingMachine {

    // Method 1: No Parameters, No Return (Void)
    public void displayMenu() {
        System.out.println("1. Soda ($2) | 2. Chips ($1)");
        // Note: No 'return' keyword needed because type is 'void'.
    }

    // Method 2: Requires Parameters, Returns a String
    public String purchaseItem(int moneyProvided) {
        
        // --- The Guard Clause Pattern ---
        // We check for failure first and exit immediately.
        if (moneyProvided < 2) {
            // Once the JVM hits this, it exits the method entirely. 
            // The rest of the method will NOT execute.
            return "Transaction Failed: Not enough money."; 
        }
        
        // If we reach this line, we know the money is >= 2. 
        // We don't even need an 'else' block.
        return "Dispensing Soda. Enjoy!";
    }
}

// --- 2. The Execution (Main Class) ---
public class App {
    public static void main(String[] args) {
        
        // 1. Create the Object
        VendingMachine machine = new VendingMachine();
        
        // 2. Call a Void method
        machine.displayMenu(); 
        
        // 3. Call a Return method and capture the data
        // We pass the argument '5' into the moneyProvided parameter.
        String transactionResult = machine.purchaseItem(5);
        
        System.out.println(transactionResult);
        
    }
}

```

### 5. Quick-Scannable Summary Table

| Method Component | Keyword / Concept | Backend Implication |
| --- | --- | --- |
| **Return Type** | `void` | The method performs an action but hands no data back to the caller. |
| **Return Type** | `int`, `String`, etc. | The method must mathematically/logically guarantee a `return` statement of this exact type. |
| **Parameters** | `(int cost)` | Required inputs. The caller must provide this exact data type to use the method. |
| **The `return` Keyword** | `return "Hello";` | Instantly stops the method execution and hands the data back to the caller. |


Here are your notes for Module 25.

The instructor touches on a very important optimization here: returning an expression directly (`return n1 + n2;`) instead of storing it in a temporary variable first. I have highlighted this in the code section, as this is exactly how senior engineers write clean, efficient methods.

---

