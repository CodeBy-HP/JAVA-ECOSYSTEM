## Module 62: Anonymous Inner Classes

### 1. The Core Concept: The "Burner" Class

In previous modules, we learned that if you want to change the behavior of a method (Method Overriding), you must create an entirely new Child class that `extends` the Parent class.

However, what if you only need this custom behavior exactly *once* in your entire application? Creating a dedicated `Class B` just to override one method for a single object is overkill and pollutes your architecture.

An **Anonymous Inner Class** solves this by allowing you to define a subclass and instantiate it simultaneously, right in the middle of your code, without ever giving it a formal name.

### 2. Deep-Dive Mechanics: Syntax and Compilation

**The Syntax Rule:**
You start by writing the instantiation code exactly as if you were creating a normal object (`new A()`). But instead of ending with a semicolon, you immediately open a set of curly braces `{}`. Inside those braces, you write your new, overridden method. Finally, you place the semicolon *after* the closing brace.

**The Compilation Quirk:**
Even though you didn't give this class a name, the Java Virtual Machine still needs a `.class` bytecode file to run it. When you compile code containing an anonymous inner class, the JVM auto-generates a file using a numbering system. If it is written inside `Demo.java`, the compiled file will be named `Demo$1.class` (and the next one would be `Demo$2.class`).

### 3. Production-Grade Code: The Inline Override

Notice how we intercept the object creation process to inject completely new logic into the `show()` method.

```java
class A {
    public void show() {
        System.out.println("Executing Original Method: in A show");
    }
}

public class AnonymousDemo {
    public static void main(String[] args) {
        
        // --- 1. The Standard Object ---
        A standardObj = new A();
        standardObj.show(); // Output: Executing Original Method: in A show
        
        
        // --- 2. The Anonymous Inner Class ---
        // We are creating a subclass of A on the fly, solely for this specific object.
        A customObj = new A() {
            
            // Overriding the method inline
            public void show() {
                System.out.println("Executing Custom Method: in NEW show");
            }
            
        }; // The semicolon is required at the very end of the class definition block.
        
        customObj.show(); // Output: Executing Custom Method: in NEW show
    }
}

```

### 4. Quick-Scannable Summary Table

| Feature | Standard Class Override | Anonymous Inner Class |
| --- | --- | --- |
| **Declaration** | Written in its own dedicated file or distinct block. | Written inline at the exact moment of object instantiation. |
| **Reusability** | Infinite. You can create as many objects as you want. | **Single-use.** You cannot instantiate it a second time. |
| **Compiled Name** | `ClassName.class` | `OuterClass$1.class` (Numbered sequentially). |
| **Backend Use Case** | When multiple parts of the app need the specialized behavior. | When configuring "one-off" components or overriding a single behavior for a specific task. |

Here are your notes for Module 63.

This module combines two powerful concepts to solve a common architectural problem: needing to implement an abstract blueprint for a single, highly specific use case without cluttering your codebase with extra files.

---

