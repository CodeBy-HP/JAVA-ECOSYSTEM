## Module 98: Behind the Scenes of Stream Methods

### 1. `filter()` and the `Predicate` Interface

The `.filter()` method is designed to let certain elements pass through the stream while blocking others. To do this, it requires an object of the **`Predicate<T>`** interface.

* **The Blueprint:** `Predicate` is a functional interface in the `java.util.function` package. It contains a single abstract method: `boolean test(T t);`.
* **How it works:** It tests every element against a condition. If the `test` method returns `true`, the element stays in the stream. If `false`, it is discarded.

**The Evolution to Lambda:**

```java
// 1. The Verbose Way
Predicate<Integer> p = new Predicate<Integer>() {
    public boolean test(Integer n) {
        return n % 2 == 0;
    }
};

// 2. The Lambda Way (Inline)
// Since 'test' requires an input and returns a boolean, Java infers the rest.
.filter(n -> n % 2 == 0)

```

### 2. `map()` and the `Function` Interface

The `.map()` method transforms elements (e.g., doubling their value). It requires an object of the **`Function<T, R>`** interface.

* **The Blueprint:** `Function` is a functional interface that takes two generics: the input type (`T`) and the return type (`R`). It contains a single abstract method: `R apply(T t);`.
* **How it works:** It takes the incoming element, applies your logic to it, and pushes the new, transformed element down the stream.

**The Evolution to Lambda:**

```java
// 1. The Verbose Way
Function<Integer, Integer> f = new Function<Integer, Integer>() {
    public Integer apply(Integer n) {
        return n * 2;
    }
};

// 2. The Lambda Way (Inline)
.map(n -> n * 2)

```

### 3. `reduce()` and the `BinaryOperator`

The `.reduce()` method squashes a stream of many values down into a single result (like calculating a total sum). It takes an initial starting value and a **`BinaryOperator<T>`**.

* **How it works:** Think of adding numbers manually. You take a running total (a carry variable, `c`), and add the next element (`e`) to it. You do this repeatedly until no elements are left.
* **The Syntax:** `.reduce(0, (c, e) -> c + e);`
* `0` is the starting value for `c`.
* `(c, e) -> c + e` is the operation defining how the current element merges with the running total.



### 4. Advanced Stream Features: Sorting and Concurrency

* **`sorted()`:** If you want a sorted stream, simply chain `.sorted()`. You do not need to reduce it first. You can call `.forEach()` directly on the sorted stream to print the ordered values.
* **`parallelStream()`:** If you are processing millions of records, a standard `.stream()` runs on a single thread. By calling `.parallelStream()` instead, Java automatically creates multiple threads to process the data simultaneously, drastically speeding up operations like `filter` and `map`.
* *Architectural Warning:* Do not use `parallelStream()` if your pipeline involves `.sorted()`, as sorting inherently requires comparing all elements against each other, which defeats the purpose of isolated parallel processing.



### 5. Quick-Scannable Summary Table

| Stream Method | Required Interface | Abstract Method | Lambda Syntax | Purpose |
| --- | --- | --- | --- | --- |
| **`.filter()`** | `Predicate<T>` | `boolean test(T t)` | `n -> n % 2 == 0` | Blocks or allows elements based on a true/false condition. |
| **`.map()`** | `Function<T, R>` | `R apply(T t)` | `n -> n * 2` | Transforms elements from one state/value into another. |
| **`.reduce()`** | `BinaryOperator<T>` | `T apply(T t1, T t2)` | `(c, e) -> c + e` | Aggregates all elements into a single final value. |


Here are your notes for Module 99.

This is a special, unnumbered module that covers a major quality-of-life update. For 25 years, Java had a reputation for having a terrifyingly verbose "Hello World" program. Java 21 changed that.

---

