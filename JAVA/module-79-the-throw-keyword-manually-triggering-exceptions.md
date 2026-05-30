## Module 79: The `throw` Keyword (Manually Triggering Exceptions)

### 1. The Core Concept: Business Logic Exceptions

Normally, the JVM automatically throws an exception when it encounters a mathematically or programmatically impossible operation (like dividing by zero).

But what if a statement is legally valid in Java, but invalid for your specific application? For example, dividing $18 / 20$ results in $0$ (due to integer division). Java doesn't see a problem with this. However, if your application's business logic dictates that a result of $0$ is considered a failure, you need a way to manually trigger the error-handling system.

You do this using the **`throw`** keyword.

### 2. Deep-Dive Mechanics: Forcing the Catch Block

When you write `throw new ArithmeticException();`, you are manually instantiating an exception object and tossing it into the execution flow.

* **Execution Halt:** The exact moment the `throw` keyword executes, the JVM immediately stops processing the `try` block and jumps straight to the corresponding `catch` block.
* **Custom Messages:** By default, exceptions have generic error messages. You can pass a custom string directly into the exception's constructor (e.g., `new ArithmeticException("Custom error message")`) to explain exactly why you forced the failure. This string can be retrieved in the catch block using the `.getMessage()` method.

### 3. Production-Grade Code: The Intentional Throw

Notice how the business logic evaluates the mathematical result. If the result is unacceptable, it forces the execution into the `catch` block, which handles the fallback logic (like providing a default value).

```java
public class ThrowKeywordDemo {
    public static void main(String[] args) {
        
        int i = 20;
        int j = 0;

        try {
            // Java completes this math without any runtime errors (18 / 20 = 0).
            j = 18 / i; 
            
            // Business Logic Check: We refuse to accept 0 as a valid answer.
            if (j == 0) {
                // Manually triggering the exception with a custom message.
                throw new ArithmeticException("Result cannot be zero. Triggering fallback.");
            }
            
            // If the throw executes, this line is completely skipped.
            System.out.println("Calculation successful: " + j);
            
        } catch (ArithmeticException e) {
            // The throw statement forces execution to land here.
            
            // e.getMessage() prints the custom string we passed into the constructor.
            System.out.println("Fallback initiated! Reason: " + e.getMessage());
            
            // Assigning a default fallback value so the application can proceed safely.
            j = 18; 
            System.out.println("Using default value: " + j);
        }
    }
}

```

### 4. Quick-Scannable Summary Table

| Keyword / Concept | Behavior | Best Backend Use Case |
| --- | --- | --- |
| **`throw`** | Manually generates an exception object and diverts execution to the `catch` block. | Enforcing business rules (e.g., rejecting an invalid user age, or intentionally failing over to a backup database). |
| **Custom Constructor** | `new Exception("Message")` injects a custom error string into the object. | Making error logs readable so developers know exactly why the system rejected the operation. |
| **Fallback Logic** | Using the `catch` block for recovery rather than just logging the error. | Switching to a backup API or returning default cached data when the primary operation fails. |


Here are your notes for Module 80.

When building advanced architectures, relying solely on Javaâ€™s built-in exceptions (like `ArithmeticException` or `NullPointerException`) is often insufficient. If an AI agent fails to connect to a specific LLM endpoint, a generic `IOException` doesn't give you enough context. You need a custom exception like `LLMConnectionException`.

This module covers how to create and trigger your own custom exception classes.

---

