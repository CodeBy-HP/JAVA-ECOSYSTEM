## Module 4: Primitive Data Types & Memory Management

### 1. The Core Concept: Primitive vs. Reference Types

In Java, data types are broadly categorized into two groups: **Primitives** and **Reference Types** (like `String` or custom Objects).

**Primitive Data Types** are the most basic, built-in formats Java uses to store data. They hold their values directly in memory where the variable is stored (the Stack). They are simple, fast, and require exact memory allocation.

There are exactly **8 primitive data types** in Java, divided into four main categories:

1. **Integers:** For whole numbers.
2. **Floating-Point:** For decimal/real numbers.
3. **Characters:** For single text symbols.
4. **Booleans:** For true/false logic.

### 2. Deep-Dive Mechanics: Memory Allocation and Limits

When you declare a variable (e.g., `int num = 5;`), the JVM physically reserves a specific amount of RAM for that box. If you try to put a number larger than the box was designed to hold, the compiler will block it to prevent memory corruption.

#### Category 1: Integer Types (Whole Numbers)

Most backend code uses `int`, but understanding the other types is crucial when optimizing massive arrays or working with legacy file streams.

* **`byte` (1 byte / 8 bits):** Range is -128 to 127. Used to save memory in large arrays or when handling raw binary data.
* **`short` (2 bytes / 16 bits):** Range is -32,768 to 32,767. Rarely used in modern computing.
* **`int` (4 bytes / 32 bits):** Range is roughly -2 billion to +2 billion. **This is the default integer type.**
* **`long` (8 bytes / 64 bits):** Range is massive (up to 9 quintillion). Used for database IDs, timestamps, or large financial systems.
* *Syntax Rule:* You must append an `L` (or `l`) to the end of a long literal (e.g., `long id = 5000000000L;`).



#### Category 2: Floating-Point Types (Decimals)

Used for real numbers.

* **`float` (4 bytes / 32 bits):** Less precise. Good for saving memory in massive arrays of decimal data (like coordinates).
* *Syntax Rule:* You must append an `f` to the end of the number (e.g., `float rate = 5.5f;`).


* **`double` (8 bytes / 64 bits):** Highly precise. **This is Java's default for all decimal numbers.** If you type `5.5`, Java assumes it is a `double`.
* *Note:* Even `double` can suffer from precision loss in rounding. For highly exact enterprise calculations (like currency), engineers use a class called `BigDecimal`, not primitives.



#### Category 3: Character Type

* **`char` (2 bytes / 16 bits):** Stores a single character.
* *Java Specifics:* Unlike C or C++ (which use 1 byte for ASCII), Java uses 2 bytes because it utilizes the **Unicode** standard. This means a `char` can hold English letters, Chinese characters, or emojis.
* *Syntax Rule:* Characters must be enclosed in single quotes (`'k'`). Double quotes (`"k"`) are exclusively for Strings.



#### Category 4: Boolean Type

* **`boolean` (1 bit of information):** Can only hold the exact keywords `true` or `false`.
* *Java Specifics:* Unlike Python or C, you cannot use `1` to represent true or `0` to represent false. Java strictly enforces the words `true` and `false`.



### 3. Code Implementation: The Primitive Declarations

```java
public class PrimitiveTypes {
    public static void main(String[] args) {
        
        // --- 1. Integer Group ---
        byte bVal = 127;          // Maximum value for byte
        short sVal = 30000;       
        int iVal = 2000000000;    // Standard default
        long lVal = 5000000000L;  // Note the 'L' suffix to tell the compiler this is not an int
        
        // --- 2. Floating-Point Group ---
        // float fVal = 5.8;      <-- ERROR: Compiler reads 5.8 as a double, and a double won't fit in a float
        float fVal = 5.8f;        // Correct: 'f' explicitly casts the literal to a float
        double dVal = 5.8;        // Standard default for decimals

        // --- 3. Character ---
        char cLetter = 'A';       // Single quotes required
        char cNumber = '8';       // Still a character, not the integer 8
        
        // --- 4. Boolean ---
        boolean isActive = true;  // lowercase 'true', not True or 1
        boolean isDeleted = false;

    }
}

```

### 4. Quick-Scannable Summary Table

| Type | Category | Size in Memory | Value Range / Purpose | Default Value |
| --- | --- | --- | --- | --- |
| **`byte`** | Integer | 1 byte (8 bits) | -128 to 127 | 0 |
| **`short`** | Integer | 2 bytes (16 bits) | -32,768 to 32,767 | 0 |
| **`int`** | Integer | 4 bytes (32 bits) | ~ -2 billion to +2 billion. The default. | 0 |
| **`long`** | Integer | 8 bytes (64 bits) | ~ -9 quintillion to +9 quintillion. Requires `L` suffix. | 0L |
| **`float`** | Decimal | 4 bytes (32 bits) | Less precision. Requires `f` suffix. | 0.0f |
| **`double`** | Decimal | 8 bytes (64 bits) | High precision. The default for all decimals. | 0.0d |
| **`char`** | Text | 2 bytes (16 bits) | A single Unicode character. Requires single quotes (`'a'`). | `\u0000` |
| **`boolean`** | Logic | Varies (1 bit of info) | `true` or `false` only. | false |



Here are your notes for Module 5. I have expanded on the character arithmetic section to explain exactly *why* it works at the memory level, as this is a fundamental concept for manipulating data streams.

---

