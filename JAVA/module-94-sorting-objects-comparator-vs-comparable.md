## Module 94: Sorting Objects (Comparator vs. Comparable)

### 1. The Core Concept: The `Collections` Utility Class

The `Collections` class (with an 's') provides a static method called `.sort()`.
If you have a list of integers, it's trivial:

```java
List<Integer> nums = new ArrayList<>(Arrays.asList(43, 31, 72, 29));
Collections.sort(nums); // Sorts naturally: [29, 31, 43, 72]

```

### 2. Deep-Dive Mechanics: The `Comparator` Interface

What if you don't want the natural order? What if you want to sort numbers based on their *last digit* instead of their full value?

You can pass a **`Comparator`** into the sort method. A Comparator is a standalone set of instructions that tells the JVM exactly how to compare two elements.

* **The Logic:** The interface requires you to implement the `compare(Object i, Object j)` method.
* **The Return Value Rule:** * If you return `1` (or any positive number), the JVM will **swap** the two elements.
* If you return `-1` (or any negative number), the JVM will **not swap** them.



### 3. Deep-Dive Mechanics: The `Comparable` Interface

While a `Comparator` is a separate set of instructions passed in from the outside, **`Comparable`** is a trait built directly into your class.

If you make your `Student` class implement `Comparable`, you are giving every `Student` object the native ability to compare itself against another `Student`.

* **The Logic:** The interface requires you to implement the `compareTo(Object that)` method.
* Instead of looking at two outside variables (`i` and `j`), you compare the current object (`this`) against the other object (`that`).

### 4. Production-Grade Code: Implementing Both Strategies

Notice how a `Comparator` can be beautifully reduced to a single-line Lambda expression because it is a Functional Interface.

```java
import java.util.List;
import java.util.ArrayList;
import java.util.Collections;
import java.util.Comparator;

// 1. Implementing Comparable (Native Sorting)
// By implementing Comparable, we define the "Default" way to sort Students.
class Student implements Comparable<Student> {
    int age;
    String name;

    public Student(int age, String name) {
        this.age = age;
        this.name = name;
    }

    // Defining the default sort logic (e.g., sort by age)
    @Override
    public int compareTo(Student that) {
        // If THIS student is older than THAT student, swap them.
        if (this.age > that.age) return 1; 
        else return -1;
    }

    public String toString() { return name + " (" + age + ")"; }
}

public class SortingDemo {
    public static void main(String[] args) {
        
        List<Student> studs = new ArrayList<>();
        studs.add(new Student(21, "Naveen"));
        studs.add(new Student(12, "John"));
        studs.add(new Student(20, "Kiran"));

        // 2. Using Comparable (The Default Sort)
        // Because Student implements Comparable, the JVM knows to sort by age automatically.
        Collections.sort(studs);
        System.out.println("Sorted Naturally (by Age): " + studs);


        // 3. Using a Comparator (Overriding the Default Sort)
        // What if we suddenly want to sort by Name length instead of Age?
        // We write a custom Comparator using a Lambda expression to override the default.
        Comparator<Student> nameLengthSort = (s1, s2) -> 
            s1.name.length() > s2.name.length() ? 1 : -1;

        Collections.sort(studs, nameLengthSort);
        System.out.println("Sorted by custom Comparator (Name Length): " + studs);
    }
}

```

### 5. Quick-Scannable Summary Table

| Concept | Location | Interface Method | Best Use Case |
| --- | --- | --- | --- |
| **`Comparable`** | Written *inside* your custom class. | `compareTo(Object)` | To define the permanent, default sorting behavior of your object (e.g., IDs are always sorted numerically). |
| **`Comparator`** | Passed externally into the `.sort()` method. | `compare(Obj 1, Obj 2)` | To sort data on the fly using temporary or highly specific business logic (e.g., sorting by name length). |


Here are your notes for Module 95.

As your projects scale, writing loops to filter, modify, and accumulate data manually becomes incredibly verbose. In modern enterprise applications, developers rarely use standard `for` loops to process large datasets. Instead, they use a declarative approach.

This module introduces the transition from imperative loops to modern Java **Streams**.

---

