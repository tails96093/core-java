# core-java
This project provides programs related to core Java concepts and extends `OopsProject5` into an interactive command-line employee roster manager.

## Original Project & Attribution
- **Original Repository:** [mryenagandula/core-java](https://github.com/mryenagandula/core-java)
- **Original Author:** mryenagandula
- **Existing Program Summary:** The source repository contains Core Java practice programs demonstrating object-oriented programming concepts, including `OopsProject5` under `src/`.

## Planned New Feature: Interactive CLI Employee Roster & CSV Persistence
For the next phase, I plan to build an interactive command-line interface (CLI) employee roster manager that lets users add, view, search, update, and remove employee records while saving data to a CSV file (`employees.csv`).

### How It Fits Into the Existing Code & Classes
- **`Employee` class:** Models each employee record (`id`, `name`, `department`, `role`, `salary`) and converts records to and from CSV lines.
- **Roster storage & validation:** Uses an `ArrayList<Employee>` collection with input validation (`Scanner` parsing, non-empty field checks, duplicate ID checks, and invalid menu selection handling) so bad input does not crash the program.
- **CSV persistence & CLI menu (`EmployeeRosterApp`):** Loads existing records from `employees.csv` on startup, runs a menu loop for CRUD and search actions, and writes updates back to `employees.csv` so changes persist across runs.
- 

