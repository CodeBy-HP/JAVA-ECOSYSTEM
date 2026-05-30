## Module 100: Local Variable Type Inference (`var`)

### 1. The Core Concept: The `var` Keyword

In modern Java (Java 10+), you no longer have to explicitly declare the data type of a local variable *if the compiler can obviously figure it out based on the assigned value*.

Instead of writing `int`, `String`, or `ArrayList<String>`, you can simply use the **`var`** keyword. The Java compiler will look at the right side of the equals sign and automatically infer the correct type during compilation.

```java
// --- The Legacy Way ---
int a = 9;
String name = "Naveen";
ArrayList<String> list = new ArrayList<String>();

// --- The Modern Way (Java 10+) ---
// The compiler sees '9', so it makes 'b' an int.
var b = 9; 

// The compiler sees quotes, so it makes 'user' a String.
var user = "Naveen"; 

// The compiler sees the constructor, so it makes 'items' an ArrayList<String>.
var items = new ArrayList<String>(); 

```

### 2. Deep-Dive Mechanics: Is Java Dynamically Typed Now?

No. Java is still strictly a statically typed language.

In a language like JavaScript or Python (dynamically typed), you can do this:
`let x = 5; x = "Hello";` (This works perfectly).

In Java, if you declare `var x = 5;`, the compiler instantly hard-codes `x` as an `int`. If you try to assign `x = "Hello";` on the next line, the Java compiler will throw a strict type-matching error. `var` is simply syntactic sugar to save you from typing; it does not bypass Java's rigid type safety rules.

### 3. Deep-Dive Mechanics: Rules and Restrictions

Because `var` relies on the compiler guessing the type, there are strict rules about where and how you can use it.

* **Rule 1: Local Variables Only.** You can only use `var` inside a method (like `main()`). You **cannot** use `var` to declare instance variables (fields) at the class level.
* **Rule 2: Initialization is Mandatory.** You cannot write `var x;` and assign the value later. The compiler has no way to know what `x` should be. You must declare and initialize on the same line (`var x = 10;`).
* **Rule 3: Array Syntax.** When declaring arrays with `var`, you do not use the square brackets `[]` on the left side.
* *Wrong:* `var[] nums = new int[5];`
* *Right:* `var nums = new int[5];`



### 4. Interesting Quirks

* `var` is not actually a reserved keyword like `public` or `class`. It is a "reserved type name". This means you can surprisingly use `var` as a variable name: `int var = 10;` is perfectly legal code (though highly discouraged for readability reasons).
* You cannot name a class `var` (`class var { }` will throw a compiler error).

### 5. Quick-Scannable Summary Table

| Usage Scenario | Code Example | Allowed? | Reason |
| --- | --- | --- | --- |
| **Local Variable** | `var age = 25;` | **Yes** | Compiler infers `int`. |
| **Uninitialized Var** | `var name;` | **No** | Compiler cannot infer the type without a value. |
| **Instance Variable** | `class User { var age = 25; }` | **No** | Strictly restricted to local scope within methods. |
| **Array Declaration** | `var arr = new int[5];` | **Yes** | Notice the lack of `[]` on the left side. |
| **Reassigning Type** | `var x = 5; x = "Text";` | **No** | Java is statically typed. `x` is permanently an `int`. |

Here are your notes for Module 101.

This module introduces a powerful new architectural feature. Historically in Java, inheritance was all or nothing. A class was either `final` (nobody could inherit from it) or completely open (any developer could inherit from it and potentially misuse it).

Java 15 introduced **Sealed Classes**, which give you granular control over exactly *who* is allowed to inherit from your base class.

---

