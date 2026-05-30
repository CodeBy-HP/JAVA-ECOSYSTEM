## Module 37: The static Keyword and Shared Memory

### 1. The Core Concept: Class Ownership vs. Object Ownership

Up to this point, every variable we have created inside a class has been an **Instance Variable**. This means the variable physically belongs to the Object (the instance). If you create 100 objects, the JVM builds 100 completely separate copies of that variable in the Heap.

When you declare a variable as **static**, you completely change its ownership. A static variable belongs to the **Class itself**, not to any individual object.

* The JVM creates exactly **one single copy** of a static variable in a special shared memory area.
* Every single object created from that class points to that exact same shared variable.

### 2. Deep-Dive Mechanics: The Shared State

#### The Global Update Effect

Because all objects share the exact same physical memory address for a static variable, changing it through one object instantly changes it for all of them. If Agent1 changes a static variable, Agent2 will immediately see the new value.

#### The Syntax Rule: Access via Class Name

While Java technically allows you to access a static variable using an object reference (e.g., obj1.name), doing so is considered a severe anti-pattern and your IDE will flag it with a warning.

* **The Bad Way:** obj1.name = "Smartphone"; (This implies the name belongs to obj1, which is confusing to read).
* **The Enterprise Standard:** Mobile.name = "Smartphone"; (This makes it instantly clear to any other engineer that name is a globally shared property).

### 3. Production-Grade Code: Instance vs. Static

```java
class Mobile {
    // 1. Instance Variables (Unique per object)
    // Every time you call 'new Mobile()', the JVM carves out fresh memory for these.
    String brand;
    int price;

    // 2. Static Variable (Shared globally)
    // The JVM allocates memory for this exactly ONCE when the class is loaded.
    static String category = "Smartphone"; 

    public void showDetails() {
        // Instance methods are allowed to read static variables.
        System.out.println(brand + " | $" + price + " | Type: " + category);
    }
}

public class StaticDemo {
    public static void main(String[] args) {
        
        Mobile phone1 = new Mobile();
        phone1.brand = "Apple";
        phone1.price = 1500;

        Mobile phone2 = new Mobile();
        phone2.brand = "Samsung";
        phone2.price = 1200;

        // 3. The Global Update
        // We change the static variable using the CLASS NAME, not the object.
        Mobile.category = "Legacy Phone"; 

        // Both objects now reflect the exact same updated category.
        phone1.showDetails(); // Apple | $1500 | Type: Legacy Phone
        phone2.showDetails(); // Samsung | $1200 | Type: Legacy Phone
    }
}

```

### 4. Quick-Scannable Summary Table

| Feature | Instance Variables | Static Variables |
| --- | --- | --- |
| **Declaration** | String brand; | static String category; |
| **Ownership** | Belongs to the specific Object (Instance). | Belongs to the Class blueprint. |
| **Memory Allocation** | Created in the Heap multiple times (once per object). | Created exactly once in shared memory. |
| **Access Syntax** | objectName.variable (e.g., phone1.brand) | ClassName.variable (e.g., Mobile.category) |
| **Modification** | Changing it only affects that single object. | Changing it instantly affects all objects. |


Here are your notes for Module 38.

This module answers one of the most famous Java interview questions: *"Why is the main method static?"* It also establishes the strict rules about how static and non-static memory areas interact.

---

