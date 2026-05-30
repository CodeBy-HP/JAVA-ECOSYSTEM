## Module 80: Custom Exceptions

### 1. The Core Concept: Defining Application-Specific Errors

You can create your own exception by defining a standard Java class. However, a regular class cannot simply be "thrown" using the `throw` keyword.

To grant a standard class the superpower to act as an error, it must inherit the properties of the Java error-handling system. You do this by making your class extend either `Exception` (for Checked exceptions) or `RuntimeException` (for Unchecked exceptions).

### 2. Deep-Dive Mechanics: Wiring the Error Message

When you throw an exception and pass a custom string into it (e.g., `throw new MyException("Connection failed");`), that string needs to be stored inside the core Java `Exception` parent class so that `.getMessage()` can retrieve it later.

To wire this up correctly:

1. Create a constructor in your custom exception class that accepts a `String`.
2. Inside that constructor, use the `super(message);` keyword. This takes the string you passed in and hands it directly up the hierarchy to the parent `Exception` class to handle.

### 3. Production-Grade Code: The Custom Exception

Notice how the `CustomException` acts just like any built-in Java error, allowing for precise, application-specific error routing.

```java
// 1. Defining the Custom Exception
// Extending RuntimeException makes it an Unchecked exception.
class CustomException extends RuntimeException {
    
    // 2. The Constructor
    // Accepts the custom error message and passes it to the parent class.
    public CustomException(String message) {
        super(message); 
    }
}

public class CustomExceptionDemo {
    public static void main(String[] args) {
        
        int i = 20;
        int j = 0;

        try {
            j = 18 / i; 
            
            // 3. Triggering the Custom Exception
            if (j == 0) {
                // Instantiating and throwing our bespoke error.
                throw new CustomException("Result is zero. Unacceptable value.");
            }
            
        } catch (CustomException e) {
            // 4. Catching the Custom Exception
            // The catch block specifically listens for our custom type.
            System.out.println("Custom Error Caught: " + e.getMessage());
            
            // Fallback logic
            j = 18;
            System.out.println("Applying default fallback: " + j);
            
        } catch (Exception e) {
            System.out.println("A different, unexpected error occurred: " + e);
        }
    }
}

```

### 4. Quick-Scannable Summary Table

| Implementation Step | Syntax Requirement | Architectural Purpose |
| --- | --- | --- |
| **Inheritance** | `extends Exception` or `extends RuntimeException` | Converts a plain class into a valid, throwable Exception type. |
| **Constructor** | `public MyException(String msg)` | Allows developers to pass a detailed string explaining the failure when the exception is thrown. |
| **Super Call** | `super(msg);` | Forwards the custom string up to the underlying Java mechanism so it can be retrieved by `.getMessage()`. |


Here are your notes for Module 81.

When architecting complex multi-agent systems, the component that actually triggers an error is rarely the component that should handle it. For example, if a low-level API utility fails to connect, it shouldn't try to decide what the fallback plan isâ€”it should simply report the failure up to the main Orchestrator Agent, which has the broad context needed to handle it.

This process is known as "ducking" the exception, and it is controlled by the **`throws`** keyword.

---

