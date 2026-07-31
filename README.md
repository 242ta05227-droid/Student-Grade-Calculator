# Student Grade Calculator

A simple Java console application that calculates a student's total marks, average, percentage, and grade based on marks entered for five subjects. This project is ideal for beginners learning Java programming concepts such as user input, conditional statements, and arithmetic operations.

## Features

* Accepts student name and marks for five subjects
* Calculates total marks
* Calculates average marks
* Calculates percentage
* Assigns grades (A, B, C, D, E, F)
* Displays Pass/Fail result
* Console-based application

## Technologies Used

* Java
* JDK 8 or later
* Scanner Class
* If-Else Statements

## Project Structure

```text
Student-Grade-Calculator/
│── StudentGradeCalculator.java
│── README.md
```

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/Student-Grade-Calculator.git
   ```

2. Navigate to the project folder:

   ```bash
   cd Student-Grade-Calculator
   ```

3. Compile the program:

   ```bash
   javac StudentGradeCalculator.java
   ```

4. Run the program:

   ```bash
   java StudentGradeCalculator
   ```

## Sample Output

```text
Enter Student Name: Rahul
Enter marks for Subject 1: 85
Enter marks for Subject 2: 78
Enter marks for Subject 3: 92
Enter marks for Subject 4: 88
Enter marks for Subject 5: 90

----- Student Report -----
Student Name : Rahul
Total Marks  : 433/500
Average      : 86.6
Percentage   : 86.6%
Grade        : B
Result       : Pass
```

## Grade Criteria

| Percentage | Grade |
| ---------- | ----- |
| 90% - 100% | A     |
| 80% - 89%  | B     |
| 70% - 79%  | C     |
| 60% - 69%  | D     |
| 50% - 59%  | E     |
| Below 50%  | F     |

## Learning Objectives

* Understand Java syntax
* Work with user input using the `Scanner` class
* Perform arithmetic calculations
* Use conditional statements (`if-else`)
* Display formatted output

## Future Enhancements

* Support any number of subjects
* Validate user input
* Save results to a file
* Add a graphical user interface (GUI) using Java Swing or JavaFX

## License

This project is licensed under the MIT License.

## Author

Your Name
