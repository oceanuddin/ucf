# COP 3330 – Object-Oriented Programming
**University of Central Florida | Spring 2025 | 3 Credits**

> Java object-oriented programming: classes, inheritance, polymorphism, interfaces, generics, collections, exception handling, and software design patterns. Final project scored 100/100.

---

## 📋 Course Overview

COP 3330 teaches the object-oriented programming paradigm using Java. Students progress from basic class design through advanced topics including generics, the Java Collections Framework, functional programming with lambdas/streams, and graphical application development with JavaFX.

---

## 🗂 Units

### Unit 1 – Java Fundamentals & Classes
- Java syntax, compilation (`javac`), execution (`java`)
- Classes, constructors, `this` keyword
- Instance vs class (static) variables and methods
- Encapsulation: `private`, `public`, `protected`, getter/setter methods
- `toString()`, `equals()`, `hashCode()` overrides
- `StringBuilder`, `String` immutability

### Unit 2 – Inheritance & Polymorphism
- `extends` keyword, super constructors, method overriding
- `@Override` annotation, `final` classes/methods
- **Polymorphism:** Parent reference pointing to child object
- **Abstract classes:** Cannot be instantiated; define template
- **Interfaces:** `implements`, default/static methods (Java 8+)
- `instanceof` operator, casting
- Multiple interface implementation

```java
// Polymorphism example
abstract class Shape {
    abstract double area();
    void display() {
        System.out.printf("Area: %.2f%n", area());
    }
}

class Circle extends Shape {
    private double radius;
    Circle(double r) { radius = r; }

    @Override
    double area() { return Math.PI * radius * radius; }
}

class Rectangle extends Shape {
    private double width, height;
    Rectangle(double w, double h) { width = w; height = h; }

    @Override
    double area() { return width * height; }
}

// Polymorphic array
Shape[] shapes = { new Circle(5), new Rectangle(4, 6) };
for (Shape s : shapes) s.display();  // calls correct area()
```

### Unit 3 – Exception Handling & File I/O
- `try-catch-finally`, multiple catch blocks, `try-with-resources`
- Checked vs unchecked exceptions; custom exception classes
- `throw` vs `throws`
- File I/O: `FileReader`/`FileWriter`, `BufferedReader`/`BufferedWriter`
- Serialization: `Serializable` interface, `ObjectOutputStream`/`ObjectInputStream`

### Unit 4 – Java Collections Framework
- **ArrayList vs LinkedList:** Performance tradeoffs (O(1) random access vs O(1) insert/delete)
- **HashMap vs TreeMap:** Hash-based O(1) vs sorted O(log n)
- **HashSet vs TreeSet:** Uniqueness guarantees
- **Stack, Queue, Deque:** `ArrayDeque` as preferred implementation
- **Iterators:** `Iterator<T>`, `ListIterator<T>`, enhanced for-each
- **Sorting:** `Collections.sort()`, `Comparator.comparing()`, natural ordering via `Comparable`

```java
// HashMap with merge and compute
Map<String, Integer> wordCount = new HashMap<>();
for (String word : words) {
    wordCount.merge(word, 1, Integer::sum);
}

// Sort by value descending
wordCount.entrySet().stream()
    .sorted(Map.Entry.<String,Integer>comparingByValue().reversed())
    .limit(10)
    .forEach(e -> System.out.println(e.getKey() + ": " + e.getValue()));
```

### Unit 5 – Generics & Lambda Expressions
- Generic classes: `class Box<T>`, bounded wildcards `<? extends T>`, `<? super T>`
- Generic methods: `<T extends Comparable<T>>`
- **Functional interfaces:** `Predicate<T>`, `Function<T,R>`, `Consumer<T>`, `Supplier<T>`
- **Lambda expressions:** `(x) -> x * 2`, method references `String::toUpperCase`
- **Streams API:** `filter()`, `map()`, `reduce()`, `collect()`, `flatMap()`

```java
List<Student> students = getStudents();
double avgGPA = students.stream()
    .filter(s -> s.getYear() == 3)          // filter juniors
    .mapToDouble(Student::getGPA)            // extract GPA
    .average()
    .orElse(0.0);
```

### Unit 6 – JavaFX & Design Patterns
- JavaFX Scene Graph, `Stage`, `Scene`, layout panes (`VBox`, `HBox`, `GridPane`, `BorderPane`)
- Event handling: `EventHandler<ActionEvent>`, `setOnAction()`
- FXML and Scene Builder for declarative UI
- **Design Patterns:** Singleton, Factory, Observer, MVC with JavaFX

---

## 💻 Projects & Assignments

### HW1 – Shapes Hierarchy | Score: 100/100
Implemented a complete shapes inheritance hierarchy:
- Abstract `Shape` base class with `area()` and `perimeter()` abstract methods
- Concrete classes: `Circle`, `Rectangle`, `Triangle`, `Square` (extends `Rectangle`)
- All shapes implement `Comparable<Shape>` by area
- Program reads shapes from file, adds to `TreeSet` (auto-sorted), prints ranked list

### HW2 – Generic Stack & Queue | Score: 100/100
Implemented generic `Stack<T>` and `Queue<T>` data structures using both array-based and linked-list-based approaches:
- `Stack<T>`: `push()`, `pop()`, `peek()`, `isEmpty()`, `size()`
- `Queue<T>`: `enqueue()`, `dequeue()`, `front()`, `isEmpty()`, `size()`
- Tested with `Integer`, `String`, and custom `Student` objects
- Proper exception handling for underflow conditions

### HW3 – Student Database | Score: 100/100
Built a student management system using Java Collections:
- `Student` class with fields, constructors, `Comparable` by GPA
- `StudentDatabase` class backed by `ArrayList<Student>`
- Methods: `add()`, `remove()`, `findByName()`, `topN()`, `averageGPA()`
- All data persisted to binary file using `Serialization`
- Streams API used for all aggregation operations

### HW4 – Lambda Expression Practice | Score: 100/100
Solved 10 programming exercises using only functional-style Java:
- Word frequency counter using streams + collectors
- Finding longest palindrome in a list
- Grouping students by major using `Collectors.groupingBy()`
- Pipeline transformations on collections
- Custom `Predicate<T>` composition

### Final Project – JavaFX Student GPA Tracker | Score: 100/100
**Description:** Built a full JavaFX desktop application for tracking student grades and GPA.

**Features:**
- Add/edit/delete student records with name, student ID, courses, and grades
- Real-time GPA calculation (weighted average by credit hours)
- Sort/filter by GPA, name, or major
- Search functionality
- Persistent storage (serialized binary file)
- Modern UI with CSS styling

**Architecture (MVC pattern):**
```
Model:      Student.java, Course.java, StudentDatabase.java
View:       main.fxml, StudentCell.fxml (FXML files)
Controller: MainController.java (handles all UI events)
```

---

## 📊 Grades
| Assignment | Score |
|-----------|-------|
| HW1 (Shapes) | 100/100 |
| HW2 (Generics) | 100/100 |
| HW3 (Collections) | 100/100 |
| HW4 (Lambdas) | 100/100 |
| Final Project | 100/100 |
| **Overall** | See transcript |

---

## 🎯 Career Relevance
Java OOP is the foundation for Android development, enterprise backend systems (Spring Boot), and understanding large codebases. JavaFX/UI development connects directly to HCI concepts. Generics and collections are heavily tested in software engineering technical interviews (LeetCode problems frequently involve TreeMap, HashMap, PriorityQueue).

---

*UCF Information Technology Program | Spring 2025*
