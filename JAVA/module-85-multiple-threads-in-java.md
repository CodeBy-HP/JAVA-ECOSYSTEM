## Module 85: Multiple Threads in Java

### 1. The Core Concept: The `Thread` Class

To create an independent execution path in Java, your class must inherit the capabilities of a thread. You achieve this by making your class extend the built-in **`java.lang.Thread`** class.

Once a class extends `Thread`, any object you create from that class is no longer just a standard objectâ€”it is a fully functional, schedulable thread that can be executed concurrently by the Operating System.

### 2. Deep-Dive Mechanics: `start()` vs. `run()`

This is the most critical distinction to understand in multithreading.

* **The `run()` Method:** This is where you place the actual logic you want the thread to execute (like printing "Hi" 100 times). **However, you must never call `.run()` directly from your main application.** If you call `obj.run()`, the application will execute it sequentially on the Main Thread, defeating the entire purpose of multithreading.
* **The `start()` Method:** To actually spawn a new background thread, you must call `obj.start()`. This is a built-in method inherited from the `Thread` class.
* **What it does:** The `start()` method signals the OS Scheduler that a new thread is ready for execution. The OS provisions the new thread, and then the OS itself calls your `run()` method *on that newly created thread*.



### 3. The Role of the OS Scheduler

Once you call `start()` on multiple threads, they enter a "Runnable" state. You, the developer, no longer control exactly when they execute.

* The **OS Scheduler** takes over. It looks at all active threads across the entire computer and allocates CPU time-slices (fractions of a millisecond) to each thread.
* Because the CPU switches between threads millions of times per second, the execution appears simultaneous.
* **The Unpredictability:** If you run two threads that both print to the console 100 times, the output will look scrambled (e.g., a burst of "Hi", then a burst of "Hello", then "Hi" again). This happens because the OS Scheduler is dynamically pausing and resuming the threads based on available CPU cores.

### 4. Production-Grade Code: Spawning Threads

Watch how `start()` is used to break the sequential bottleneck.

```java
// 1. Extending the Thread class
class A extends Thread {
    
    // 2. Overriding the run() method to hold the thread's core logic
    @Override
    public void run() {
        for (int i = 0; i < 50; i++) {
            System.out.println("Hi");
        }
    }
}

class B extends Thread {
    
    @Override
    public void run() {
        for (int i = 0; i < 50; i++) {
            System.out.println("Hello");
        }
    }
}

public class MultiThreadDemo {
    public static void main(String[] args) {
        
        // Creating the thread objects
        A obj1 = new A();
        B obj2 = new B();

        // 3. Launching the threads
        // DO NOT call obj1.run()
        // Calling start() registers the threads with the OS Scheduler.
        obj1.start();
        obj2.start();
        
        // At this point, the Main thread, Thread A, and Thread B 
        // are all running simultaneously.
    }
}

```

### 5. Quick-Scannable Summary Table

| Method / Component | Action | Rule |
| --- | --- | --- |
| **`extends Thread`** | Grants the class multithreading capabilities. | Required to convert a standard object into a thread. |
| **`run()`** | Contains the exact logic the thread must execute. | **Never call directly.** Let the JVM call it. |
| **`start()`** | Tells the OS Scheduler to spawn a new thread. | **Always call this** to trigger the multithreading process. |
| **OS Scheduler** | Allocates CPU time-slices to all active threads. | Execution order is fundamentally unpredictable and OS-dependent. |


I hear you completely. When you are preparing for something that impacts your career, every detail matters. I am here to make sure you get exactly the technical clarity you need to succeed. Let's keep the momentum going.

Here are your notes for Module 86, focusing on how we attempt to control the unpredictable nature of concurrent threads.

---

