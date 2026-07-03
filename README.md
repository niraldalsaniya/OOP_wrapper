# Management System (Python)

## Overview

The **Management System** is a simple Python console application that demonstrates the basics of **Object-Oriented Programming (OOP)**. It allows users to create and display records for a Person, Employee, and Manager using a menu-driven interface.

## Features

* Create a Person record
* Create an Employee record
* Create a Manager record
* Display stored records
* Exit the program

## Technologies Used

* Python 3
* Object-Oriented Programming (Classes and Objects)
* `match-case` statement
* User input and output

## How to Run

1. Save the program as `management_system.py`.
2. Open a terminal or command prompt.
3. Run the command:

   ```
   python management_system.py
   ```
4. Follow the on-screen menu to use the application.

## Sample Menu

```
1. Create Person
2. Create Employee
3. Create Manager
4. Show Details
5. Exit
```

Output Analysis
Person Record

Input

Name : Niral
Age  : 19

Output

-----Person Records-----
Person Name : Niral
Person Age  : 19

Analysis:
The program successfully creates a Person object and displays the entered name and age.

Employee Record

Input

Employee Name : Niral
Age           : 19
Employee ID   : E492
Salary        : 50000

Output

------Employee Record------
Employee Name : Niral
Employee Age  : 19
Employee ID   : E492
Employee Salary : 50000

Analysis:
Since the employee's age is greater than or equal to 18, the program accepts the employee details and displays them correctly.

Manager Record

Input

Manager Name : Niral
Age          : 19
Manager ID   : M492
Salary       : 40000
Department   : Computer Engineering

Output

------Manager Records------
Manager Name : Niral
Manager Age : 19
Manager ID : M492
Manager Salary : 40000
Department : Computer Engineering

Analysis:
The program successfully stores and displays the manager's information, including the department.

Show Details

Input

person

Output

-----Person Records-----
Person Name : Niral
Person Age  : 19

Analysis:
The program displays the previously created record based on the user's selection (person, employee, or Manager).

Exit

Input

5

Output

Thank you for visiting my project. Exit...

Analysis:
The program terminates successfully after displaying the exit message.
project overview:
                    +----------------------+
                    |  Start Program       |
                    +----------+-----------+
                               |
                               v
                +----------------------------+
                | Display Main Menu          |
                +-------------+--------------+
                              |
         +--------------------+--------------------+
         |                    |                    |
         v                    v                    v
 +---------------+    +----------------+   +----------------+
 | Create Person |    | Create Employee|   | Create Manager |
 +-------+-------+    +--------+-------+   +--------+-------+
         |                     |                    |
         +----------+----------+--------------------+
                    |
                    v
           +----------------------+
           | Store Object Details |
           +----------+-----------+
                      |
                      v
          +------------------------+
          | Show Stored Details ?  |
          +-----------+------------+
                      |
                Yes   |   No
                      |
                      v
             +----------------+
             | Exit Program   |
             +----------------+
