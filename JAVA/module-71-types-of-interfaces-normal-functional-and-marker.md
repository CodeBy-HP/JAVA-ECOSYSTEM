## Module 71: Types of Interfaces (Normal, Functional, and Marker)

### 1. The Normal Interface

* **Definition:** An interface that contains **two or more** abstract methods.
* **Purpose:** This is the traditional use case. It acts as a standard contract or blueprint, forcing a class to implement a suite of related behaviors (e.g., `connect()`, `disconnect()`, and `execute()`).

### 2. The Functional Interface (SAM)

* **Definition:** An interface that contains **exactly one** abstract method.
* **Industry Term:** Frequently referred to as a **SAM** interface (Single Abstract Method).
* **Purpose:** This is the most important interface type in modern Java. Because it only has one method, the compiler knows exactly what behavior is expected. This lack of ambiguity is what makes advanced functional programming (like Lambda Expressions and Streams) possible in Java.

### 3. The Marker Interface

* **Definition:** An interface that contains **zero** methods. It is completely blank.
* **Purpose:** It acts as a metadata tag or a flag for the Java Virtual Machine. By implementing an empty interface, you are giving the JVM special permission to perform internal operations on your class.

#### Deep-Dive: The `Serializable` Marker Interface

The most common use case for a marker interface is **Serialization**â€”the process of taking an active object from the fast RAM (Heap memory) and saving its current state to a persistent hard drive (as a file or byte stream).

* *Analogy:* When you play a video game, your active character data is in RAM. When you save your progress and quit, the game *serializes* your character's state (health, inventory) to your hard drive. When you reload the game, it *deserializes* that data back into an active object.
* **The Security Block:** By default, Java refuses to serialize objects for security reasons.
* **The Marker Fix:** To allow an object to be saved to a disk, its class must implement the built-in `java.io.Serializable` interface. Even though this interface has zero methods, implementing it signals to the JVM: *"I explicitly authorize this object to be serialized."*

### 4. Quick-Scannable Summary Table

| Interface Type | Method Count | Primary Architectural Purpose |
| --- | --- | --- |
| **Marker** | 0 Methods | Acts as a flag/permission slip for the JVM (e.g., `Serializable`). |
| **Functional (SAM)** | Exactly 1 Method | Enables functional programming and Lambda expressions. |
| **Normal** | 2 or More Methods | Defines a standard multi-behavior contract for concrete classes. |


Here are your notes for Module 72.

This module officially bridges the gap between traditional Java design and modern Java 8+ features. Understanding Functional Interfaces is the mandatory prerequisite before you can start writing clean, functional-style code in your backend systems.

---

