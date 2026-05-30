## Module 21: Object-Oriented Programming (OOP) Foundations

### 1. The Core Concept: Modeling the Business

Procedural programming (which you have written so far with simple `main` methods) executes instructions from top to bottom. As an application grows, this becomes unmanageable.

**Object-Oriented Programming (OOP)** is an architectural paradigm where you build a software system by modeling it after real-world entities. Instead of writing a single massive script to handle a banking system, you create distinct digital "Objects" (e.g., a `User`, a `BankAccount`, a `Transaction`).

These objects interact with each other to process the business logic. This modularity is what makes enterprise backend systems secure, testable, and maintainable.

### 2. Deep-Dive Mechanics: State, Behavior, and Blueprints

In Java, an Object is defined by two fundamental characteristics:

#### 1. Properties (The "State")

What an object *knows* about itself. In backend terminology, this is called the **State**.

* It represents the data the object holds at any given exact moment.
* *Implementation:* State is stored in variables (fields) inside the object. For a `BankAccount` object, the state would be variables like `accountNumber`, `ownerName`, and `currentBalance`.

#### 2. Behaviors (The "Methods")

What an object *does*. In backend terminology, these are called **Methods**.

* These are the functions that allow the object to modify its own State or interact with other objects.
* *Implementation:* For a `BankAccount` object, the behaviors would be methods like `depositMoney()`, `withdrawMoney()`, or `checkBalance()`.

#### The Class vs. The Object (The JVM Factory)

You do not code an object directly. You code a **Class**.

* **The Class:** The blueprint or template. It is a text file that dictates exactly what properties and behaviors a certain type of object *will* have.
* **The Object (Instance):** The physical realization of that blueprint in the server's RAM.
* **The JVM's Role:** When the application is running, you ask the JVM to build an object based on your Class blueprint. The JVM reads the bytecode and reserves physical Heap Memory to create a living "Instance" of that object. You can use one Class blueprint to instruct the JVM to build thousands of unique objects.

### 3. Production-Grade Code: Defining a Class

Here is how a backend engineer structures a Class to represent a business entity. (The next module will show how to actually command the JVM to build it).

```java
// 1. The Blueprint (Class)
// This does not create an object; it defines the rules for future objects.
public class BankAccount {

    // 2. The Properties (State)
    // Variables that hold the data for whoever this specific account belongs to.
    String ownerName;
    double currentBalance;
    int accountNumber;

    // 3. The Behavior (Methods)
    // The logic that acts upon the State.
    public void depositMoney(double amount) {
        currentBalance += amount;
        System.out.println("Deposited: " + amount);
    }

    public void displayBalance() {
        System.out.println(ownerName + "'s balance is: $" + currentBalance);
    }
}

```

### 4. Quick-Scannable Summary Table

| Terminology | OOP Philosophy | Backend Implementation | Example (E-Commerce) |
| --- | --- | --- | --- |
| **Class** | The blueprint or design. | The `.java` file containing definitions. | `class ShoppingCart { }` |
| **Object** | The physical creation. | An **Instance** residing in JVM Heap Memory. | The specific cart for User ID 502. |
| **Property** | What the object *knows*. | **State** (Variables / Fields). | `int totalItems; double cartValue;` |
| **Behavior** | What the object *does*. | **Methods** (Functions). | `checkout(); addItem();` |

Here are your notes for Module 22.

This is the exact moment where backend engineering truly begins. Everything you write from now on will rely on creating Classes and building Objects in memory.

I have expanded on the explanation of the `new` keyword and JVM memory allocation because understanding how your server's RAM fills up is a core responsibility for backend developers.

---

