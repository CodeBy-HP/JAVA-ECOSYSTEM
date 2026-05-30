## Module 73: Lambda Expressions

### 1. The Core Concept: Syntactic Sugar

A Lambda Expression is essentially a shortcut for writing an Anonymous Inner Class. It is referred to as **syntactic sugar**â€”it doesn't fundamentally change what the machine does, it just makes the code much sweeter and faster for the developer to write.

* **The Prerequisite:** You can **only** use a Lambda Expression with a **Functional Interface** (a SAM interface).
* **Why?** Because the compiler is smart. If an interface only has exactly one abstract method, the compiler already knows the method's name, its return type, and its parameters. Therefore, you don't need to type them out. You only need to provide the actual logic and an arrow (`->`).

### 2. Deep-Dive Mechanics: Reducing the Code

Watch how drastically the syntax shrinks. We are going to implement an interface `A` that has a single method: `void show(int i);`.

**Phase 1: The Old Way (Anonymous Inner Class)**

```java
A obj = new A() {
    public void show(int i) {
        System.out.println("Value is: " + i);
    }
};

```

**Phase 2: The Base Lambda**
We strip away the class instantiation and the method signature. We just keep the parameters and the body, separated by the Lambda Arrow `->`.

```java
A obj = (int i) -> { 
    System.out.println("Value is: " + i); 
};

```

**Phase 3: Type Inference**
The compiler looks at the interface and already knows `i` is an integer. We don't need to declare the type.

```java
A obj = (i) -> { 
    System.out.println("Value is: " + i); 
};

```

**Phase 4: The Ultimate Reduction**

* **Rule 1:** If you only have exactly *one* parameter, you can drop the parentheses `()`.
* **Rule 2:** If your method body is only exactly *one* line of code, you can drop the curly braces `{}`.

```java
A obj = i -> System.out.println("Value is: " + i);

```

### 3. The Compilation Benefit: Cleaner Directories

When you use the old Anonymous Inner Class method, the JVM generates a brand new `.class` file for every single instance (e.g., `Demo$1.class`). In large enterprise apps, this creates massive file bloat.

Lambda expressions do **not** generate new `.class` files. The JVM handles them internally using a dynamic bytecode instruction, keeping your production directories much cleaner.

### 4. Quick-Scannable Summary Table

| Syntax Scenario | Lambda Expression Format |
| --- | --- |
| **No Parameters** | `() -> System.out.println("Hello");` |
| **One Parameter** | `i -> System.out.println(i);` (Parentheses dropped) |
| **Multiple Parameters** | `(i, j) -> System.out.println(i + j);` |
| **Multiple Lines of Code** | `(i) -> { int sum = i+1; System.out.println(sum); }` (Braces required) |


Here are your notes for Module 74.

When building complex architectures like multi-agent platforms or RAG chatbots, you frequently need to pass short, mathematical, or logical functions between different components. Lambda expressions excel at this by reducing an entire method down to a single, readable line of code.

---

