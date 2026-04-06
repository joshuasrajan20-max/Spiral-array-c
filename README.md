# Spiral Array (C)

This project prints the elements of a 2D matrix in spiral order using C.

# Description
The program takes a matrix as input and displays its elements in spiral form. It uses boundary traversal logic by maintaining four variables: minimum row, maximum row, minimum column, and maximum column.

The traversal is done layer by layer, covering:
- Top row (left to right)
- Right column (top to bottom)
- Bottom row (right to left)
- Left column (bottom to top)

# Features
- Accepts user input for matrix size and elements
- Prints matrix in spiral order
- Uses efficient boundary-based traversal logic

# Concepts Used
- 2D Arrays
- Loops
- Conditional Statements
- Matrix Traversal

# Example
Input:
1  2  3  
4  5  6  
7  8  9  

Output (Spiral Order):
1 2 3 6 9 8 7 4 5
