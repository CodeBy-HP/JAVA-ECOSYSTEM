## Module 88: Race Conditions and Thread Synchronization

### 1. The Core Concept: The Danger of Mutation

**Mutation** means changing the value of a variable (e.g., `count++`).

* Mutation is perfectly safe when you only have one thread running.
* However, when you mix mutation with multithreading, you create a volatile environment.

If Thread A and Thread B are both trying to increment a shared `count` variable simultaneously, they can collide.

### 2. Deep-Dive Mechanics: How Data Corruption Happens

Let's analyze what the JVM actually does when it sees the code `count++`:

1. **Read:** Get the current value of `count`.
2. **Add:** Add `1` to that value.
3. **Write:** Save the new value back into memory.

**The Race Condition Scenario:**
Assume `count` is currently `5`.

* **Thread A** reads the value `5`.
* *Before Thread A can add to it*, the OS pauses Thread A and hands the CPU to **Thread B**.
* **Thread B** reads the value `5`.
* **Thread B** adds `1` and writes `6` to memory.
* The OS hands the CPU back to **Thread A**.
* **Thread A** remembers reading `5`. It adds `1` and writes `6` to memory.

Both threads executed `count++`, but the final value in memory is `6` instead of `7`. A completely silent logic failure has occurred. If a bank processes two withdrawals at the exact same millisecond and a race condition occurs, the user gets double the money, but their balance is only deducted once.

### 3. Deep-Dive Mechanics: The `join()` Method

If your Main thread spawns Thread A and Thread B to do calculations, the Main thread does not automatically wait for them to finish. It will instantly execute the next line of code (like printing the final count), often before the background threads have even started doing their math.

* **Solution:** You use the **`join()`** method. By calling `t1.join();` and `t2.join();`, you force the Main thread to freeze in place and wait until both background threads have completely finished their tasks before continuing.

### 4. Production-Grade Code: The `synchronized` Keyword

To prevent a Race Condition, you must make the critical method **Thread-Safe**.

You do this by adding the **`synchronized`** keyword to the method signature.

* **What it does:** It creates a lock on the method. If Thread A enters the method, it locks the door behind it. If Thread B tries to call the method, it is forced to wait outside until Thread A finishes and unlocks the door. This guarantees that the `count++` operation happens sequentially and safely, even in a multithreaded environment.

```java
class Counter {
    int count = 0;

    // 1. Thread Synchronization
    // The 'synchronized' keyword prevents two threads from executing this logic
    // at the exact same time. It eliminates the Race Condition.
    public synchronized void increment() {
        count++;
    }
}

public class RaceConditionDemo {
    public static void main(String[] args) throws InterruptedException {
        
        Counter c = new Counter();

        // Thread A's logic: Call increment() 10,000 times
        Runnable obj1 = () -> {
            for (int i = 0; i < 10000; i++) { c.increment(); }
        };

        // Thread B's logic: Call increment() 10,000 times
        Runnable obj2 = () -> {
            for (int i = 0; i < 10000; i++) { c.increment(); }
        };

        Thread t1 = new Thread(obj1);
        Thread t2 = new Thread(obj2);

        t1.start();
        t2.start();

        // 2. Joining the Threads
        // If we don't call join(), the Main thread will print the count right now 
        // while it is still around 0 or 1.
        // join() forces Main to wait for t1 and t2 to finish their 10,000 loops.
        t1.join();
        t2.join();

        // 3. The Result
        // Without 'synchronized', this might print 14,352.
        // With 'synchronized', it will ALWAYS print 20,000.
        System.out.println("Final Count: " + c.count); 
    }
}

```

### 5. Quick-Scannable Summary Table

| Concept | The Problem | The Solution |
| --- | --- | --- |
| **Race Condition** | Multiple threads corrupting shared data by overwriting each other simultaneously. | Add the `synchronized` keyword to the modifying method. |
| **Thread Desync** | The Main thread printing the final answer before the background threads have finished calculating it. | Call `.join()` on the background threads before printing the result. |

Understanding the state lifecycle of a thread is critical when architecting concurrent backend systems. A thread is not continuously executing; it transitions through multiple distinct states controlled by the Java Virtual Machine (JVM) and the host operating system scheduler.

---

