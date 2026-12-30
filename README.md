# Assignment 9: Inheritance and Polymorphism

**Course:** CSC1016S, University of Cape Town
**Topic:** Sub-classes, inheritance and polymorphism
**Language:** Java

## Overview

This assignment is about building programs from class hierarchies, where subclasses inherit from a base class and a program works with them all through that shared base type. It has three questions:

- **Computer parts:** a menu-driven program that keeps boxes, screens and accessories in one list.
- **Vector graphics:** a graphical equivalent of the `edlin` text editor, which draws shapes on a canvas from commands in a file.
- **Students and vehicles:** a hierarchy of people (`Person` and `Student`) and one of vehicles (`Vehicle` and `Car`), with a driver program.

## Provided vs. my work

The framework for the graphics question was supplied by the course (via the Amathuba assignment page). Everything else was written by me.

| File | Status | Question | Role |
|---|---|---|---|
| `Question1.java` | **Written by me** | One | The menu program for adding, deleting and listing parts. |
| `Accessory.java` | **Written by me** | One | The base class for parts, with a serial number, manufacturer and colour. |
| `Box.java` | **Written by me** | One | A computer box. Extends `Accessory` with an amount of memory. |
| `Screen.java` | **Written by me** | One | A screen. Extends `Accessory` with a size. |
| `Question2.java` | Provided | Two | The main program, which reads the command file and prints the image. |
| `VectorGraphics.java` | Provided | Two | Handles the file input and output for the graphics program. |
| `VectorObject.java` | Provided | Two | The base class of the graphical objects. |
| `Rectangle.java` | **Written by me** | Two | A rectangle, as a subclass of `VectorObject`. |
| `HLine.java` | **Written by me** | Two | A horizontal line, as a subclass of `VectorObject`. |
| `VLine.java` | **Written by me** | Two | A vertical line, as a subclass of `VectorObject`. |
| `PtLine.java` | **Written by me** | Two | A line between two points, as a subclass of `VectorObject`. |
| `Person.java` | **Written by me** | Three | A person, with a name, age and gender. |
| `Student.java` | **Written by me** | Three | A student. Extends `Person`. |
| `Vehicle.java` | **Written by me** | Three | A vehicle, with a number of cylinders, a manufacturer and a student owner. |
| `Car.java` | **Written by me** | Three | A car. Extends `Vehicle`. |
| `Question3.java` | **Written by me** | Three | The driver program for the people and vehicle classes. |

## Question One: computer parts

**Task (from the brief):** write `Question1.java`, a program that stores computer boxes (serial number, manufacturer, colour, amount of memory), screens (serial number, manufacturer, colour, size) and accessories (serial number, manufacturer, colour) in a single list. It repeatedly shows a menu until the user quits. The options are to add a box, screen or accessory, to delete a part by its serial number, or to list all the parts. Deleting a part that isn't there prints `Not found` instead of `Done`. `Box`, `Screen` and `Accessory` must be subclasses of the same base class, which forms the basis of the list, so that polymorphism does the work.

**Sample run:**

```
Welcome to Great International Technology
MENU: add (B)ox, add (S)creen, add (A)ccessories, (D)elete, (L)ist, (Q)uit
b
Enter the serial number
123
Enter the manufacturer
Lenovo
Enter the colour
Beige
Enter the amount of memory (MB)
2048
Done
MENU: add (B)ox, add (S)creen, add (A)ccessories, (D)elete, (L)ist, (Q)uit
s
Enter the serial number
456
Enter the manufacturer
Phillips
Enter the colour
Beige
Enter the screen size in inches
19
Done
MENU: add (B)ox, add (S)creen, add (A)ccessories, (D)elete, (L)ist, (Q)uit
a
Enter the serial number
789
Enter the manufacturer
Logitech
Enter the colour
Beige
Done
MENU: add (B)ox, add (S)creen, add (A)ccessories, (D)elete, (L)ist, (Q)uit
d
Enter the serial number
456
Done
MENU: add (B)ox, add (S)creen, add (A)ccessories, (D)elete, (L)ist, (Q)uit
l
Box: 123, Lenovo, Beige, 2048
Accessories: 789, Logitech, Beige
Done
MENU: add (B)ox, add (S)creen, add (A)ccessories, (D)elete, (L)ist, (Q)uit
q
```

