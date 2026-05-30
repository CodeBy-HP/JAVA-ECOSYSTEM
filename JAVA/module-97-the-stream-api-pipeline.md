## Module 97: The Stream API Pipeline

### 1. The Core Concept: What is a Stream?

Introduced in Java 1.8, a `Stream` is an interface that allows you to process collections of objects in a highly declarative, readable way.

* **It is not a data structure:** A Stream does not store data. It is purely a pipeline that data flows through.
* **It is immutable:** Whatever operations you perform inside the Stream will **never** alter the original `List`. Your raw data is perfectly safe.
* **It is single-use:** Once water flows down a river, you cannot touch that exact same water again. Similarly, once a Stream is operated upon or closed, it cannot be reused. If you try to use it twice, Java throws an `IllegalStateException`.

### 2. Deep-Dive Mechanics: The Assembly Line

When working with Streams, you chain methods together. Each method does one specific job and passes the surviving data down the line.

1. **`.stream()`:** Opens the pipeline. Converts your List into a flowing Stream.
2. **`.filter()`:** The bouncer. It evaluates a condition (using a Lambda). If an element passes the condition, it moves forward. If it fails, it is discarded from the stream. Returns a new, filtered Stream.
3. **`.map()`:** The transformer. It takes an element and mathematically or structurally changes it (e.g., doubling the value). Returns a new, transformed Stream.
4. **`.reduce()`:** The aggregator. It takes all the remaining, transformed elements in the stream and squashes them down into a single final result (e.g., summing them all up).

### 3. Production-Grade Code: Declarative vs. Imperative

Compare the legacy way of processing data (micromanaging the loop) with the modern Stream API approach. We are extracting even numbers, doubling them, and finding their sum.

```java
import java.util.List;
import java.util.Arrays;

public class StreamDemo {
    public static void main(String[] args) {
        
        List<Integer> nums = Arrays.asList(4, 5, 2, 6, 3);

        /* // --- The Legacy Way (Imperative) ---
        int sum = 0;
        for (int n : nums) {
            if (n % 2 == 0) {       // 1. Filter
                n = n * 2;          // 2. Map (Transform)
                sum = sum + n;      // 3. Reduce (Aggregate)
            }
        }
        System.out.println("Legacy Sum: " + sum);
        */


        // --- The Modern Way (Declarative Stream API) ---
        // We chain the methods to create a clean, readable pipeline.
        int result = nums.stream()
                         .filter(n -> n % 2 == 0)   // Keep only even numbers
                         .map(n -> n * 2)           // Double the surviving numbers
                         .reduce(0, (c, e) -> c + e); // Sum them up (Start at 0, add e to c)

        System.out.println("Stream Result: " + result); 
        // Output: 24 (Because 4->8, 2->4, 6->12. 8+4+12 = 24)
        
        
        // Verifying that the original list is untouched:
        System.out.println("Original Data: " + nums); 
        // Output: [4, 5, 2, 6, 3]
    }
}

```

### 4. Quick-Scannable Summary Table

| Method | Role in the Pipeline | Return Type | Single-Use or Reusable? |
| --- | --- | --- | --- |
| **`stream()`** | Initializes the pipeline from a Collection. | `Stream<T>` | Single-use |
| **`filter()`** | Removes unwanted data based on a boolean condition. | `Stream<T>` | Single-use |
| **`map()`** | Transforms the remaining data into something else. | `Stream<R>` | Single-use |
| **`reduce()`** | Collapses the entire stream into a single final output. | A single Value | Terminal Operation (Closes the stream) |

Here are your notes for Module 98.

When you chain methods like `.filter()`, `.map()`, and `.reduce()` together, the syntax looks incredibly clean thanks to Lambda expressions. But to truly master the Stream API, you need to understand the underlying interfaces powering these methods.

---

