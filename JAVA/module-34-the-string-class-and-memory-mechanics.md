## Module 34: The String Class and Memory Mechanics

### 1. The Core Concept: Strings are Objects

When we worked with numbers, we used primitive data types like int or double. Primitives are extremely basic memory blocks; they only hold a value and have absolutely no built-in behaviors (methods).

A **String** in Java is a sequence of characters enclosed in double quotes ("text").

* **The Big Difference:** String is not a primitive type; it is a full-fledged **Class** built into Java. You can tell this immediately because, following Java naming conventions, it starts with a capital 'S'.
* Because String is a class, every string you create is an **Object** stored in the Heap memory, and it comes packed with dozens of built-in methods to manipulate its data.

### 2. Deep-Dive Mechanics: Instantiation

Because String is a class, the technically correct way to create a String object is to use the new keyword, just like we did with the Calculator and Student classes.

* String name = new String("Naveen");

However, because developers use Strings millions of times per application, the Java architects created a special shortcut. You can create a String object simply by assigning a text literal directly to a variable. This bypasses the need to type new String().

* String name = "Naveen"; (This is the absolute industry standard).

**Memory Mapping:**
Regardless of which syntax you use, the memory architecture remains the same:

1. The reference variable (name) is created on the **Stack**.
2. The actual text data ("Naveen") is physically built inside an object in the **Heap**.
3. The Stack variable points to the memory address of the Heap object.

### 3. Production-Grade Code: String Operations

Because Strings are objects, they contain methods you can call using the dot (.) operator. Additionally, Java makes a special exception for Strings: they are the *only* objects in the language that support the mathematical + operator.

```java
public class StringDemo {
    public static void main(String[] args) {
        
        // 1. Instantiation (The Standard Way)
        String firstName = "Harsh";
        String lastName = "Patel";
        
        // 2. Concatenation using the '+' Operator
        // The JVM sees a String and converts the '+' from math into glue.
        String fullName = firstName + " " + lastName;
        System.out.println("Welcome, " + fullName);
        
        // 3. Concatenation using the Object Method
        // This achieves the exact same result as above.
        String formalName = lastName.concat(", ").concat(firstName);
        System.out.println("Directory Listing: " + formalName);
        
        // 4. Fetching Characters
        // Strings, exactly like Arrays, are Zero-Indexed.
        // To get the first letter of "Harsh", we ask for index 0.
        char firstInitial = firstName.charAt(0);
        System.out.println("First Initial: " + firstInitial);
        
        // 5. HashCode
        // Every object in Java generates a unique identifier based on its data.
        System.out.println("Memory Hash: " + firstName.hashCode());
        
    }
}

```

### 4. Quick-Scannable Summary Table

| Concept / Method | Syntax Example | Backend Behavior |
| --- | --- | --- |
| **Object Declaration** | String s = "Text"; | Automatically builds an object in the Heap memory. |
| **Concatenation (+)** | "Hi " + name | Glues strings together. (Unique to the String class). |
| **.concat()** | s1.concat(s2) | The strict method equivalent of the + operator. |
| **.charAt(index)** | name.charAt(2) | Returns the specific char at the given zero-indexed position. |
| **.hashCode()** | name.hashCode() | Returns an integer representing the object's internal memory identity. |


Here are your notes for Module 35.

Understanding this specific memory architecture is an absolute prerequisite for passing technical interviews. In competitive programming and backend system design, mishandling String memory is the number one cause of Time Limit Exceeded (TLE) errors and server memory bloat.

---

