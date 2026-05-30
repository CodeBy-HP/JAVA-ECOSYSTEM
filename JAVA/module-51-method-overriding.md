## Module 51: Method Overriding

### 1. The Core Concept: Redefining Inherited Behavior

When a Child class inherits from a Parent class, it automatically gains access to all the Parent's methods. However, what if the Parent's method doesn't do exactly what the Child needs?

**Method Overriding** allows the Child class to write its own specific version of a method that is already provided by its Parent.

* **The Golden Rule of Overriding:** The method in the Child class must have the exact same name, the exact same return type, and the exact same parameters as the method in the Parent class.
* If you change the parameters, you are no longer overriding; you are *Overloading*.

### 2. Deep-Dive Mechanics: Execution Priority

How does the JVM know which version of the method to execute when you call `obj.add(3, 4)`?

The JVM always searches for the method from the **bottom up**:

1. **Check the Child:** It first looks inside the class of the specific object you created (e.g., `AdvCalc`). If it finds the method there, it executes it immediately and ignores the Parent entirely. *(Using the instructor's analogy: If you have your own Motorola phone, you use it).*
2. **Fallback to Parent:** If the method is *not* found in the Child class, the JVM travels up the inheritance chain and executes the version found in the Parent class. *(If you don't have a phone, you borrow your father's Nokia).*

### 3. Production-Grade Code: The Override in Action

Notice how `AdvCalc` completely hijacks the `add()` method. When an `AdvCalc` object is used, the `Calc` version of `add()` is essentially hidden.

```java
// 1. The Parent Class
class Calc {
    public int add(int n1, int n2) {
        return n1 + n2;
    }
}

// 2. The Child Class
class AdvCalc extends Calc {
    
    // OVERRIDING: We use the exact same signature but change the internal logic.
    // In this custom version, we inexplicably add an extra + 1 to the result.
    public int add(int n1, int n2) {
        return n1 + n2 + 1; 
    }
}

public class OverrideDemo {
    public static void main(String[] args) {
        
        // 3. Execution Priority
        AdvCalc obj = new AdvCalc();
        
        // The JVM sees the object is AdvCalc. It looks inside AdvCalc first.
        // It finds the overridden add() method and executes it.
        int result = obj.add(3, 4); 
        
        // Output will be 8 (3 + 4 + 1), NOT 7.
        System.out.println("Result: " + result);
    }
}

```

### 4. Quick-Scannable Summary Table: Overloading vs. Overriding

This comparison is one of the most frequently asked theoretical questions in technical interviews.

| Feature | Method Overloading | Method Overriding |
| --- | --- | --- |
| **Location** | Happens inside the **same class** (or via inheritance). | Requires **two classes** with an inheritance (Parent/Child) relationship. |
| **Method Name** | Must be the **same**. | Must be the **same**. |
| **Parameters** | Must be **different** (number or type). | Must be exactly the **same**. |
| **Return Type** | Can be different. | Must be exactly the **same** (or a covariant return type). |
| **Primary Use Case** | Providing multiple ways to do the same action based on inputs. | Customizing or completely replacing inherited behavior. |

Here are your notes for Module 52.

In professional backend engineering, you will almost never build an application with all your `.java` files sitting in one giant directory. As an application scales to hundreds or thousands of files, organizing them structurally is mandatory. This module introduces the system Java uses to enforce folder structure.

---

