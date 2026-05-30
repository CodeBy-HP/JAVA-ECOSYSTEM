## Module 59: Wrapper Classes and Autoboxing

### 1. The Core Concept: Bridging Primitives and Objects

Java is often described as 99.9% object-oriented. The remaining 0.1% accounts for **Primitive Data Types** (`int`, `float`, `double`, `char`).

* **The Performance Choice:** Primitives are not objects; they do not inherit from the `Object` class. They are stored directly in Stack memory, which makes them incredibly fast and memory-efficient.
* **The Problem:** Advanced Java architectures (specifically the **Collection Framework**, which acts like dynamic, advanced arrays) strictly require objects. You cannot store a primitive `int` inside a Collection.
* **The Solution:** Java provides **Wrapper Classes**. For every primitive data type, there is a dedicated, built-in Class that "wraps" the primitive value inside a true Object.

### 2. Deep-Dive Mechanics: Boxing and Unboxing

Moving data back and forth between a primitive type and its corresponding Wrapper Class is a frequent operation in backend development.

* **Boxing:** The process of taking a primitive value and converting it into a Wrapper Class object.
* **Unboxing:** The process of extracting the raw primitive value out of a Wrapper Class object.
* **The "Auto" Upgrade:** In early versions of Java, developers had to perform these conversions manually using methods like `.intValue()`. Modern Java compilers are smart enough to handle this conversion automatically behind the scenes. This is known as **Autoboxing** and **Auto-unboxing**.

### 3. Production-Grade Code: Wrapper Utilities

Wrapper classes do more than just act as storage containers; they provide powerful utility methods for data conversion, which is especially critical when processing text-based data like JSON payloads or HTTP requests.

```java
public class WrapperDemo {
    public static void main(String[] args) {
        
        // --- 1. Autoboxing ---
        int primitiveNum = 7;
        
        // The JVM automatically converts the primitive '7' into an Integer object.
        // (The old syntax 'new Integer(7)' is deprecated and should not be used).
        Integer objNum = primitiveNum; 
        
        
        // --- 2. Auto-unboxing ---
        // The JVM automatically extracts the raw int value from the Integer object.
        int extractedNum = objNum; 


        // --- 3. Parsing Utilities (Enterprise Use Case) ---
        // In backend systems, API payloads often arrive as Strings.
        String apiData = "12";
        
        // You cannot perform math on a String. 
        // We use the Wrapper Class utility method to convert the String into a primitive int.
        int parsedData = Integer.parseInt(apiData);
        
        System.out.println("Mathematical operation successful: " + (parsedData * 2)); // Output: 24
    }
}

```

### 4. Quick-Scannable Summary Table

| Primitive Type | Wrapper Class | Core Purpose |
| --- | --- | --- |
| `int` | `Integer` | Stores integers as Objects; parses Strings via `Integer.parseInt()`. |
| `char` | `Character` | Stores characters as Objects. |
| `double` | `Double` | Stores decimals as Objects; parses Strings via `Double.parseDouble()`. |
| **Autoboxing** | Concept | Implicitly converting a primitive into its Wrapper Object. |
| **Auto-unboxing** | Concept | Implicitly extracting a primitive from its Wrapper Object. |

This module introduces one of the most powerful architectural design tools in Java: the **`abstract`** keyword.

When building large systems (like your multi-agent platforms), you will often need to force other developers (or future versions of yourself) to write specific methods, without actually providing the code for those methods yourself. Abstract classes allow you to create strict blueprints that other classes *must* follow.

Here are your notes for Module 60.

---

