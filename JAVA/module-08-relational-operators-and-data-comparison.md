## Module 8: Relational Operators and Data Comparison

### 1. The Core Concept: Making Decisions with Data

To make a system dynamic, the code must be able to evaluate data and make decisions (e.g., "Is this user's age greater than 18?", "Does the account balance equal zero?").

Java uses **Relational Operators** to compare two values.

* **The Golden Rule:** The result of *any* relational operation is always a **`boolean`**. It will only ever evaluate to exactly `true` or `false`.

### 2. Deep-Dive Mechanics: The Operators

Java provides six standard operators to compare primitive data types (`int`, `double`, `float`, `char`, `byte`, `short`, `long`).

* **`<` (Less Than):** True if the left value is strictly smaller than the right.
* **`>` (Greater Than):** True if the left value is strictly larger than the right.
* **`<=` (Less Than or Equal To):** True if the left value is smaller than OR exactly the same as the right.
* **`>=` (Greater Than or Equal To):** True if the left value is larger than OR exactly the same as the right.

#### The Equality vs. Assignment Trap

* **`=` (Single Equals):** The **Assignment Operator**. It takes the value on the right and stores it in the variable on the left. It does *not* compare anything.
* **`==` (Double Equals):** The **Equality Operator**. It compares the left side and the right side to see if they hold the exact same value.

#### The Negation Operator (`!`)

In Java, the exclamation point (`!`) means **NOT**.

* **`!=` (Not Equal To):** True if the left value and right value are *different*. If they are the same, it returns `false`.

### 3. Code Implementation: Evaluating Conditions

```java
public class RelationalDemo {
    public static void main(String[] args) {
        
        // --- 1. Integer Comparisons ---
        int x = 6;
        int y = 5;
        
        // The JVM evaluates (6 < 5), which is false, and stores 'false' in the result variable.
        boolean isLess = x < y;         
        System.out.println(isLess);     // Output: false
        
        boolean isGreaterOrEq = x >= y; 
        System.out.println(isGreaterOrEq); // Output: true

        // --- 2. Floating-Point Comparisons ---
        double price = 9.99;
        double budget = 9.99;
        
        boolean canAfford = price <= budget;
        System.out.println(canAfford);  // Output: true
        
        // --- 3. Equality vs Not Equal ---
        int a = 10;
        int b = 10;
        
        boolean isSame = (a == b);      // true
        boolean isDifferent = (a != b); // false
        
        // --- 4. BACKEND ENGINEERING RULE: String Equality ---
        // Never use '==' to compare Strings in Java. 
        // '==' checks if primitives share a value, but for Objects (like Strings), 
        // it checks if they share the exact same memory address, which causes bugs.
        // ALWAYS use the .equals() method for Strings (covered later).
        
    }
}

```

### 4. Quick-Scannable Summary Table

| Operator | Name | Purpose | Example (`x=10, y=5`) | Result |
| --- | --- | --- | --- | --- |
| `<` | Less Than | Checks if left is smaller. | `x < y` | `false` |
| `>` | Greater Than | Checks if left is larger. | `x > y` | `true` |
| `<=` | Less Than / Equal | Checks if left is smaller or exact same. | `x <= 10` | `true` |
| `>=` | Greater Than / Equal | Checks if left is larger or exact same. | `x >= y` | `true` |
| `==` | Equality | Checks if values are exactly identical. | `x == y` | `false` |
| `!=` | Not Equal | Checks if values are completely different. | `x != y` | `true` |


Here are your notes for Module 9. Understanding Short-Circuit evaluation is a major milestone for backend engineering because it is exactly how we prevent `NullPointerExceptions` and optimize server processing time when evaluating user requests.

---

