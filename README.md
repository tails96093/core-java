# core-java
This project provides programs related to core Java concepts, object-oriented programming (OOP), and command-line interface (CLI) development.

## Project Overview (`OopsProject5`)

- **`OOPSTechnique5.java`**: Entry point (`main`) that reads employee details (`eid`, `eSalary`, `eName`) via `java.util.Scanner`, creates an `Employee` object, and prints its details.
- **`Employee.java`**: Domain model representing an employee's ID, name, and salary with `printEmployeeDetails()`.

## Getting Started

### Prerequisites
- Java Development Kit (JDK 11 or later)
- Eclipse IDE or terminal access (`javac` / `java`)

### Running in Eclipse IDE
1. Import the repository into your Eclipse workspace.
2. Open `OopsProject5/OOPSTechnique5.java`.
3. Right-click the file and select **Run As > Java Application**.
4. Enter the employee ID, salary, and name in the **Console** view.

### Running from the Command Line

    javac -d out OopsProject5/*.java
    java -cp out OopsProject5.OOPSTechnique5

## Planned Next-Phase CLI Feature: Interactive Employee Roster Manager

Upgrade `OopsProject5` from a single-entry script into a menu-driven CLI application backed by an `ArrayList<Employee>`:
- **Interactive Menu Loop:** Add multiple employees, view the full roster, search by employee ID, update salaries, and exit cleanly.
- **Input Validation:** Safely parse numeric inputs (`Integer.parseInt` / `Double.parseDouble`) and support multi-word names with `Scanner.nextLine()` to prevent crashes.
- **CSV Persistence:** Save and reload employee records to a local `employees.csv` file between sessions.


- **Original Repository:** [mryenagandula/core-java](https://github.com/mryenagandula/core-java)
- **Fork Maintainer & Extensions:** Colby Matthews (Documentation and next-phase CLI roster feature)
- 
