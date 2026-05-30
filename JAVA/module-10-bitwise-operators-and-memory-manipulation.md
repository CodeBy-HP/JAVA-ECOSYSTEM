## Module 10: Bitwise Operators and Memory Manipulation

### 1. The Core Concept: CPU-Level Operations

Standard arithmetic (`+`, `-`) and logical operators (`&&`, `||`) evaluate variables as whole concepts (e.g., the number `5` or the boolean `true`).

**Bitwise Operators** ignore the whole number. Instead, they drop down to the machine level and manipulate the actual underlying binary 1s and 0s (bits) that make up that number in the JVM's memory. Because these operations map directly to the physical CPU instructions, they are the absolute fastest operations a computer can perform.

**The Real-World Analogy: The 32-Switch Breaker Panel**
Imagine an `int` variable not as a number, but as a row of 32 physical light switches (since an `int` is 32 bits). Bitwise operators are instructions to turn specific switches ON (`1`) or OFF (`0`), completely ignoring whatever standard decimal number those switches happen to represent.

### 2. Deep-Dive Mechanics: The Operators

Bitwise operators compare two numbers bit-by-bit (column by column). Let's use `a = 5` (Binary: `0101`) and `b = 3` (Binary: `0011`).

#### The Core Logic Operators

* **Bitwise AND (`&`):** Results in a `1` only if **both** corresponding bits are `1`.
* `0101 & 0011 = 0001` (Decimal: 1)
* *Backend Use:* "Masking." Used to check if a specific flag or setting is currently turned on.


* **Bitwise OR (`|`):** Results in a `1` if **at least one** corresponding bit is `1`.
* `0101 | 0011 = 0111` (Decimal: 7)
* *Backend Use:* Combining multiple configuration flags into a single variable.


* **Bitwise XOR (`^`):** Results in a `1` only if the corresponding bits are **different**.
* `0101 ^ 0011 = 0110` (Decimal: 6)
* *Backend Use:* Cryptography and hashing algorithms. Flipping states back and forth.


* **Bitwise NOT (`~`):** Flips every single bit in the number (`1` becomes `0`, `0` becomes `1`).

#### The Shift Operators

Shifting moves the entire sequence of binary bits to the left or right, adding zeros to the empty spaces.

* **Left Shift (`<<`):** Shifts bits to the left. Mathematically, this multiplies the number by 2 for every shift.
* `5 << 1` (Shifts 5 left by 1 position). Result is `10`. Extremely fast multiplication.


* **Right Shift (`>>`):** Shifts bits to the right. Mathematically, this divides the number by 2 for every shift.
* **Unsigned Right Shift (`>>>`):** Specific to Java. Shifts right but forces the new leftmost bits to be `0`, regardless of whether the original number was positive or negative. Essential for handling raw network byte streams.

### 3. Production-Grade Code: Bitmasking

In enterprise backends (like Spring Security), you often need to assign user permissions. Instead of creating four separate `boolean` variables per user (`canRead`, `canWrite`, `canExecute`, `canDelete`), senior engineers use **Bitmasking** to store all permissions inside a single integer.

```java
public class BitwisePermissions {
    
    // 1. Define permissions as powers of 2 (so each occupies exactly one unique binary bit)
    static final int READ    = 1;  // Binary: 0001
    static final int WRITE   = 2;  // Binary: 0010
    static final int EXECUTE = 4;  // Binary: 0100
    static final int DELETE  = 8;  // Binary: 1000

    public static void main(String[] args) {
        
        // 2. Setting Permissions: Use Bitwise OR (|) to combine flags
        // User gets READ and WRITE (0001 | 0010 = 0011)
        int userPermissions = READ | WRITE; 
        
        // 3. Checking Permissions: Use Bitwise AND (&) to check a specific flag
        // (0011 & 0010) results in 0010. If the result equals the flag, they have permission.
        boolean canWrite = (userPermissions & WRITE) == WRITE;
        boolean canDelete = (userPermissions & DELETE) == DELETE;
        
        System.out.println("Can user write? " + canWrite);   // Output: true
        System.out.println("Can user delete? " + canDelete); // Output: false
        
        // 4. Revoking Permissions: Use AND with NOT (& ~)
        // Flips the WRITE bit to 0, then applies it.
        userPermissions = userPermissions & ~WRITE; 
        
    }
}

```

*Why do this?* It saves massive amounts of database space and RAM. You can store 32 complex user settings in a single column in your SQL database using just one `int`.

### 4. Quick-Scannable Summary Table

| Operator | Name | Rule (Bit-by-Bit) | Primary Backend Use Case |
| --- | --- | --- | --- |
| `&` | Bitwise AND | `1` only if both are `1`. | Checking if specific flags are active. |
| `|` | Bitwise OR | `1` if either is `1`. | Combining multiple settings/flags into one variable. |
| `^` | Bitwise XOR | `1` if bits are different. | Cryptography, flipping boolean states. |
| `~` | Bitwise NOT | Inverts all bits (`1` â†” `0`). | Reversing network masks or bitmasks. |
| `<<` | Left Shift | Shifts bits left. | High-performance multiplication by $2^n$. |
| `>>` | Right Shift | Shifts bits right (keeps sign). | High-performance division by $2^n$. |
| `>>>` | Unsigned Right Shift | Shifts right (fills with `0`). | Processing raw binary data from network packets. |


Here are your notes for Module 11.

The video mentions that curly braces `{}` are optional if you only have one line of code inside an `if` statement. **I have explicitly flagged this as a critical backend anti-pattern in the code section.** In enterprise systems, omitting braces causes catastrophic maintenance bugs, so I have provided the strict industry standard you should follow.

---

