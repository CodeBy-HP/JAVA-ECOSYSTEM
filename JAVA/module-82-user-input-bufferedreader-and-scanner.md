## Module 82: User Input (BufferedReader and Scanner)

### 1. The Core Concept: The `System` Class

We know that `System.out.println()` sends output to the console. Naturally, to take input, Java provides an object named **`System.in`**.

* However, `System.in.read()` is extremely low-level. It doesn't read numbers or wordsâ€”it reads raw ASCII byte values.
* If a user types the number `5`, `System.in.read()` will give you `53` (because 53 is the ASCII character code for the symbol '5').
* Furthermore, it only reads a single character at a time. To get around this limitation, developers used wrapper classes.

### 2. Deep-Dive Mechanics: The `BufferedReader` Approach (Pre-Java 1.5)

Before Java 1.5, taking robust input required a complex nesting of objects. You had to wrap the raw input stream into a reader, and then wrap that reader into a buffer.

1. **`InputStreamReader`:** Converts the raw bytes from `System.in` into characters.
2. **`BufferedReader`:** Collects those characters into a complete String (like `"55"`).
3. **`Integer.parseInt()`:** Takes that String and parses it into an actual integer you can do math with.

*Note on Resources:* Whenever you open an I/O stream (to the keyboard, a file, or a network), you are locking up an operating system resource. You must explicitly call `.close()` when you are done, or you will cause a memory leak.

### 3. Production-Grade Code: The Modern `Scanner` Approach

Introduced in Java 1.5, the `Scanner` class drastically simplified this process. It hides the complexity of bytes, readers, and parsing. You just hand it `System.in`, and it does the heavy lifting for you.

Notice how much cleaner the `Scanner` implementation is compared to the legacy `BufferedReader` approach.

```java
import java.io.BufferedReader;
import java.io.InputStreamReader;
import java.io.IOException;
import java.util.Scanner;

public class UserInputDemo {
    
    // We must duck or handle the IOException because reading from hardware can fail.
    public static void main(String[] args) throws IOException {
        
        System.out.println("Enter a number:");

        /* 
        // --- 1. The Legacy Way: BufferedReader ---
        // (Commented out, but useful for understanding the underlying mechanics)
        
        InputStreamReader in = new InputStreamReader(System.in);
        BufferedReader br = new BufferedReader(in);
        
        // BufferedReader reads a String, so we must parse it to an int manually.
        int num1 = Integer.parseInt(br.readLine());
        System.out.println("BufferedReader accepted: " + num1);
        
        // Critical: Must close the resource to prevent memory leaks.
        br.close(); 
        */


        // --- 2. The Modern Way: Scanner ---
        // Scanner wraps the input stream directly and handles the parsing internally.
        Scanner sc = new Scanner(System.in);
        
        // Scanner has specialized methods for different data types.
        int num2 = sc.nextInt(); 
        
        System.out.println("Scanner accepted: " + num2);
        
        // Still highly recommended to close the Scanner resource.
        sc.close(); 
    }
}

```

### 4. Quick-Scannable Summary Table

| Method / Class | How it Works | Primary Drawback |
| --- | --- | --- |
| **`System.in.read()`** | Reads exactly one ASCII character code at a time. | Highly impractical for reading whole numbers or sentences. |
| **`BufferedReader`** | Reads full lines of text as Strings. | Verbose setup. Requires manual parsing (`Integer.parseInt()`). |
| **`Scanner`** | Wraps `System.in` and offers type-specific methods (like `.nextInt()`). | Modern industry standard for basic console applications. |


When your multi-agent platforms or RAG pipelines connect to databases, read files, or open network APIs, they claim system resources. If an exception crashes your code *before* you explicitly close those connections, you create memory leaks and lock up the system.

This module covers how to guarantee that your resources are always closed safely, no matter what goes wrong.

---

