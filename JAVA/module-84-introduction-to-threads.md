## Module 84: Introduction to Threads

### 1. The Core Concept: Multitasking vs. Multithreading

To understand threads, you must first distinguish between how an Operating System (OS) handles software and how a single piece of software handles its own logic.

* **Multitasking (OS Level):** The ability of the OS to run entirely different applications at the same time. You can have your code editor, a web browser, and a music player all open at once. The OS achieves this by rapidly sharing CPU time slices across these distinct processes.
* **Multithreading (Application Level):** The ability of a *single* application to perform multiple operations at the exact same time. Instead of waiting for one task to finish before starting the next, the application splits its workload into independent, concurrent paths of execution.

### 2. Deep-Dive Mechanics: What is a Thread?

A **Thread** is the absolute smallest, most fundamental unit of processing that can be scheduled by an operating system.

When you run a Java application, the JVM automatically creates one primary thread (the `main` thread) to execute your code from top to bottom. However, you can manually spawn additional threads to handle background work.

* **Lightweight:** Unlike entirely separate OS processes, threads are lightweight. Spinning up a new thread takes very little CPU overhead.
* **Shared Resources:** All threads within the same Java application share the exact same memory space (the Heap). This allows them to easily access and modify the same variables and objects, which makes them fast, but also introduces the risk of data collisions if not managed carefully.

### 3. Real-World Architectural Examples

* **Code Editors (IDE):** When you type code, one thread registers your keystrokes to display the text immediately, while a separate background thread continuously scans that new text to underline syntax errors in red. If this was a single thread, the editor would freeze every time you typed a character while it checked for errors.
* **Video Games:** One thread renders the 3D graphics to your screen, a second thread calculates the physics of the character movements, and a third thread streams the background music. All of this must happen concurrently to maintain a smooth 60 Frames Per Second (FPS).

### 4. Quick-Scannable Summary Table

| Concept | Scope | Behavior |
| --- | --- | --- |
| **Multitasking** | Operating System | Managing multiple, entirely separate software applications concurrently. |
| **Multithreading** | Single Application | Dividing one program's logic into multiple, simultaneous execution paths. |
| **Thread** | The CPU / OS | The smallest unit of execution. Shares memory resources with other threads in the same program. |


Here are your notes for Module 85.

When you run a standard Java application, the JVM creates exactly one thread: the **Main Thread**. This thread reads your code from top to bottom, one line at a time. If it encounters a method containing a loop that runs 10,000 times, the Main Thread will be completely blocked until that loop finishes. No other code can execute.

To prevent this bottleneck, you must spawn additional, independent threads to run parallel logic. This module covers how to transition from sequential execution to parallel execution.

---

