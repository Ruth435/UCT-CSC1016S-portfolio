# CSC1016S

**University of Cape Town** · Object-oriented programming in Java

A portfolio of my assignments for CSC1016S. The course moves from the basics of Java syntax, building on the Python from CSC1015F, through designing and writing classes, to inheritance, polymorphism and the Java API's interfaces. It also includes a short essay on professional and ethical issues in computing.

Each assignment has its own folder and README, which covers the task, the sample behaviour from the brief, and which files were supplied by the course and which I wrote myself.

## Assignments

| # | Assignment | Focus | What I built |
|---|---|---|---|
| 2 | [Basic Syntax](Assignment-2-Basic-Syntax/) | Moving from Python to Java, creating and using objects | Two console programs that use supplied time and money classes: a time-difference calculator and a running total of Rand amounts. |
| 3 | [Creating a Basic Class](Assignment-3-Creating-a-Basic-Class/) | Class declarations, public instance variables, arrays and reading files | A `Seller` class, and a marketplace program that loads sellers from a CSV file and searches them. |
| 4 | [Simple Java Classes and JUnit](Assignment-4-Simple-Java-Classes-and-JUnit/) | Unit testing and writing a class against a test suite | A JUnit test suite for time and duration classes, a shopping-cart invoice program and a `Student` class. |
| 5 | [Simple Classes with Constructors, Fields and Methods](Assignment-5-Constructors-Fields-and-Methods/) | Constructors, methods and composition | `Ticket` and `Register` classes, and a car park simulator. |
| 6 | [Class Declarations with Encapsulation](Assignment-6-Encapsulation/) | Access modifiers and designing classes | `TimePeriod`, `ParkingTariff` and `TariffTable` classes that work out parking costs, added to the simulator. |
| 7 | [UML Modelling and Classes](Assignment-7-UML-Modelling-and-Classes/) | UML class diagrams and object composition | A UML diagram, and `Shift` and `Employee` classes for a timekeeping system. |
| 8 | [Arrays and Inheritance in Java](Assignment-8-Arrays-and-Inheritance/) | Static methods, arrays and inheritance | A digit-utility class, the logic of a Cows and Bulls game, and a `Shape` hierarchy. |
| 9 | [Inheritance and Polymorphism](Assignment-9-Inheritance-and-Polymorphism/) | Subclasses and polymorphism | A parts inventory, the shape classes of a vector graphics program and a student and vehicle hierarchy. |
| 10 | [SIPP Essay](Assignment-10-SIPP-Essay/) | Social issues and professional practice | An essay on the ethical issues of robot teachers in South Africa. |

## Topics covered

- **Java fundamentals:** syntax, objects, `while` loops, `Scanner` input and file processing
- **Classes:** instance variables, constructors, methods and encapsulation with access modifiers
- **Collections:** arrays and lists
- **Object-oriented design:** composition, inheritance and polymorphism
- **Modelling:** UML class diagrams with associations, aggregation and multiplicity
- **Testing:** unit tests with JUnit
- **Professional practice:** writing a reasoned ethical argument

## Tools and technologies

Java, JUnit, UML and the jGRASP development environment.

## Running the code

The programs need a JDK. From inside an assignment folder:

```bash
javac *.java
java <MainClassName>
```

Each assignment's README gives the exact commands, and notes anything extra, such as the JUnit jar files needed for Assignment 4.

## Repository layout

```
CSC1016S/
├── Assignment-2-Basic-Syntax/
├── Assignment-3-Creating-a-Basic-Class/
├── Assignment-4-Simple-Java-Classes-and-JUnit/
├── Assignment-5-Constructors-Fields-and-Methods/
├── Assignment-6-Encapsulation/
├── Assignment-7-UML-Modelling-and-Classes/
├── Assignment-8-Arrays-and-Inheritance/
├── Assignment-9-Inheritance-and-Polymorphism/
└── Assignment-10-SIPP-Essay/
```
