## Module 18: The `do-while` Loop (Post-Test Iteration)

### 1. The Core Concept: Guaranteed Execution

As covered in the previous module, the standard `while` loop is a **pre-test** loop. It evaluates the boolean condition *before* running the code. If the condition is `false` on the very first check, the code block is completely ignored and executes zero times.

The **`do-while` loop** is a **post-test** loop. It flips the architecture upside down. It executes the code block first, and *then* evaluates the condition at the end.

* **The Result:** A `do-while` loop is mathematically guaranteed to execute its code block **at least once**, regardless of whether the condition is `true` or `false`.

### 2. Deep-Dive Mechanics: Syntax and Structure

To convert a `while` loop into a `do-while` loop, you move the `while (condition)` statement to the very bottom of the code block and replace the top with the `do` keyword.

**The Syntax Rule: The Trailing Semicolon**
Normally, structural blocks in Java (like `if` statements or standard `while` loops) end with a closing curly brace `}` and do not require a semicolon.
Because the `do-while` loop ends with the `while(condition)` statement rather than a brace, **you must place a semicolon `;` at the absolute end of the loop** to tell the compiler the statement is finished. Forgetting this is a very common syntax error.

### 3. Production-Grade Code: While vs. Do-While

Here is the exact difference in execution when dealing with a condition that is `false` from the very beginning, along with a real-world backend implementation.

```java
public class DoWhileDemo {
    public static void main(String[] args) {
        
        // --- 1. The Standard While Loop (Pre-Test) ---
        int i = 5;
        
        // Condition is checked FIRST. 5 is not less than 4.
        // Result: This block is completely skipped. Zero output.
        while (i <= 4) {
            System.out.println("Standard While: " + i);
            i++;
        }

        // --- 2. The Do-While Loop (Post-Test) ---
        int j = 5;
        
        // Execution happens FIRST. 
        // Result: Prints "Do-While: 5", THEN evaluates (6 <= 4) and stops.
        do {
            System.out.println("Do-While: " + j);
            j++;
        } while (j <= 4); // <-- CRITICAL: Semicolon required here.


        // --- 3. Backend Scenario: Connection Retry Logic ---
        // You want to ping a server. You must try at least once. 
        // If it fails, you keep trying until max attempts are reached.
        boolean isConnected = false;
        int attempts = 1;
        int maxAttempts = 3;

        do {
            System.out.println("Attempting to connect to database... (Attempt " + attempts + ")");
            // Simulated connection logic would go here
            
            attempts++;
            
        } while (!isConnected && attempts <= maxAttempts);
        
    }
}

```

### 4. Quick-Scannable Summary Table

| Feature | `while` Loop | `do-while` Loop |
| --- | --- | --- |
| **Test Phase** | Pre-test (Checks condition first). | Post-test (Checks condition last). |
| **Minimum Iterations** | **0** (May never run if condition is initially `false`). | **1** (Will always execute the code block at least once). |
| **Syntax Marker** | Begins with `while (condition) {`. | Begins with `do {` and ends with `} while (condition);`. |
| **Semicolon Requirement** | None required after the closing brace. | **Required** after the closing `while(condition);`. |
| **Best Used For** | Processing streams, reading files, or looping until a state changes. | Connection retries, displaying terminal menus, or forcing an initial execution. |


Here are your notes for Module 19.

In backend engineering, the `for` loop is the undisputed king of iteration. Whether you are batch-inserting records into a SQL database or parsing a JSON array from an API, the `for` loop is the tool you will reach for.

---

