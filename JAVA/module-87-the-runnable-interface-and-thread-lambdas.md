## Module 87: The `Runnable` Interface and Thread Lambdas

### 1. The Inheritance Bottleneck

In Java, a class can only extend **one** parent class.
If you declare `class A extends Thread`, class `A` is permanently locked. It cannot inherit business logic or properties from any other class (e.g., `class A extends MachineLearningModel` becomes impossible).

### 2. The Solution: `implements Runnable`

To preserve your ability to extend other classes, you should implement the `java.lang.Runnable` interface instead.

* **The Blueprint:** The `Runnable` interface contains exactly one abstract method: `run()`.
* **The Execution Shift:** Because your class is now just a `Runnable` and not an actual `Thread`, it does not possess the `start()` method. You must create a dedicated `Thread` object, pass your `Runnable` instance into its constructor, and then call `start()` on the `Thread` itself.

### 3. Production-Grade Code: The Lambda Evolution

Because `Runnable` is a Functional Interface (it has exactly one method), it is the perfect candidate for Lambda expressions. You do not even need to create separate concrete classes for your threads.

Watch how the implementation evolves from verbose to highly optimized.

#### Phase 1: Anonymous Inner Class

Instead of creating a dedicated `class A implements Runnable`, we instantiate the interface directly on the fly.

```java
public class RunnableDemo {
    public static void main(String[] args) {
        
        // Instantiating the interface using an Anonymous Inner Class
        Runnable obj1 = new Runnable() {
            @Override
            public void run() {
                for (int i = 0; i < 5; i++) {
                    System.out.println("Hi");
                }
            }
        };

        // Passing the Runnable into a new Thread
        Thread t1 = new Thread(obj1);
        t1.start();
    }
}

```

#### Phase 2: The Lambda Expression

Since the compiler knows `Runnable` only requires the `run()` method, we can strip away the boilerplate class definition and method signature entirely.

```java
public class LambdaThreadDemo {
    public static void main(String[] args) {
        
        // The ultimate reduction using a Lambda expression
        Runnable obj1 = () -> {
            for (int i = 0; i < 5; i++) {
                System.out.println("Hi");
                try { Thread.sleep(10); } catch (InterruptedException e) {}
            }
        };

        Runnable obj2 = () -> {
            for (int i = 0; i < 5; i++) {
                System.out.println("Hello");
                try { Thread.sleep(10); } catch (InterruptedException e) {}
            }
        };

        // Launching the threads
        Thread t1 = new Thread(obj1);
        Thread t2 = new Thread(obj2);

        t1.start();
        try { Thread.sleep(2); } catch (InterruptedException e) {}
        t2.start();
    }
}

```

### 4. Quick-Scannable Summary Table

| Implementation | Syntax | Architectural Advantage / Disadvantage |
| --- | --- | --- |
| **Class Extension** | `class A extends Thread` | **Disadvantage:** Blocks the class from extending any other parent class. |
| **Interface Implementation** | `class A implements Runnable` | **Advantage:** Frees up the inheritance tree so the class can extend other business logic. |
| **Lambda Expression** | `Runnable r = () -> { ... };` | **Advantage:** The most concise, modern approach. Eliminates the need to declare extra classes. |


Here are your notes for Module 88.

Multithreading makes your application incredibly fast, but it also makes it incredibly dangerous. If multiple threads attempt to modify the exact same piece of data at the exact same millisecond, the application doesn't crashâ€”it does something worse. It silently corrupts your data.

This is known as a **Race Condition**. This module covers how to identify and prevent this architectural flaw.

---

