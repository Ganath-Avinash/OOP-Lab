# Object-Oriented Programming lab (Java)

**Ten exercises, from first loops to packages, exceptions and files.**

| Exercise | Topic | Examples |
|---|---|---|
| 1, 2 | UML design (StarUML files) | ATM system, hospital system |
| 3 | Java basics | Prime check, Fibonacci, digit sums, largest number |
| 4 | Inheritance | Cars, shapes, people, bank account |
| 5 | Constructors (`C*`) and polymorphism (`P*`) | Overloading and overriding |
| 6 | Abstract classes (`A1`–`A4`) and interfaces (`A5`–`A8`) | Calculator, shapes, devices |
| 7 | Encapsulation | Bank account, student, employee, patient |
| 8 | Packages, built-in and self-made | `shapes`, `calculator`, date and time |
| 9 | Exceptions | Division by zero, a custom `InvalidAgeException` |
| 10 | Files | Writing, buffered writing, reading |

`Raptor/` has three flowchart projects, and `Lab Document/` has the lab record and report.

## Run one

```bash
cd "Exercise 9"
javac CE1.java
java CE1
```

The package examples need their packages compiled with them:

```bash
cd "Exercise 8"
javac -d out Circle.java Rectangle.java Pack2.java
java -cp out Pack2
```

Coursework by [Ganath Avinash](https://github.com/Ganath-Avinash), B.Tech Computer Science, Amrita Vishwa Vidyapeetham, Chennai.
