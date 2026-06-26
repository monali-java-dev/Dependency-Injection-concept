# Dependency Injection Concept (Core Java)

## 📌 Project Overview

This project demonstrates the **Dependency Injection (DI)** concept using Core Java.

Instead of creating dependent objects inside a class, the required objects are injected from outside. This helps in achieving **Loose Coupling** between classes.

---

## 📂 Project Structure

```
src
 └── com.demo
      ├── A.java
      ├── B.java
      ├── C.java
      └── Main.java
```

---

## 📖 Classes

### A.java

* Contains references of `B` and `C`.
* Calls methods of both classes.
* Dependencies are injected from the `Main` class.

### B.java

* Constructor accepts an integer value.
* Contains `m2()` method.

### C.java

* Constructor accepts an integer value.
* Contains `m3()` method.

### Main.java

* Creates objects.
* Injects `B` and `C` objects into `A`.
* Calls the `m1()` method.

---

## 🔄 Dependency Injection Flow

```
Main
   |
   | creates objects
   |
   +------> B
   |
   +------> C
   |
   v
   A
   |
   +----> m1()
          |
          +----> b.m2()
          |
          +----> c.m3()
```

---

## ▶️ Output

```
m2 method from b class
m3 method from c class
m1 method from A class
```

---

## 💡 Dependency Injection Used

Manual Dependency Injection using Setter/Field Injection.

```java
A a = new A();

a.b = new B(5);
a.c = new C(2);

a.m1();
```

---

## 🚀 Concepts Covered

* Object Creation
* Constructor
* Reference Variables
* Manual Dependency Injection
* Loose Coupling
* Object Collaboration
* Method Calling

---

## 🛠️ Technologies Used

* Java
* Eclipse IDE
* Git
* GitHub

---

## 👩‍💻 Author

**Monali Babasaheb Palve**
