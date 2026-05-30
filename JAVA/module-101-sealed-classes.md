## Module 101: Sealed Classes

### 1. The Core Concept: Restricted Inheritance

Imagine you are building a `Payment` class. You want specific modules to inherit from it (like `CreditCardPayment` and `UPIPayment`), but you absolutely do not want a random developer on your team to create an unapproved `CryptoPayment` class that inherits from your core logic.

Before Sealed Classes, you couldn't prevent this. Now, you can explicitly list the permitted subclasses.

### 2. Deep-Dive Mechanics: The `sealed` and `permits` Keywords

To restrict a class, you add the `sealed` keyword to its declaration, followed immediately by the `permits` keyword and a comma-separated list of the allowed subclasses.

* **The Rule of Subclasses:** Once a class is permitted to inherit from a sealed parent, Java enforces a strict architectural contract. The permitted subclass **must** declare its own inheritance status using one of three mutually exclusive keywords:
1. **`final`:** This branch of inheritance stops here. No one can inherit from this subclass.
2. **`sealed`:** This subclass is also restricted and must explicitly permit its own children.
3. **`non-sealed`:** This subclass is completely open. The restriction ends here, and anyone can inherit from it.



### 3. Production-Grade Code: Implementing Sealed Classes

Notice how the `Payment` class dictates exactly who is allowed to extend it, and how each child class is forced to define its own inheritance rules.

```java
// 1. The Sealed Parent Class
// Only the CreditCard and UPI classes are legally allowed to extend Payment.
public sealed class Payment permits CreditCardPayment, UPIPayment {
    public void processTransaction() {
        System.out.println("Processing generic transaction rules...");
    }
}

// 2. The 'final' Child Class
// This branch stops here. No class can ever extend CreditCardPayment.
public final class CreditCardPayment extends Payment {
    public void swipe() {
        System.out.println("Swiping card...");
    }
}

// 3. The 'non-sealed' Child Class
// The restriction is lifted for this branch. Any class can now extend UPIPayment.
public non-sealed class UPIPayment extends Payment {
    public void scanQR() {
        System.out.println("Scanning QR Code...");
    }
}

// 4. Extending the non-sealed child (This is perfectly legal)
public class GooglePay extends UPIPayment {
    public void openApp() {
        System.out.println("Opening GPay...");
    }
}

/* // 5. The Compile-Time Error
// If we tried to write this, the JVM would reject the code because CryptoPayment 
// is not listed in the 'permits' clause of the Payment class.

public class CryptoPayment extends Payment { ... } // ERROR!
*/

```

### 4. Deep-Dive Mechanics: Sealed Interfaces

This concept applies exactly the same way to Interfaces. You can declare a `sealed interface` and permit specific sub-interfaces or classes to implement it.

* **The Exception:** Because interfaces can *never* be declared as `final` in Java, a sub-interface extending a sealed interface can only choose between being `sealed` or `non-sealed`.

### 5. Quick-Scannable Summary Table

| Keyword / Concept | Behavior | Best Use Case |
| --- | --- | --- |
| **`sealed`** | Restricts inheritance to a specific, predefined list of classes. | Core business logic that must be tightly controlled (e.g., Payment Types, User Roles). |
| **`permits`** | Follows the `sealed` keyword to list the allowed children. | Used strictly alongside the `sealed` declaration. |
| **`final`** (Child) | Blocks any further inheritance. | When the subclass is the absolute end of the line. |
| **`non-sealed`** (Child) | Reopens inheritance for that specific branch. | When a specific subclass should act as a standard, open parent class. |


Here are your notes for Module 102.

This module introduces **Records**, one of the most beloved features added to modern Java (introduced in Java 14, finalized in Java 16). Records eliminate the massive amount of boilerplate code required to create standard data-carrier classes.

---

