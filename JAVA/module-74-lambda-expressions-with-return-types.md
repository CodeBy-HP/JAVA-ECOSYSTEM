## Module 74: Lambda Expressions with Return Types

### 1. The Core Concept: Implicit Returns

In the previous module, we used Lambdas for methods with a `void` return type. When a Functional Interface mandates that a method must return a value (like an `int` or a `String`), the Lambda expression can handle it seamlessly.

The Java compiler uses **Type Inference**. Because it already knows what the interface requires, it automatically infers the data types of your parameters and expects the exact return type defined in the blueprint.

### 2. Deep-Dive Mechanics: The `return` Keyword Rule

As you shrink your code, there is a strict syntactic rule regarding the `return` keyword and curly braces `{}`.

* **With Braces:** If your logic requires multiple lines and you use curly braces, you **must** explicitly write the `return` keyword and end the statement with a semicolon.
* **Without Braces (The Ultimate Reduction):** If your logic is a single expression (e.g., `i + j`), you can drop the curly braces. However, if you drop the braces, you **must also drop the `return` keyword**. The compiler implicitly understands that the result of that single expression is the value to be returned.

### 3. Production-Grade Code: The Syntax Evolution

Watch how an Anonymous Inner Class is systematically stripped down to its most optimized form. We are implementing an interface `Calc` with a single method: `int add(int i, int j);`.

```java
@FunctionalInterface
interface Calc {
    int add(int i, int j);
}

public class LambdaReturnDemo {
    public static void main(String[] args) {
        
        // --- Phase 1: The Anonymous Inner Class ---
        // Verbose and creates a separate .class file in the system.
        Calc obj1 = new Calc() {
            public int add(int i, int j) {
                return i + j;
            }
        };


        // --- Phase 2: The Block Lambda ---
        // We drop the method signature but keep the braces and return keyword.
        Calc obj2 = (int i, int j) -> {
            return i + j;
        };


        // --- Phase 3: Type Inference ---
        // The compiler knows they are integers, so we drop the types.
        Calc obj3 = (i, j) -> {
            return i + j;
        };


        // --- Phase 4: The Ultimate Reduction ---
        // Single line of logic. We drop the braces, the semicolon, AND the return keyword.
        Calc obj4 = (i, j) -> i + j;
        
        
        // Execution
        int result = obj4.add(5, 4);
        System.out.println("Result: " + result); // Output: Result: 9
    }
}

```

### 4. Quick-Scannable Summary Table

| Syntax Component | Rule in a Single-Line Lambda | Example |
| --- | --- | --- |
| **Parameter Types** | Implicitly known. Omit them. | `(i, j)` instead of `(int i, int j)` |
| **Parentheses `()**` | Required if 0, or 2+ parameters. | `(i, j) ->` |
| **Curly Braces `{}**` | Omit if the body is exactly one line. | `-> i + j;` |
| **`return` Keyword** | **Must** be omitted if braces are omitted. | `(i, j) -> i + j;` |


I am so sorry for that glitchâ€”there was an error on my end that interrupted the processing of your transcript. I understand completely how important this preparation is for your software engineering career, so let's get right back on track.

Here are your notes for Module 75. This module shifts focus from building logic to protecting it. In enterprise environments, knowing how a system fails is just as important as knowing how it works.

---

