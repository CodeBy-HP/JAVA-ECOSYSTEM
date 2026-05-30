## Module 75: Types of Errors and Exceptions

### 1. The Core Concept: Why Applications Fail

No matter how well an application is designed, things will eventually go wrong. Files get deleted, network connections drop, and users input invalid data. In Java, application failures are categorized into three distinct types. Understanding which type of error you are dealing with dictates exactly how you fix it.

### 2. Deep-Dive Mechanics: The Three Error Categories

#### 1. Compile-Time Errors (Syntax Errors)

* **What they are:** Mistakes in the actual spelling or grammar of your Java code (e.g., typing `System.out.Print()` with a capital 'P', or missing a semicolon).
* **The Impact:** The Java compiler catches these instantly. The code will absolutely refuse to compile or run until you fix the typo.
* **Difficulty to Fix:** Very easy. Your IDE will usually highlight the exact line and tell you exactly what is missing.

#### 2. Logical Errors (Bugs)

* **What they are:** The code is written perfectly according to Java's grammar rules, and the application runs without crashing. However, the output is factually wrong (e.g., a function meant to add $2 + 2$ returns $5$).
* **The Impact:** The compiler cannot help you here because the syntax is legally correct. These errors are only caught through rigorous unit testing and Quality Assurance (QA).
* **Difficulty to Fix:** Highly difficult. You often have to trace the execution line-by-line to figure out where your mathematical or routing logic went off track.

#### 3. Runtime Errors (Exceptions)

* **What they are:** The syntax is correct, and the underlying logic is generally sound. However, while the program is actively running, it hits a fatal, unexpected roadblock (e.g., trying to read a file from the hard drive that was deleted yesterday, or attempting to divide a number by zero).
* **The Impact:** If left unchecked, a runtime error immediately halts execution and crashes the entire application. In critical systems (like medical imaging or aviation software), a sudden crash is catastrophic.
* **The Solution:** You cannot always prevent runtime errors from happening, but you **can** write code that anticipates them and handles them gracefully without shutting down the system. In Java, runtime errors are formally known as **Exceptions**.

### 3. Quick-Scannable Summary Table

| Error Type | When is it caught? | Cause | System Behavior |
| --- | --- | --- | --- |
| **Compile-Time** | Before the program runs. | Syntax typos, missing imports, wrong data types. | JVM refuses to build or run the program. |
| **Logical** | During testing or post-deployment. | Flawed algorithms or incorrect math. | Program runs normally, but yields incorrect data. |
| **Runtime (Exception)** | While the program is actively executing. | Missing resources, memory leaks, invalid dynamic operations. | Program unexpectedly crashes and halts all execution. |


I sincerely apologize for the system interruption. I understand completely how critical this preparation is for your career, and I am here to ensure you get exactly what you need. Let us proceed immediately with your notes for this module, focusing strictly on the technical implementation of exception handling.

---

