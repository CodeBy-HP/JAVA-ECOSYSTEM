## Module 26: Inside the JVM (Stack and Heap Memory)

### 1. The Core Concept: The Two Realms of Memory

When the JVM runs your backend application, it does not just throw data randomly into the server's RAM. It strictly divides its memory into two primary zones: the **Stack** and the **Heap**.

Where a piece of data goes depends entirely on its lifespan and its type. Understanding this allows you to avoid the two deadliest backend errors: `StackOverflowError` and `OutOfMemoryError`.

### 2. Deep-Dive Mechanics: The Stack (Execution & Local Data)

The Stack is the JVM's "scratchpad" for active execution. It is fast, highly organized, and strictly follows the **LIFO (Last-In, First-Out)** principle.

* **What lives here?**
* **Method Frames:** Every single time a method is called (e.g., `main()`, `add()`), the JVM creates a new "block" on the top of the Stack.
* **Local Variables:** Any primitive variable (like `int data = 10;`) created *inside* a method lives in that method's specific Stack frame.
* **Reference Variables:** When you create an object (`Calculator calc = ...`), the variable `calc` lives on the Stack. It does not hold the object itself; it only holds the memory address pointing to the Heap.


* **The Golden Rule of the Stack:** Memory is temporary. The exact millisecond a method finishes executing (via a `return` statement or hitting the closing `}`), its entire Stack frame is instantly destroyed, wiping all local variables inside it from existence.

### 3. Deep-Dive Mechanics: The Heap (Objects & Global Data)

The Heap is the massive, open playground of the JVM. It is where permanent and shared data lives.

* **What lives here?**
* **Objects:** Every time you use the `new` keyword (e.g., `new Calculator();`), the JVM physically builds that object in the Heap.
* **Instance Variables:** Variables declared *inside a Class but outside a method* (like `int num;`). Because they belong to the object, they live inside the object on the Heap.


* **The Golden Rule of the Heap:** Memory is shared but independent.
* Shared: Multiple methods (and therefore multiple Stack frames) can point to the exact same object in the Heap.
* Independent: If you use the `new` keyword twice, you create two entirely separate objects in the Heap. Changing the `num` variable in `obj1` has absolutely zero effect on the `num` variable in `obj2`.



### 4. Production-Grade Code: Tracing the Memory

Here is how a backend engineer visualizes the code you just wrote.

```java
class Calculator {
    // 1. Instance Variable
    // Lives on the HEAP, inside whatever Calculator object is created.
    int num = 5; 

    // 2. Method Execution
    // When called, a new frame is pushed onto the STACK.
    public int add(int n1, int n2) { 
        // n1 and n2 are local variables. They live in the STACK frame for add().
        return n1 + n2; 
    }
}

public class MemoryDemo {
    public static void main(String[] args) { // 'main' frame pushed to STACK
        
        // 3. The Great Divide
        // 'obj1' is a Reference Variable living on the STACK.
        // 'new Calculator()' builds the physical object on the HEAP.
        // The JVM takes the HEAP memory address (e.g., 0x10A) and stores it in 'obj1'.
        Calculator obj1 = new Calculator();
        
        // 4. Object Independence
        // Creates a SECOND, entirely separate object on the HEAP.
        Calculator obj2 = new Calculator();
        
        // Changing the instance variable of the first object...
        obj1.num = 8;
        
        // ...has no effect on the second object.
        System.out.println(obj1.num); // Output: 8
        System.out.println(obj2.num); // Output: 5
        
    } // 'main' ends. The STACK is cleared. The JVM shuts down.
}

```

### 5. Quick-Scannable Summary Table

| Feature | The Stack Memory | The Heap Memory |
| --- | --- | --- |
| **Primary Use** | Method execution and short-term variables. | Storing Objects and long-term data. |
| **Data Types Stored** | Primitive local variables, Reference addresses. | Objects, Instance Variables (Class fields). |
| **Lifespan** | Temporary. Created when a method starts, destroyed when it ends. | Persistent. Stays alive as long as a reference points to it. |
| **Architecture** | LIFO (Last-In, First-Out) ordered blocks. | Unstructured, massive open pool of memory. |
| **Backend Danger** | Infinite loops / recursion cause `StackOverflowError`. | Creating too many massive objects causes `OutOfMemoryError`. |

This module kicks off the most critical topic for technical interviews and efficient backend design. Whether you are handling a batch of data vectors in a Machine Learning pipeline or grinding through algorithmic challenges on LeetCode, efficiently managing groups of data is a non-negotiable skill.

Here are your notes for Module 27.

---

