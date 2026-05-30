## Module 44: Naming Conventions and Code Readability

### 1. The Core Concept: Code is for Humans

The compiler doesn't care what you name your variables. You could name a database connection `x` and an integer `databaseConnection`, and the JVM will compile it perfectly.

However, Java development is a team sport. The industry rule is: **"It is easy to write code that works; it is difficult to write code that anyone can read."** By following a universal naming convention, a Java developer can look at a single word in your code and instantly know if it's a Class, a Method, a Variable, or a Constant.

### 2. Deep-Dive Mechanics: Camel Casing

While languages like Python prefer `snake_case` (words separated by underscores), Java strictly follows **Camel Casing**.

When combining multiple words, you remove the spaces and capitalize the first letter of each subsequent word (like the humps of a camel).

* **Avoid:** `show_my_marks` (Snake case - valid syntactically, but rejected by Java teams).
* **Standard:** `showMyMarks` (Camel case).

There are two variations of Camel Case used in Java, depending on *what* you are naming:

#### UpperCamelCase (PascalCase)

* **Used for:** Classes, Interfaces, and Constructors.
* **Rule:** The very first letter is Capitalized.
* **Examples:** `Calculator`, `Human`, `MyDataClass`.

#### lowerCamelCase

* **Used for:** Variables and Methods.
* **Rule:** The very first letter is lowercase.
* **Examples:** `age`, `show()`, `showMyMarks()`.

#### The Exception: Constants

Constants (variables marked `static final` that never change) ignore Camel Case completely. They are written in **ALL_CAPS**, and because you cannot use Camel Case to separate words, constants are the *only* place in Java where you use underscores.

* **Examples:** `PI`, `MAX_SPEED`, `DEFAULT_NETWORK_PORT`.

### 3. Production-Grade Code: The Visual Cheat Sheet

Look at how easily you can identify the components of this code purely based on capitalization.

```java
// 1. Class: UpperCamelCase
class NetworkConfig {
    
    // 2. Constant: ALL_CAPS with underscores
    static final int MAX_RETRY_ATTEMPTS = 3;
    
    // 3. Variable: lowerCamelCase
    int currentRetryCount;

    // 4. Constructor: UpperCamelCase (Matches Class exactly)
    public NetworkConfig() {
        this.currentRetryCount = 0;
    }

    // 5. Method: lowerCamelCase (Followed by parentheses)
    public void connectToDatabase() {
        System.out.println("Connecting...");
    }
}

```

### 4. Quick-Scannable Summary Table

| Code Element | Naming Convention | Industry Name | Visual Example |
| --- | --- | --- | --- |
| **Classes & Interfaces** | Starts with a Capital letter. | PascalCase | `class BankAccount` |
| **Constructors** | Starts with a Capital letter (Matches Class). | PascalCase | `public BankAccount()` |
| **Variables** | Starts with a lowercase letter. | camelCase | `int accountBalance;` |
| **Methods** | Starts with a lowercase letter + `()`. | camelCase | `public void withdrawFunds()` |
| **Constants** | All Capital letters. | SCREAMING_SNAKE | `double INTEREST_RATE;` |

Here are your notes for Module 45.

This module clarifies a massive misconception that many junior developers have about what an "object" actually is in code. Understanding the physical separation between the reference and the object is crucial for mastering Java memory management.

---