## Question Two: vector graphics

**Task (from the brief):** manage a set of graphical objects from the commands in a file, on a canvas 20 blocks wide and 20 blocks high with (0,0) at the top left. The supplied `Question2` and `VectorGraphics` classes handle the file input and output, and the program is run as `java Question2 myfile.in`. The task is to write the `Rectangle`, `HLine`, `VLine` and `PtLine` subclasses of the supplied `VectorObject` base class. Each line of the file is one command:

```
a <id> <x> <y> rectangle <x_length> <y_length>
a <id> <x> <y> hline <x_length>
a <id> <x> <y> vline <y_length>
a <id> <x> <y> ptline <x1> <y1>
w
d <id>
m <id> <x> <y>
x
```

- `a` adds an object of the given type. For `ptline`, the last two values are a second point and not lengths, and the object is a line from (x, y) to (x1, y1).
- `w` draws the objects and prints the image.
- `d` deletes an object by its id.
- `m` moves an object to a new position.
- `x` exits the program.

Lines are drawn with Bresenham's line drawing algorithm, which the brief gives as pseudocode.

**Sample input file:**

```
a 1 5 5 rectangle 10 10
a 2 3 3 hline 14
a 3 3 16 hline 14
a 4 3 3 vline 14
a 5 16 3 vline 14
w
d 1
m 2 3 5
m 3 3 14
m 4 5 3
m 5 14 3
a 6 6 6 ptline 13 13
a 6 13 6 ptline 6 13
w
```

**Sample output:**

```
+--------------------+
+                    +
+                    +
+                    +
+   **************   +
+   *            *   +
+   * ********** *   +
+   * ********** *   +
+   * ********** *   +
+   * ********** *   +
+   * ********** *   +
+   * ********** *   +
+   * ********** *   +
+   * ********** *   +
+   * ********** *   +
+   * ********** *   +
+   *            *   +
+   **************   +
+                    +
+                    +
+                    +
+--------------------+


+--------------------+
+                    +
+                    +
+                    +
+     *        *     +
+     *        *     +
+   **************   +
+     **      **     +
+     * *    * *     +
+     * * * *        +
+     *   **   *     +
+     *   **   *     +
+     * * * *        +
+     * *    * *     +
+     **      **     +
+   **************   +
+     *        *     +
+     *        *     +
+                    +
+                    +
+                    +
+--------------------+
```

## Question Three: students and vehicles

**Task (from the brief):** build two small class hierarchies and a driver program.

- **Part I:** a `Person` class, where every person has a name, age and gender, and a `Student` class derived from it. A student also has an institution, a programme of study, a year of study and hobbies. Both classes have constructors and accessor methods.
- **Part II:** a `Vehicle` class with a number of cylinders, a manufacturer and an owner who is a `Student`, and a `Car` class derived from it with a seating capacity and a weight. `Vehicle` has a constructor `Vehicle(int numCylinders, String maker, Student owner)`, a copy constructor and a `toString()` method. `Car` has a constructor `Car(int numCylinders, String maker, Student owner, int passengers, double carWeight)`, a copy constructor and an overridden `toString()`.
- **Driver:** `Question3.java` asks for the details of a car and its owner, then prints a description of them.

**Sample run:**

```
Enter the vehicle manufacturer:
Land Rover
Enter the name of the vehicle owner:
Kennedy Monroe
Enter the owner's gender:
Male
Enter the owner's programme of study:
BSc in Engineering in Chemical Engineering
Enter the owner's Institution name:
University of Cape Town
Enter the owner's hobbies:
hiking
Enter the owner's age:
21
Enter the number of cylinders in the engine:
8
Enter the car seating capacity:
6
Enter the weight of the car:
25500
Land Rover, 8 cylinders, owned by Kennedy Monroe, a 21-year old Male studying BSc in Engineering in Chemical Engineering at University of Cape Town. Kennedy Monroe likes hiking.
The car is a 6-seater weighing 25500.0 kg
```

## Build and run

Requires a JDK. From this folder:

```bash
javac *.java
java Question1
java Question2 myfile.in
java Question3
```

`myfile.in` is a command file in the format shown in Question Two.
