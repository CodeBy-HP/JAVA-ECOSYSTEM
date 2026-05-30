## Module 93: The Map Interface (HashMap and HashTable)

### 1. The Core Concept: Key-Value Pairs

The `Map` interface is completely separate from the `Collection` interface, though it is part of the broader Java Collections Framework. It does not store single values; it stores data in pairs.

* **The Key:** The unique identifier (e.g., a username, an email, a student ID).
* **The Value:** The data associated with that identifier (e.g., the user profile object, an age, a bank balance).

### 2. Deep-Dive Mechanics: Map Rules

* **Keys must be unique:** A Map functions exactly like a real-world dictionary. You cannot have two definitions for the exact same word in the same entry. If you add a Key that already exists, the Map will overwrite the old Value with the new Value.
* *Architectural Note:* Because keys must be unique, the keys in a Map are actually stored internally as a **Set**.


* **Values can be duplicated:** Multiple different students (Keys) can all get a score of `100` (Values).

### 3. Deep-Dive Mechanics: `HashMap` vs. `HashTable`

There are two primary implementations of the `Map` interface.

* **`HashMap`:** The industry standard. It is incredibly fast for looking up values. However, it is **not thread-safe**. If multiple background threads try to modify the HashMap simultaneously, it will corrupt the data.
* **`HashTable`:** The older legacy version. It functions exactly like a HashMap, but it is **synchronized**. If multiple threads try to access it, the HashTable locks the door, forcing threads to take turns. It is thread-safe, but significantly slower.

### 4. Production-Grade Code

Notice the use of `.put()` instead of `.add()`, and the use of the `<String, Integer>` Generics to define both the Key type and the Value type.

```java
import java.util.Map;
import java.util.HashMap;

public class MapDemo {
    public static void main(String[] args) {
        
        // Defining a Map where the Key is a String and the Value is an Integer.
        Map<String, Integer> students = new HashMap<>();

        // 1. Adding Data (Using .put)
        students.put("Naveen", 56);
        students.put("Harsh", 23);
        students.put("Sushil", 67);
        students.put("Kiran", 92);

        // 2. Overwriting Data
        // Because "Harsh" already exists, this overwrites his score from 23 to 45.
        students.put("Harsh", 45); 

        // 3. Direct Lookup
        // Maps allow instant O(1) lookups without having to search through an array.
        int navScore = students.get("Naveen");
        System.out.println("Naveen's Score: " + navScore);


        // --- 4. Iterating over a Map ---
        System.out.println("\nAll Student Records:");
        
        // We cannot loop over a Map directly. 
        // We must extract the Keys as a Set first using .keySet().
        for (String key : students.keySet()) {
            
            // For each Key, we fetch its corresponding Value.
            System.out.println(key + " : " + students.get(key));
        }
    }
}

```

### 5. Quick-Scannable Summary Table

| Method / Concept | Action | Note |
| --- | --- | --- |
| **`put(key, value)`** | Adds a new entry, or overwrites if the key exists. | Replaces the `.add()` method used in Lists/Sets. |
| **`get(key)`** | Fetches the specific value tied to that key. | Incredibly fast lookup. Returns `null` if key doesn't exist. |
| **`keySet()`** | Returns a `Set` containing all the unique keys. | Necessary for looping through a Map's contents. |
| **`HashMap`** | Non-synchronized implementation. | Fast. Default choice for single-threaded applications. |
| **`HashTable`** | Synchronized implementation. | Slower. Safe for multithreaded (concurrent) environments. |

Here are your notes for Module 94.

This module addresses a critical requirement in any application: **Sorting Data**.

When you ask the Collection API to sort a list of numbers or text, it naturally knows how to do it (e.g., 1 comes before 2, 'A' comes before 'B'). But if you ask it to sort a list of custom `Student` objects, the JVM panics. Should it sort by age? By name? By ID?

You have to tell Java exactly how to compare your custom objects. You do this using **Comparators** and **Comparables**.

---

