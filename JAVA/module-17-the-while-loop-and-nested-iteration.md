## Module 17: The `while` Loop and Nested Iteration

### 1. The Core Concept: State-Controlled Repetition

The `while` loop is the most fundamental looping structure in Java. It is a **"pre-test" loop**. Before it executes a single line of code inside its block, it evaluates a boolean condition.

* If the condition is `true`, it runs the code block.
* If the condition is `false` on the very first try, it completely skips the block and moves on.

Because it relies purely on a boolean condition rather than a built-in counter, the `while` loop is perfect for scenarios where you don't know exactly how many times the loop needs to run (e.g., `while (database.hasMoreRows())`).

### 2. Deep-Dive Mechanics: Loop Anatomy & Scope

To create a safe count-controlled `while` loop, you must manually manage the three loop phases.

1. **Initialization (`int i = 1;`):** Must be declared *outside* and *before* the loop.
2. **Condition (`while (i <= 4)`):** Evaluated before every single iteration.
3. **Update (`i++;`):** Must happen *inside* the loop. **If you forget this, you create an infinite loop.**

#### Variable Scope in a While Loop

Because the initialization variable (`i`) is declared *outside* the `while` block, it survives after the loop terminates.

* When the condition `i <= 4` finally fails, `i` has a value of `5`.
* If you print `i` outside the loop, it will print `5`.

### 3. Deep-Dive Mechanics: Nested Loops

A nested loop is simply a loop inside another loop.

* **The Outer Loop** controls the main repetition (e.g., Days of the week).
* **The Inner Loop** executes completely from start to finish for *every single iteration* of the Outer Loop (e.g., Hours of the day).

**The Re-Initialization Rule:**
When nesting `while` loops, the inner loop's counter (e.g., `int j = 1;`) must be initialized *inside* the outer loop. This ensures that every time the outer loop runs, the inner loop's counter resets back to 1.

### 4. Code Implementation: While and Nested While

```java
public class WhileLoopDemo {
    public static void main(String[] args) {
        
        // --- 1. Standard While Loop ---
        int i = 1; // 1. Initialization
        
        while (i <= 4) { // 2. Condition Check
            System.out.println("Hi " + i);
            
            i++; // 3. State Update (Crucial)
        }
        
        // After the loop ends, 'i' holds the value that broke the condition (5).
        System.out.println("Loop finished. Final value of i: " + i);
        
        System.out.println("-------------------------");
        
        // --- 2. Nested While Loop ---
        int week = 1;
        
        while (week <= 2) { // Outer loop runs 2 times
            System.out.println("Week: " + week);
            
            // Inner loop counter MUST reset here, inside the outer loop
            int day = 1; 
            
            while (day <= 3) { // Inner loop runs 3 times PER week
                System.out.println("  Day: " + day);
                day++;
            }
            
            week++;
        }
        // Total prints for "Day" = 2 weeks * 3 days = 6 times.
        
    }
}

```

### 5. Quick-Scannable Summary Table

| Phase | Purpose in a While Loop | Code Example | Consequence if Missing |
| --- | --- | --- | --- |
| **Initialization** | Sets the starting state. | `int i = 1;` | Compilation error (variable undefined). |
| **Condition** | The boolean gatekeeper. | `while (i <= 4)` | Compilation error (syntax). |
| **Execution** | The logic being repeated. | `System.out.println(i);` | Loop runs silently without doing work. |
| **State Update** | Modifies the state towards `false`. | `i++;` | **Infinite Loop!** (System crash). |


Here are your notes for Module 18.

The `do-while` loop is rarely used for standard data processing, but it is an absolute necessity in backend engineering for **retry mechanisms**â€”situations where you must attempt an action (like connecting to a database or making an API call) at least once before checking if it succeeded or if you need to try again.

---

