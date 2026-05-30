## Module 76: Handling Exceptions with Try-Catch

### 1. Normal vs. Critical Statements

When writing application logic, you must evaluate the risk level of every operation you perform. Statements in Java can be categorized into two operational types:

* **Normal Statements:** Code that is completely predictable and fully within the JVM's control. For example, assigning a static value to a variable (`int i = 9;`). This statement will not trigger a runtime crash.
* **Critical Statements:** Code that relies on dynamic inputs, external systems, or mathematical operations that could violate core rules. For example, division using a dynamic variable (`int j = 18 / i;`). If `i` is dynamically set to `0`, this statement becomes critical because it will trigger an `ArithmeticException` and crash the application.

### 2. The Mechanics of Try-Catch

To prevent a critical statement from halting the entire application, you must isolate it using a **`try-catch`** block.

* **The `try` Block:** You place your critical statements inside this block. You are instructing the JVM: *"Attempt to execute this code. If it works, continue normally. If it fails, do not crash the system."*
* **The `catch` Block:** This block acts as a safety net. It is **only** executed if an error occurs inside the `try` block. When the JVM encounters an error, it generates an Exception object and "throws" it. The `catch` block "catches" this object (usually referenced as `Exception e`) and executes fallback logic.

By catching the exception, the program absorbs the error and allows the subsequent lines of code in your application to continue executing smoothly.

### 3. Production-Grade Code

Notice how the `System.out.println("Bye")` statement executes successfully regardless of whether the division operation succeeds or fails. The application remains stable.

```java
public class TryCatchDemo {
    public static void main(String[] args) {
        
        int i = 0; // Dynamic input that could cause a failure
        int j = 0;

        // 1. The Try Block isolates the critical operation
        try {
            // If i is 0, this line throws an ArithmeticException and halts the try block.
            j = 18 / i; 
            
            System.out.println("This line is skipped if an exception occurs above.");
        } 
        
        // 2. The Catch Block intercepts the error
        catch (Exception e) {
            // Fallback logic executed instead of crashing the system
            System.out.println("Something went wrong. Handled the exception safely.");
        }

        // 3. Normal Execution Resumes
        System.out.println("Value of j: " + j);
        System.out.println("Bye. Application closed normally.");
    }
}

```

### 4. Summary Table

| Block | Execution Condition | Primary Architectural Purpose |
| --- | --- | --- |
| **`try { ... }`** | Always executes initially. | To isolate critical, risky operations away from the main application flow. |
| **`catch (Exception e) { ... }`** | Executes **only** if the `try` block fails. | To intercept the runtime error, log it, and provide fallback instructions. |
| **Post-Block Code** | Always executes. | Ensures the application remains alive and functional after an error is handled. |

Here are your notes for Module 77.

In real-world applications, a single block of code might fail for ten different reasons. For example, reading a user-uploaded file could fail because the file is missing, the file is corrupt, or the user didn't have permission. Catching all of these under one generic "Something went wrong" message leaves the user confused and makes debugging impossible.

This module shows how to write targeted safety nets for specific errors.

---

