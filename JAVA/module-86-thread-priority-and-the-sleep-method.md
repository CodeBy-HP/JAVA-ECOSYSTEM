## Module 86: Thread Priority and the `sleep()` Method

### 1. The Core Concept: Suggesting vs. Controlling

When you start multiple threads, they race to the CPU. The **OS Scheduler** takes complete control over which thread executes at any given millisecond. Because CPUs are incredibly fast, one thread might execute its loop 100 times before the second thread even wakes up.

You cannot *force* the OS scheduler to alternate threads perfectly, but you can use two mechanisms to influence its behavior:

1. **Priority:** Asking the OS to favor one thread over another.
2. **Sleep:** Forcing a thread to temporarily pause, giving the other threads a chance to catch up.

### 2. Deep-Dive Mechanics: Thread Priority

Every thread in Java has a priority level represented by an integer from 1 to 10.

* `1` is the Minimum Priority (`Thread.MIN_PRIORITY`).
* `5` is the Default/Normal Priority (`Thread.NORM_PRIORITY`).
* `10` is the Maximum Priority (`Thread.MAX_PRIORITY`).

You can check a thread's priority using `obj.getPriority()` and change it using `obj.setPriority(10)`.

* **The Catch:** Priority is strictly a *suggestion*. The OS scheduler evaluates priorities, but depending on its underlying algorithm (which varies between Windows, macOS, and Linux), it may completely ignore your suggestion to prevent low-priority threads from starving.

### 3. Deep-Dive Mechanics: Thread Sleep

If you want two threads to take turns (e.g., printing "Hi", then "Hello", then "Hi"), priority won't cut it. You need to artificially slow them down.

By calling **`Thread.sleep(10)`**, you force the current thread to halt execution for exactly 10 milliseconds.

* **The Exception Rule:** The `sleep()` method throws a checked exception called `InterruptedException`. (What if the OS forcibly wakes the thread up early or terminates it?). Because it is a checked exception, the Java compiler forces you to wrap every `Thread.sleep()` call in a `try-catch` block.

### 4. Production-Grade Code: Attempting Synchronization

Notice how we use `Thread.sleep()` in both classes. When Thread A prints "Hi", it goes to sleep. Because Thread A is asleep, the OS immediately hands the CPU to Thread B, which prints "Hello" and then goes to sleep itself.

```java
class A extends Thread {
    public void run() {
        for (int i = 0; i < 5; i++) {
            System.out.println("Hi");
            try {
                // Pause this thread for 10 milliseconds
                Thread.sleep(10);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
}

class B extends Thread {
    public void run() {
        for (int i = 0; i < 5; i++) {
            System.out.println("Hello");
            try {
                // Pause this thread for 10 milliseconds
                Thread.sleep(10);
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }
}

public class ThreadControlDemo {
    public static void main(String[] args) {
        A obj1 = new A();
        B obj2 = new B();

        // Suggesting that the OS should favor Thread B (Hello)
        obj2.setPriority(Thread.MAX_PRIORITY);

        obj1.start();
        
        // Minor offset sleep on the Main thread to ensure Thread A starts slightly 
        // ahead of Thread B, preventing them from clashing at the exact same millisecond.
        try { Thread.sleep(2); } catch (InterruptedException e) {}
        
        obj2.start();
    }
}

```

### 5. Quick-Scannable Summary Table

| Method | Purpose | Key Constraint / Rule |
| --- | --- | --- |
| **`getPriority()`** | Returns the current priority (`1` to `10`). | Default is always `5` unless inherited differently. |
| **`setPriority(int)`** | Suggests CPU preference to the OS. | It is a *request*, not a command. The OS can ignore it. |
| **`Thread.sleep(ms)`** | Forces the thread into a "Waiting" state. | **Must** be wrapped in a `try-catch` to handle `InterruptedException`. |

Here are your notes for Module 87.

When building concurrent architectures like multi-agent systems, rigid class hierarchies create severe bottlenecks. Relying on `extends Thread` locks your design. This module demonstrates the industry-standard approach to multithreading: utilizing the `Runnable` interface alongside modern Lambda expressions.

---

