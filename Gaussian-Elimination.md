# Definition
Gaussian Elimination is a algorithm to solve system of equations.
# Example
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
3. 
```

## Analyze

Upper bound (might be better than this)
`gcd(n) \in O(n)`