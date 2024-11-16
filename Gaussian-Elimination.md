# Definition
Gaussian Elimination is a algorithm to solve system of equations.
# Explanation
The system of equations will be of n linear equations with n unknowns

```
1. Take your system of equations and make them into a matrix form:
A = |a11 a12| , b = |b1|
    |a21 a22| ,     |b2|
2. Then convert your matrix into a upper triangular matrix:
A' = |a11' a12'| , b = |b1'|
     |0   a22'| ,      |b2'|
  a. This conversion process can be done by exchanging equations of the system, replacing equations with non-zero multiples, and replacing equations with the sum or difference of two others.
  b. These conversion tools can be used in the gaussian elimination process, this is when the first non-zero term of the matrix is used to eliminate all of the non-zero terms below it. Once they have all been eliminated you can go down and to the right to find your next "pivot" point.
3. The newly created upper triangular matrix will go through the back substitution process and solve the system of equations.
```
# Algorithm
```
ALGORITHM BetterForwardElimination(A[1..n, 1..n], b[1..n])
//Implements Gaussian elimination with partial pivoting
//Input: Matrix A[1..n, 1..n] and column-vector b[1..n]
//Output: An equivalent upper-triangular matrix in place of A and the
//corresponding right-hand side values in place of the (n + 1)st column
for i ← 1 to n do A[i, n + 1]← b[i] //appends b to A as the last column
for i ← 1 to n − 1 do
  pivotrow ← i
  for j ← i + 1 to n do
    if |A[j, i]| > |A[pivotrow, i]| pivotrow ← j
  for k ← i to n + 1 do
    swap(A[i, k], A[pivotrow, k])
  for j ← i + 1 to n do
    temp ← A[j, i] / A[i, i]
  for k ← i to n + 1 do
    A[j, k]← A[j, k] − A[i, k] ∗ temp
```

## Analyze
The algorithm of gaussian elimination is cubic time O(n3), while the back substitution is squared time, this is not enough to change the overall efficiency of solving n linear equations with n unknowns resulting in an overall efficiency of O(n3).