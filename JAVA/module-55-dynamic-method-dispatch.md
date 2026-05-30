## Module 55: Dynamic Method Dispatch

### 1. The Core Concept: The Parent Reference, Child Object

Up to this point, whenever we created an object, the reference variable type on the left side of the equals sign exactly matched the object type on the right side.

* `Human obj = new Human();`
* `Calc obj = new Calc();`

**Dynamic Method Dispatch** leverages a fundamental rule of inheritance: **A Parent reference variable can point to a Child object.**

* `Computer obj = new Laptop();`
* *Why this works logically:* Because a Laptop *is a* Computer. Any operation you can legally perform on a general computer, you can safely perform on a laptop.

### 2. Deep-Dive Mechanics: Which method gets called?

If you have a Parent reference pointing to a Child object, and both classes have a method named `show()`, what happens when you write `obj.show()`?

**The Rule of the Object:** The method that gets executed depends *entirely* on the object created in the Heap memory (the right side of the equals sign), **not** the reference type in the Stack memory (the left side).

Because the reference variable can be reassigned to completely different child objects while the program is running, the Java compiler cannot possibly know which `show()` method will execute.

* This decision is postponed until the exact millisecond the line of code is executed.
* This dynamic "on-the-fly" decision-making process is the literal definition of **Run-Time Polymorphism**.

### 3. Production-Grade Code: The Polymorphic Variable

Watch how the exact same line of code (`obj.show();`) produces three completely different results depending on the object currently assigned to it.

```java
// 1. The Parent Class
class A {
    public void show() {
        System.out.println("-> Executing Parent Class A");
    }
}

// 2. The Child Classes
class B extends A {
    public void show() {
        System.out.println("-> Executing Child Class B");
    }
}

class C extends A {
    public void show() {
        System.out.println("-> Executing Child Class C");
    }
}

// 3. Unrelated Class
class D {
    public void show() {
        System.out.println("-> Executing Unrelated Class D");
    }
}

public class DispatchDemo {
    public static void main(String[] args) {
        
        // 4. The Parent Reference Variable
        A obj;
        
        // Stage 1: Pointing to the Parent object
        obj = new A();
        obj.show(); // Output: Executing Parent Class A
        
        // Stage 2: Reassigning to Child B
        // Legal because B is an A. The Heap creates a new B object.
        obj = new B();
        obj.show(); // Output: Executing Child Class B
        
        // Stage 3: Reassigning to Child C
        // Legal because C is an A.
        obj = new C();
        obj.show(); // Output: Executing Child Class C
        
        // Stage 4: The Compilation Error
        // FATAL ERROR: D does not extend A. A parent reference cannot point to an unrelated object.
        // obj = new D(); 
    }
}

```

### 4. Architectural Implication

Why is this useful? Imagine you are building a payment processing system.
You can create a parent class `PaymentMethod` with an `authorize()` method. You then create child classes: `CreditCard`, `PayPal`, and `CryptoWallet`.

In your main backend logic, you only ever need to create one variable: `PaymentMethod currentPayment`. Depending on what the user selects on the frontend, you assign the correct child object to that variable and just call `currentPayment.authorize()`. The system dynamically figures out the rest. You never have to write complex `if/else` logic to handle different payment types!


As you finalize your preparations for the upcoming technical round at the TCS Indore campus, this is a concept you must master. The `final` keyword is one of the most frequently tested topics in Java interviews because it deals directly with architectural security and immutability.

Here are your professional notes for Module 56, detailing how Java restricts modification at three different structural levels.

---

