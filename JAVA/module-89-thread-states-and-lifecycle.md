## Module 89: Thread States and Lifecycle

### 1. The Five Core States

A Java thread operates within a strict lifecycle. It can only exist in one of the following states at any given millisecond:

* **New:** The thread object has been instantiated in memory (`Thread t1 = new Thread();`), but the `start()` method has not yet been invoked. The operating system is not yet aware of the thread.
* **Runnable:** The `start()` method has been called. The thread is fully initialized and waiting for the OS Scheduler to allocate CPU time. It is ready to execute, but currently paused in the processing queue.
* **Running:** The OS Scheduler has allocated a time slice, and the CPU is actively executing the instructions inside the thread's `run()` method.
* **Waiting / Blocked:** The thread is temporarily suspended and cannot proceed. This occurs when the thread intentionally pauses itself (e.g., using `Thread.sleep()` or `wait()`), or when it is blocked waiting for a locked resource (e.g., attempting to enter a `synchronized` block that another thread currently occupies).
* **Dead (Terminated):** The `run()` method has successfully completed its execution, or an unhandled exception has forcefully crashed the thread. A dead thread cannot be restarted; invoking `start()` on a dead thread will throw an `IllegalThreadStateException`.

### 2. State Transition Triggers

Threads shift between these states based on explicit Java method calls and automated interventions by the operating system.

* **`start()`:** Transitions a thread from **New** to **Runnable**.
* **OS Scheduler:** Dynamically transitions a thread between **Runnable** and **Running**. This allocation process is entirely out of the developer's direct control.
* **`sleep(ms)` or `wait()`:** Transitions a thread from **Running** into the **Waiting** state.
* **`notify()` or `notifyAll()`:** Transitions a thread from **Waiting** back to **Runnable** (it does not go directly to Running). The thread must wait in the queue for the OS Scheduler to pick it up again.
* **`stop()`:** Forcibly transitions a thread to the **Dead** state. *(Note: This method is highly deprecated in modern Java as it abruptly releases resource locks and causes severe data corruption. Threads must be allowed to terminate naturally by completing their `run()` logic.)*

### 3. The `wait()` and `notify()` Cycle

While `sleep()` is a simple time-based pause, `wait()` and `notify()` are critical for inter-thread communication.

If Thread A requires data that Thread B is currently fetching, Thread A can call `wait()` to suspend its execution. Once Thread B finishes retrieving the data, it calls `notify()`, which signals the JVM to wake Thread A and move it back into the **Runnable** queue so it can resume processing with the required data.

---

### State Transition Summary

| Current State | Trigger Action | Resulting State |
| --- | --- | --- |
| **New** | `t1.start()` is invoked. | **Runnable** |
| **Runnable** | OS Scheduler allocates CPU time. | **Running** |
| **Running** | `sleep()`, `wait()`, or Blocked by I/O. | **Waiting / Blocked** |
| **Waiting** | Sleep timer expires or `notify()` is invoked. | **Runnable** |
| **Running** | The `run()` method finishes execution. | **Dead** |


Here are your notes for Module 90.

This module introduces a pivotal concept in backend engineering: **The Collection API**. When you are building real-world applications (like a social media feed or an e-commerce cart), you rarely know exactly how many items you need to store in advance. Static arrays are no longer sufficient.

---

