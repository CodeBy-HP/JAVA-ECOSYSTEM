## Module 3: Data Storage, Variables, and Core Syntax

### 1. The Core Concept: Memory and Variables

The primary function of any backend application is to process data. When data is received (from a database, an API, or a user), the application must hold that data temporarily in memory to perform calculations or logic before sending a response.

To store data temporarily, Java uses **variables**.

* **Definition:** A variable is a named container (a reserved location in the computer's memory) used to hold a specific piece of data while the program is running.
* **The Assignment Operator (`=`):** In Java, the equals sign does not mean "equal to" in the mathematical sense. It means "assign." The JVM takes whatever value is on the right side of the `=` and stores it into the variable named on the left side.

### 2. Deep-Dive Mechanics: Strong Typing in Java

The video emphasizes that Java is a **"strongly typed"** language.

* **What this means:** In languages like Python or JavaScript, you can create a variable and put a number in it, and then later put text in that exact same variable. The language guesses what to do.
* **Java's Approach:** In Java, you must explicitly declare exactly what *type* of data a variable will hold before you can use it. Once a variable is declared as a number type, it can *never* hold text. This prevents thousands of runtime errors in enterprise applications because the compiler will immediately flag an error if you try to put the wrong data type into a box.

**The Syntax Rule:** `[Type] [Name] = [Value];`

### 3. Basic Data Types (Introduced)

The video introduces three primary types of data you will store:

* **`int` (Integer):** Used to store whole numbers, both positive and negative (e.g., `5`, `-30`, `1000`). It cannot store decimals.
* **Decimals:** If you attempt to put `6.5` into an `int` variable, the Java compiler will fail. (Note: The video briefly mentions real numbers; in Java, these are stored using the `double` or `float` data types, which will be covered later).
* **`String`:** Used to store text. Strings must always be enclosed in double quotes (e.g., `"Naveen"`).

### 4. Code Implementation: Variables and Operations

Here is the standard progression of how a backend engineer writes basic data operations in Java.

```java
public class Calculator {

    public static void main(String[] args) {
        
        // 1. Variable Declaration and Assignment
        // Type: int | Name: num1 | Assignment: 3 | Terminator: ;
        int num1 = 3;
        int num2 = 5;

        // 2. Processing (The Operation)
        // Creating a new variable to hold the result of an operation.
        // This is a cleaner practice than doing math directly inside a print statement.
        int result = num1 + num2;

        // 3. Outputting the Data
        // System.out.print() prints on the same line.
        // System.out.println() (Print-Line) prints the data and then forces a line break.
        System.out.println(result);
        
    }
}

```

**Crucial Syntax Rule: The Semicolon (`;`)**
In Java, every standard statement *must* end with a semicolon. This is how the compiler knows an instruction is complete.

* *Exception:* You do not put semicolons after structural blocks like class definitions (`class Hello {`) or method signatures (`public static void main... {`) because the curly braces `{ }` define the boundaries of those blocks.

### 5. Quick-Scannable Summary Table

| Concept | Syntax/Keyword | Definition |
| --- | --- | --- |
| **Variable** | `[Type] [Name] = [Value];` | A named storage location in memory for holding temporary data. |
| **Strong Typing** | `int`, `String` (etc.) | The strict rule that every variable must have a declared data type that cannot change. |
| **Integer** | `int` | A primitive data type used exclusively for whole numbers (positive/negative). |
| **Assignment** | `=` | The operator that assigns the value on the right to the variable on the left. |
| **Statement Terminator** | `;` | Required at the end of every operational line of code in Java. |
| **Print Line** | `System.out.println()` | Prints output to the console and moves the cursor to the next line. |


This module is critical for backend engineering. Understanding memory allocation and data types prevents database overflow errors, out-of-memory exceptions, and precision loss in financial calculations.

Here is your highly structured, textbook-style reference on Java's Primitive Data Types.

---

