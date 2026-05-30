## Module 81: Ducking Exceptions with the `throws` Keyword

### 1. The Core Concept: Passing the Buck

When you write a critical statement that might throw an exception, you have two choices:

1. **Handle it locally:** Wrap the statement in a `try-catch` block right then and there.
2. **Duck it:** Use the `throws` keyword in the method signature to declare that this method refuses to handle the error. Instead, it "throws" the responsibility to whichever method called it.

### 2. Deep-Dive Mechanics: Checked Exceptions

The `throws` keyword is most commonly used with **Checked Exceptions** (like `IOException` or `ClassNotFoundException`).

* **The Compiler's Demand:** If you type `Class.forName("Calc");`, the compiler knows this might fail and demands that you handle it.
* **The Signature Fix:** If you don't want to write a `try-catch` block inside that specific method, you must append `throws ClassNotFoundException` to the method signature. The compiler is now satisfied because it knows the error won't be ignoredâ€”it will just be handled somewhere else.
* **The Chain Reaction:** Now, the method that *called* your method will receive the compiler error. That calling method must now either use a `try-catch` block, or use `throws` to pass the buck even further up the chain.

### 3. The Golden Rule of `main()`

You can technically keep ducking an exception all the way up to the `main()` method. You can even add `throws` to the `main()` method's signature.

**Never do this in production.**

* Who calls `main()`? The JVM.
* If `main()` throws an exception to the JVM, the JVM's default fallback logic is simply to crash the entire application and dump the stack trace.
* **The Rule:** The buck stops at `main()`. Somewhere before the application exits, a real `try-catch` block must be implemented to prevent a crash.

### 4. Production-Grade Code: The Calling Chain

Notice how `methodD` triggers the error but takes zero responsibility for it. The `main` method (acting as the orchestrator) ultimately catches and resolves the issue.

```java
class A {
    
    // 1. The Method Signature
    // By adding "throws", this method explicitly refuses to handle the error.
    public void methodD() throws ClassNotFoundException {
        
        // This is a checked exception. The compiler demands handling.
        // It looks for a class named "Calc" which doesn't exist.
        Class.forName("Calc"); 
    }
}

public class ThrowsDemo {
    public static void main(String[] args) {
        
        A obj = new A();

        // 2. The Orchestrator handles the error.
        // Because methodD() ducks the error, the caller (main) is forced to catch it.
        try {
            
            obj.methodD();
            
        } catch (ClassNotFoundException e) {
            
            System.out.println("Handled in Main: Could not locate the class.");
            
            // e.printStackTrace(); 
            // ^ Pro-Tip: Use this during debugging to see the exact chain of methods 
            // that lead to the error, rather than just printing a single string.
        }
    }
}

```

### 5. Quick-Scannable Summary Table

| Choice | Implementation | Architectural Purpose |
| --- | --- | --- |
| **Handle It** | `try-catch` block inside the method. | Use when the specific method has enough context to fix the problem locally. |
| **Duck It** | `throws ExceptionType` in the method signature. | Use in low-level utilities to force the higher-level caller to manage the failure. |
| **The Rule** | Never throw from `main()`. | Ensures the application remains stable and doesn't crash to the JVM level. |

Here are your notes for Module 82.

Throughout the course, we have hardcoded inputs (`int i = 5;`). Now, we are looking at how to accept live, dynamic input from a user typing on their keyboard.

This module covers the evolution of input handling in Java, from reading raw byte streams to the much more modern and user-friendly `Scanner` class.

---

