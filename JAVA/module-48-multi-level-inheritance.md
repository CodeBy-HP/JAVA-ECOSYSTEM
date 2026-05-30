## Module 48: Multi-Level Inheritance

### 1. The Core Concept: The Inheritance Chain

In the previous module, we looked at **Single Inheritance**, where one child class inherits directly from one parent class (e.g., `AdvCalc` extends `Calc`).

However, software requirements constantly evolve. When you need to add even more specialized features without bloating your existing classes, you can extend a class that is *already* an extension. This creates a chain known as **Multi-Level Inheritance**.

### 2. Deep-Dive Mechanics: The Transitive Property

Inheritance in Java is transitive. If Class C extends Class B, and Class B extends Class A, then Class C automatically possesses all the variables and methods of Class A.

* You do not need to (and cannot) write `class C extends B, A`.
* By simply extending the immediate parent (`B`), the JVM traces the inheritance tree all the way up to the top and pulls down every accessible feature.

**The Method Return Type Gotcha:**
The instructor introduces `Math.pow()` for the scientific calculator. In Java, `Math.pow()` strictly returns a `double` (a floating-point decimal) rather than an `int`. When designing methods that utilize external libraries, you must adjust your method signature's return type to match, or explicitly cast the result back to an integer.

### 3. Production-Grade Code: The Multi-Level Hierarchy

Notice how the `VeryAdvCalc` class only contains one method, yet its objects have access to five distinct behaviors spread across three separate classes.

```java
// 1. The Grandparent Class (Base Tier)
class Calc {
    public int add(int n1, int n2) {
        return n1 + n2;
    }
    public int sub(int n1, int n2) {
        return n1 - n2;
    }
}

// 2. The Parent Class (Intermediate Tier)
// Inherits add() and sub()
class AdvCalc extends Calc {
    public int multi(int n1, int n2) {
        return n1 * n2;
    }
    public int div(int n1, int n2) {
        return n1 / n2;
    }
}

// 3. The Child Class (Specialized Tier)
// Inherits multi() and div() directly, and add() and sub() transitively.
class VeryAdvCalc extends AdvCalc {
    
    // We change the return type to 'double' to accommodate Math.pow()
    public double power(int base, int exponent) {
        return Math.pow(base, exponent);
    }
}

public class MultiLevelDemo {
    public static void main(String[] args) {
        
        // 4. Execution
        // Instantiating the most specialized class at the bottom of the hierarchy.
        VeryAdvCalc obj = new VeryAdvCalc();
        
        System.out.println("Add: " + obj.add(5, 4));       // From Calc
        System.out.println("Multi: " + obj.multi(5, 4));   // From AdvCalc
        System.out.println("Power: " + obj.power(4, 2));   // From VeryAdvCalc (Output: 16.0)
    }
}

```

### 4. Quick-Scannable Summary Table

| Inheritance Type | Structure | Description |
| --- | --- | --- |
| **Single Inheritance** | `A` $\leftarrow$ `B` | One subclass extends one superclass. |
| **Multi-Level Inheritance** | `A` $\leftarrow$ `B` $\leftarrow$ `C` | A subclass extends another subclass, forming a vertical chain. |
| **Multiple Inheritance** | `A, B` $\leftarrow$ `C` | A subclass extends two independent superclasses simultaneously. (**Not allowed with Java classes**). |


When you are architecting complex, modular codebasesâ€”like a multi-agent system where different agents share overlapping responsibilitiesâ€”you might intuitively try to have a new class inherit from two different base classes simultaneously. However, Java strictly prohibits this at the class level to prevent a specific architectural collision.

This is one of the most famous and frequently asked trap questions in technical interviews. Here are your notes for Module 49.

---

