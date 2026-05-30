## Module 78: The Exception Hierarchy (Checked vs. Unchecked)

### 1. The Root of the Hierarchy

Every single error and exception in Java originates from a single family tree.

* **`Object`:** The supreme parent class of everything in Java.
* **`Throwable`:** The direct child of `Object`. Any issue that can be "thrown" by the JVM or your code must be a child of this class.
* *Trivia:* Usually, Java names ending in "-able" (like `Runnable`, `Serializable`) are interfaces, but `Throwable` is an actual class.



### 2. The Two Branches of `Throwable`

`Throwable` splits the world of Java problems into two strictly distinct categories:

#### Branch A: `Error`

* **What they are:** Severe, catastrophic system failures at the JVM level.
* **Examples:** `OutOfMemoryError`, `VirtualMachineError`, or hardware-level I/O deaths.
* **The Rule:** You **cannot** and **should not** attempt to catch or handle these in your code. If the JVM runs out of physical memory, your application is dying, and a `catch` block won't save it.

#### Branch B: `Exception`

* **What they are:** Application-level issues caused by logic, bad user input, or missing resources.
* **The Rule:** These are the issues you **can** and **should** handle using `try-catch` blocks.

### 3. Checked vs. Unchecked Exceptions

The `Exception` branch further divides into two crucial categories that dictate how the compiler treats your code.

* **Unchecked Exceptions (`RuntimeException` and its children):**
* **Examples:** `ArithmeticException`, `NullPointerException`, `ArrayIndexOutOfBoundsException`.
* **Compiler Behavior:** The compiler does **not** force you to handle these. It assumes that if you write clean logic, these won't happen. Handling them is entirely your choice.


* **Checked Exceptions (All other children of `Exception`):**
* **Examples:** `SQLException` (database failure), `IOException` (file reading failure).
* **Compiler Behavior:** The compiler **forces** you to handle these. If you write code that connects to a database, the compiler knows the database might go offline. It will refuse to compile your code until you explicitly add a `try-catch` block (or a `throws` signature) to handle the potential failure.



### 4. Summary Table

| Category | Base Class | Does the Compiler Force Handling? | Example |
| --- | --- | --- | --- |
| **System Failures** | `Error` | No. (Unrecoverable) | `OutOfMemoryError` |
| **Checked Exceptions** | `Exception` (Excluding Runtime) | **Yes.** Must be handled to compile. | `SQLException`, `IOException` |
| **Unchecked Exceptions** | `RuntimeException` | No. (Optional but recommended) | `NullPointerException` |

Here are your notes for Module 79. This module covers how to manually take control of the error-handling system using the `throw` keyword.

---

