#  Diagonal Difference Calculator (Python)

This project implements a Python program that calculates the absolute difference between the sums of the two diagonals of a square matrix.

The project is designed for educational purposes, focusing on:
- Matrix traversal
- Loop-based computation
- Algorithm analysis
- Clean input handling

---

## Features

- Accepts a square matrix of any size (n × n) from the user
- Calculates:
  - Primary diagonal sum (Left → Right)
  - Secondary diagonal sum (Right → Left)
- Computes the absolute difference between the two diagonal sums
- Checks whether both diagonals are equal
- Displays results in a clear, formatted output
- Includes:
  - Pseudo-code
  - Time & space complexity analysis

---

## How It Works

For a square matrix:

- Primary Diagonal:  
  matrix[i][i]

- Secondary Diagonal:  
  matrix[i][n - i - 1]

The program:
1. Reads the matrix size n
2. Reads matrix elements row by row
3. Sums both diagonals
4. Calculates the absolute difference
5. Prints detailed results

---

## Example Run

the size of the square matrix: 3

Enter the matrix elements row by row:
Row 1: 11 2 4
Row 2: 4 5 6
Row 3: 10 8 -12

=========================================
Left-to-right diagonal sum = 4
Right-to-left diagonal sum = 19
Absolute difference = 15
Are the diagonals equal? = False


---

##  Technologies Used

- Language: Python 3
- Concepts:
  - 2D Lists (Matrices)
  - Loops
  - Conditional Logic
  - Algorithm Analysis

--

## Pseudo-Code

READ n
READ n × n matrix

FOR i FROM 0 TO n-1
sum_primary += matrix[i][i]
sum_secondary += matrix[i][n - i - 1]

difference = ABS(sum_primary - sum_secondary)
PRINT results


---

## ⏱️ Complexity Analysis

- Time Complexity:  
  - Reading matrix: O(n²)
  - Diagonal calculation: O(n)
  - Total: O(n²)

- Space Complexity:  
  - Matrix storage: O(n²)

---

## Educational Use

This project is suitable for:
- Computer Science & Engineering students
- Practicing matrix-based problems
- Algorithm & complexity analysis
- Interview preparation (basic problem solving)

---

## License

This project is open for educational and personal use.
