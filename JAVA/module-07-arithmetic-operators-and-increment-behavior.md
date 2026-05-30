## Module 7: Arithmetic Operators and Increment Behavior

### 1. The Core Concept: Basic Arithmetic

Backend applications constantly calculate data (e.g., total cart values, pagination offsets, tax deductions). Java provides five standard arithmetic operators to handle these calculations.

* `+` (Addition)
* `-` (Subtraction)
* `*` (Multiplication)
* `/` (Division - Returns the quotient)
* `%` (Modulus - Returns the remainder)

**The Modulus/Division Rule (Crucial for Logic):**
When you divide two integers in Java (e.g., `7 / 5`), the result is strictly an integer (`1`). The decimal portion is dropped. If you need the remainder to determine if a number is even/odd or to cycle through an array, you use Modulus (`7 % 5 = 2`).

### 2. Deep-Dive Mechanics: Shorthand and Increments

Instead of writing out full equations (`num = num + 2`), Java provides compound assignment operators to make the code cleaner.

* `num += 2` (Same as `num = num + 2`)
* `num -= 2`
* `num *= 2`
* `num /= 2`

**The Increment/Decrement Operators:**
When you specifically need to add or subtract exactly `1` (which happens constantly in loops), Java provides the `++` and `--` operators.

### 3. The "Gotcha" Mechanic: Pre-Increment vs. Post-Increment

This is where many freshers introduce bugs into their code. There are two ways to write the increment operator: before the variable (`++num`) or after the variable (`num++`).

If the increment stands alone on its own line of code, they do the exact same thing. However, **if you increment a variable on the same line that you are assigning it or printing it**, the placement changes the JVM's order of execution.

#### Post-Increment (`num++`)

* **Rule:** "Fetch first, increment second."
* **Execution:** The JVM will read the *current* value of the variable, use it for the assignment/print operation, and *then* update the variable in the background.

```java
int num = 7;
int result = num++; 

// 1. JVM assigns the current value of num (7) to result.
// 2. JVM quietly increments num to 8 in the background.
// Result is 7. Num is 8.

```

#### Pre-Increment (`++num`)

* **Rule:** "Increment first, fetch second."
* **Execution:** The JVM will update the variable in memory first, and *then* use the new value for the assignment/print operation.

```java
int num = 7;
int result = ++num;

// 1. JVM immediately increments num to 8.
// 2. JVM assigns the new value of num (8) to result.
// Result is 8. Num is 8.

```

### 4. Code Implementation: The Operations in Action

```java
public class OperatorsDemo {
    public static void main(String[] args) {
        
        // --- 1. Basic Arithmetic ---
        int a = 7;
        int b = 5;
        
        System.out.println(a / b); // Output: 1 (Division quotient)
        System.out.println(a % b); // Output: 2 (Modulus remainder)

        // --- 2. Compound Assignment ---
        int balance = 100;
        balance += 50;             // balance is now 150
        
        // --- 3. Pre vs Post Execution ---
        int x = 10;
        System.out.println(x++);   // Output: 10 (Prints the value, THEN increments x to 11)
        System.out.println(x);     // Output: 11 (Proves the background increment happened)
        
        int y = 10;
        System.out.println(++y);   // Output: 11 (Increments y to 11 first, THEN prints)
        
    }
}

```

### 5. Quick-Scannable Summary Table

| Operator | Name | Purpose / Execution Rule | Example Output |
| --- | --- | --- | --- |
| `/` | Division | Returns integer quotient. Drops decimals if variables are ints. | `7 / 5` -> `1` |
| `%` | Modulus | Returns integer remainder. Excellent for Even/Odd checks. | `7 % 5` -> `2` |
| `+=` | Compound Add | Adds right value to left variable and assigns it. | `x += 2` |
| `x++` | Post-Increment | **Fetch First, Increment Second.** | `int a=5; int b=a++;` (b is 5) |
| `++x` | Pre-Increment | **Increment First, Fetch Second.** | `int a=5; int b=++a;` (b is 6) |



Here are your notes for Module 8. I have specifically highlighted the difference between the assignment operator (`=`) and the equality operator (`==`), as confusing the two is a very common cause of logic bugs in backend development.

Since the video teased comparing text (Strings) at the end, I have also added a strict backend rule regarding String comparison so you are prepared for it.

---

