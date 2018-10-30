Branch and Bound is a method used to solve LP problems that restrain the variables as whole numbers or binary. The algorithm that uses this method is:
1. Solve the problem without restraining the variables as integers or binary. 
2. Assign the solution as the “roof” (there won’t be solutions better than this one).
3. Set 2 different problems, adding 1 restriction to each one:
       a. The variable selected is at least the closest integer above the result for that variable (or in case it’s binary, to 1).
       b. The variable selected is equal or less than the closest integer below the result of that variable (or in case it’s binary, to 0).
4. The new 2 problems are solved, and if there is an answer, it is kept as a “new roof”. If there is no solution, that problem is discarted. 
5. Select a new variable that has not been set as integer or binary.
6. Repeat steps 3 to 5 until a solution is found where every variable is correctly restrained or until the program finds there is no solution.
