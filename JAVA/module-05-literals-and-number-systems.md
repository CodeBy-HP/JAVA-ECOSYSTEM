## Module 5: Literals and Number Systems

### 1. The Core Concept: What is a Literal?

In Java, a **variable** is the named memory container (the box). A **literal** is the actual, fixed data value that you place inside that container.

When you write `int age = 25;`, `int` is the type, `age` is the variable, and `25` is the integer literal.

Java provides specialized syntax rules for writing literals so you can represent data in different mathematical bases, scientific notations, or formats, making the code easier to write and read.

### 2. Deep-Dive Mechanics: Formats and Under-the-Hood Behavior

#### Integer Literals (Different Number Systems)

As a backend engineer, you will occasionally need to work with binary data (flags, network masks) or hexadecimal data (cryptography, memory addresses). Java allows you to assign these directly using specific prefixes:

* **Decimal (Base 10):** The standard format. No prefix. (e.g., `105`)
* **Binary (Base 2):** Prefix the literal with `0b`. (e.g., `0b101` equals 5).
* **Hexadecimal (Base 16):** Prefix the literal with `0x`. (e.g., `0x7E` equals 126).

*Readability Feature:* Java allows you to place underscores `_` anywhere inside a numeric literal to make large numbers readable, acting like commas in real life (e.g., `1_000_000`). The Java compiler strips these underscores completely during compilation; the JVM only sees `1000000`.

#### Floating-Point Literals

* **Implicit Casting:** If you assign an integer literal to a `double` variable (e.g., `double num = 56;`), Java will automatically cast (convert) it to `56.0`.
* **Scientific Notation:** You can use the letter `e` or `E` to represent "times 10 to the power of." For example, `12e10` means 12 Ã— 10Â¹â°. This is useful for extreme scientific or statistical calculations.

#### Character Literals and ASCII/Unicode Math

The video demonstrates that if you take a `char` containing `'a'` and increment it (`c++`), it becomes `'b'`.

* **Why this happens:** Under the hood, Java does not store letters. It stores the **Unicode/ASCII integer value** that represents that letter.
* The literal `'a'` is actually stored in memory as the number `97`. When you apply the increment operator (`++`, which means "add 1"), the value becomes `98`. The Unicode character for `98` is `'b'`. Therefore, characters in Java are essentially just small integers and can be used in mathematical operations.

### 3. Code Implementation: Literal Variations

```java
public class LiteralsDemo {
    public static void main(String[] args) {
        
        // --- 1. Integer Literals ---
        int standardDecimal = 255;
        int binaryValue = 0b11111111;    // The JVM reads this as 255
        int hexValue = 0xFF;             // The JVM reads this as 255
        
        // Using underscores to prevent miscounting zeros (Developer Readability)
        long bankBalance = 10_000_000_000L; 
        
        // --- 2. Floating-Point Literals ---
        double autoCasted = 56;          // Prints as 56.0
        double scientific = 12e4;        // 12 * 10^4 = 120000.0

        // --- 3. Boolean Literals ---
        boolean isComplete = true;       
        // boolean isValid = 1;          <-- ERROR: Java strictly rejects 1 or 0 for booleans.

        // --- 4. Character Literals ---
        char letter = 'a';               // Stored internally as 97
        letter++;                        // Increments the internal value to 98
        System.out.println(letter);      // Output: b

        // --- 5. String Literals ---
        // A sequence of characters enclosed in double quotes. 
        // Note: String is an Object, not a primitive, but has literal support.
        String message = "Hello World";
        
    }
}

```

### 4. Quick-Scannable Summary Table

| Literal Type | Example | Prefix / Syntax Rule | Notes |
| --- | --- | --- | --- |
| **Decimal** | `105` | None | Standard Base 10 integer. |
| **Binary** | `0b101` | `0b` prefix | Used for bitwise operations and flags. |
| **Hexadecimal** | `0x7E` | `0x` prefix | Used for memory mapping, hashing, and colors. |
| **Underscores** | `1_000_000` | Between numbers | Ignored by the compiler; strictly for human readability. |
| **Scientific** | `12e10` | `e` indicating exponent | Yields a `double` value (12 Ã— 10Â¹â°). |
| **Character** | `'a'` | Single quotes `''` | Backed by integer values (Unicode), allowing mathematical operations. |
| **String** | `"Text"` | Double quotes `""` | A collection of characters. |


Here are your notes for Module 6. I have refined the mathematical explanation for casting large numbers into small memory spaces and corrected a minor historical detail about the single-file execution command to ensure your backend knowledge is completely accurate.

---

