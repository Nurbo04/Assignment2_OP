# Assignment 2

OOP Java assignment (AITU). Models `Person`, `Employee`, and `Student` using inheritance, the `Payable` interface, and `Comparable<Person>`, then sorts them by payment amount and prints the output.

## Files
- `src/Main.java` - creates sample objects, sorts the list, and calls `printData()`
- `src/Payable.java` - defines `getPaymentAmount()`
- `src/Person.java` - base class with auto-generated `id`, `Payable`, and `Comparable<Person>`
- `src/Employee.java` - subclass of `Person` with position, salary, and payment logic
- `src/Student.java` - subclass of `Person` with GPA and stipend calculation (`36660.00` tenge if `gpa > 2.67`)

## How to run
Works in any Java IDE (IntelliJ IDEA, Eclipse, NetBeans) or from the terminal with a JDK installed.

Terminal example from the project root:
```bash
javac -d out src/*.java
java -cp out Main
