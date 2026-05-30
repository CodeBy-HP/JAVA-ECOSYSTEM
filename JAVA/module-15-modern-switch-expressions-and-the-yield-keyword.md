## Module 15: Modern Switch Expressions and the `yield` Keyword

### 1. The Core Concept: Statements vs. Expressions

To understand this upgrade, you must understand the difference between a Statement and an Expression in backend development.

* **Statement (The Old Way):** An instruction that *does an action*. The classic switch is a statement. It routes the flow of logic to execute commands (like printing to the console), but it does not mathematically evaluate to a final value.
* **Expression (The Modern Way):** A piece of code that *evaluates to a single value*. A modern switch can act as a giant equation, calculating and returning a single piece of data directly into a variable.

**The Real-World Analogy: The Vending Machine**
The old switch statement was like a traffic cop directing cars: "If Monday, drive down this road." The new switch *expression* is like a vending machine: you pass in "Monday", and the entire machine evaluates that input and instantly spits out a specific object (like the string "8:00 AM") directly into your hands.

### 2. Deep-Dive Mechanics: Arrow Syntax and `yield`

#### The Arrow Syntax (`->`)

As teased in the last module, using the arrow `->` instead of the colon `:` fundamentally changes how the JVM handles the switch block.

* **No Fall-Through:** It strictly executes only the matched line. You never write `break`.
* **Comma-Separated Cases:** You can stack multiple matching conditions onto a single line easily (e.g., `case "Saturday", "Sunday" ->`).

#### The `yield` Keyword

When a switch is used as an expression (to return a value), it needs a way to hand that value back to the variable.

* If you use the arrow syntax (`->`), the JVM automatically yields the value on the right side of the arrow.
* If your logic requires multiple lines of code before you can figure out what to return, you must use a code block `{ }` inside the case. To exit that code block and hand the value back to the switch, you use the **`yield`** keyword. Think of `yield` as the `return` keyword, but exclusively for switch blocks.

### 3. Production-Grade Code: Switch Expressions

Notice the semicolon `;` at the very end of the switch block. Because the entire switch is now acting as a single variable assignment, it must end with a statement terminator.

```java
public class ModernSwitchDemo {
    public static void main(String[] args) {
        
        String day = "Monday";
        
        // --- 1. The Modern Switch Expression (Arrow Syntax) ---
        // The entire switch block evaluates to a single String, 
        // which is immediately stored in the 'alarmTime' variable.
        String alarmTime = switch (day) {
            case "Saturday", "Sunday" -> "6:00 AM"; // Auto-yields this string
            case "Monday" -> "8:00 AM";
            default -> "7:00 AM";
        }; // <-- CRITICAL: Semicolon required here because this is a variable assignment.
        
        System.out.println("Alarm set for: " + alarmTime);
        
        
        // --- 2. Using 'yield' for Complex Logic ---
        // Sometimes you need to run calculations before you know what to return.
        String status = "Pending";
        
        int statusCode = switch (status) {
            case "Approved" -> 200;
            case "Pending" -> {
                // We open a block because we need to do multiple things
                System.out.println("Checking database for pending status...");
                // We use 'yield' to shoot the final value back to 'statusCode'
                yield 202; 
            }
            default -> {
                System.out.println("Unknown status detected.");
                yield 500;
            }
        };
        
    }
}

```

### 4. Quick-Scannable Summary Table

| Syntax / Keyword | When to Use | Execution Behavior |
| --- | --- | --- |
| `case X :` (Colon) | Old-school statements. | Executes logic. Suffers from fall-through. Requires `break`. |
| `case X ->` (Arrow) | Modern routing & expressions. | Executes exactly one line/block. No fall-through. |
| `yield` | Inside a `{ }` block of a switch expression. | Acts like `return`. Spits a value out of the switch and into a variable. |
| `switch() { };` | When assigning to a variable. | Requires a semicolon at the very end to terminate the assignment. |

