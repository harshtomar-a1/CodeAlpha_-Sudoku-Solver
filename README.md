🧩 Sudoku Solver (C++)

A Sudoku Solver implemented in C++ using the backtracking algorithm to solve a standard 9×9 Sudoku puzzle.
The program validates all Sudoku rules (row, column, and 3×3 subgrid constraints) and recursively fills empty cells until a valid solution is found.

This project is ideal for understanding recursion, backtracking, and constraint satisfaction problems.

✨ Features

9×9 Sudoku grid representation using a 2D array

Efficient backtracking algorithm

Checks:

Row constraints

Column constraints

3×3 subgrid constraints

Recursive solution approach

Displays the solved Sudoku grid

Detects unsolvable puzzles

🛠️ Technologies Used

C++

Arrays & Functions

Recursion & Backtracking

🧠 Algorithm Used

The solver uses the Backtracking algorithm, which works as follows:

Search for an empty cell in the grid

Try numbers from 1 to 9

Check if the number is valid according to Sudoku rules

Place the number and move to the next empty cell

If no valid number is found, backtrack and try another

▶️ How to Run

1. Clone the repository:
git clone https://github.com/your-username/Sudoku-Solver.git
2. Navigate to the project directory:
cd Sudoku-Solver
3. Compile the program:
g++ sudoku_solver.cpp -o sudoku
4. Run the executable:
./sudoku
📂 Project Structure
Sudoku-Solver/
│
├── sudoku_solver.cpp
└── README.md
###Author 
Harsh Tomar
