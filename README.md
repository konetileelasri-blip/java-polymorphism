# Java Polymorphism

A simple Java program demonstrating **polymorphism**, one of the fundamental concepts of Object-Oriented Programming.

## 📌 Topics Covered

* Polymorphism
* Method overriding
* Parent class reference
* Child class objects
* `@Override` annotation
* Runtime polymorphism

## 📂 Project Structure

```text
java-polymorphism/
│
├── Polymorphism.java
└── README.md
```

## 💻 Program

The `Polymorphism.java` program demonstrates how different classes can provide their own implementation of the same method.

In this example, both `Dog` and `Cat` override the `sound()` method from the `Animal` class.

## 🔹 What is Polymorphism?

**Polymorphism** means "many forms."

In Java, polymorphism allows the same method call to behave differently depending on the object.

## 🔄 Method Overriding

The child classes override the `sound()` method.

```java
@Override
void sound() {
    System.out.println("Dog barks");
}
```

The `Cat` class provides a different implementation:

```java
@Override
void sound() {
    System.out.println("Cat meows");
}
```

## 🔹 Runtime Polymorphism

A parent class reference can refer to a child class object.

```java
Animal animal1 = new Dog();
Animal animal2 = new Cat();
```

When `sound()` is called, Java executes the version belonging to the actual object.

```java
animal1.sound();
animal2.sound();
```

## ▶️ How to Run

### Compile

```bash
javac Polymorphism.java
```

### Run

```bash
java Polymorphism
```

## 🖥️ Sample Output

```text
Dog barks
Cat meows
```

## 🎯 Purpose

This project is designed for Java beginners to understand polymorphism and method overriding in Object-Oriented Programming.

## 👨‍💻 Author
K.Leelasri

## 📄 License

This project is for educational purposes.
# java-polymorphism
