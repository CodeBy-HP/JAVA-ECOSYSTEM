## Module 77: Multiple Catch Blocks

### 1. The Core Concept: Targeted Exception Handling

A single `try` block can contain multiple critical statements, and each statement could throw a completely different type of Exception.

To handle this gracefully, you can attach multiple `catch` blocks to a single `try` block. The JVM will check them sequentially, looking for the first `catch` block that specifically matches the exact error that occurred.

### 2. Deep-Dive Mechanics: Common Exceptions

In this module, we encountered three incredibly common runtime exceptions:

1. **`ArithmeticException`:** Triggered by invalid math operations (e.g., dividing by zero).
2. **`ArrayIndexOutOfBoundsException`:** Triggered when you try to access an index that does not exist in an array (e.g., trying to read `nums[5]` in an array that only goes up to `nums[4]`).
3. **`NullPointerException` (NPE):** Arguably the most common bug in Java. Triggered when you try to call a method on a variable that currently holds a `null` value instead of a real object.

### 3. The Catch Hierarchy Rule

The `Exception` class is the master parent blueprint for almost all runtime errors. `ArithmeticException` and `NullPointerException` are child classes of `Exception`.

* **The Rule:** If you use multiple catch blocks, you **must** order them from the most specific (the children) to the most general (the parent).
* **Why?** Because of polymorphism, a general `catch(Exception e)` block is capable of catching *any* error. If you put it at the very top, it will immediately swallow every error that occurs, and the JVM will never even look at the specific catch blocks below it. The Java compiler recognizes this dead code and will throw an "Unreachable Code" error.

### 4. Production-Grade Code: The Safety Net Sequence

Notice how the `try` block executes sequentially. The moment the *first* error occurs, the JVM abandons the rest of the `try` block and jumps straight to the corresponding `catch` block.

```java
public class MultiCatchDemo {
    public static void main(String[] args) {
        
        int i = 2; // Change to 0 to trigger ArithmeticException
        int j = 0;
        int[] nums = new int[5];
        String str = null; // Used to trigger NullPointerException

        try {
            // Statement 1: Might throw ArithmeticException
            j = 18 / i; 
            
            // Statement 2: Might throw ArrayIndexOutOfBoundsException
            System.out.println(nums[5]); 
            
            // Statement 3: Might throw NullPointerException
            System.out.println(str.length()); 
            
        } 
        // 1. Specific Catch: Division Errors
        catch (ArithmeticException e) {
            System.out.println("Error: Cannot divide by zero.");
        } 
        // 2. Specific Catch: Array Errors
        catch (ArrayIndexOutOfBoundsException e) {
            System.out.println("Error: Attempted to access an invalid array index.");
        } 
        // 3. The Generic Fallback (Must be placed LAST)
        catch (Exception e) {
            System.out.println("An unknown error occurred: " + e);
        }

        System.out.println("Application resumes normal execution.");
    }
}

```

### 5. Quick-Scannable Summary Table

| Block Arrangement | Result | Best Practice |
| --- | --- | --- |
| **Specific `catch` first, generic `catch` last.** | Compiles correctly. Specific errors get customized responses; unknown errors hit the fallback. | **Yes.** This is the industry standard for robust error handling. |
| **Generic `catch(Exception e)` placed first.** | **Compilation Error.** The specific catch blocks below become "Unreachable Code." | **No.** Never place the parent exception at the top of a multi-catch chain. |

Here are your notes for Module 78.

This module maps out the entire Java Exception Hierarchy. Understanding this structure is critical because it dictates exactly which errors the compiler forces you to handle and which ones it ignores.

---

