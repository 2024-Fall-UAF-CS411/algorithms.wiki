# Fundamentals of the Analysis of Algorithm Efficiency

* Big O
* Big Omega
* Big Theta

## 2.1 The Analysis Framework

* Measuring an Input’s Size
* Units for Measuring Running Time
* Orders of Growth
* Efficiencies
  - Best-case 
  - Average-case
  - Worst-case

## 2.2 Asymptotic Notations and Basic Efficiency Classes

* Useful Property Involving the Asymptotic Notations
* Using Limits for Comparing Orders of Growth

## 2.3 Mathematical Analysis of Nonrecursive Algorithms

1. Decide on a parameter (or parameters) indicating an input’s size.
2. Identify the algorithm’s basic operation. (As a rule, it is located in the innermost loop.)
3.Check whether the number of times the basic operation is executed depends only on the size of an input. If it also depends on some additional property, the worst-case, average-case, and, if necessary, best-case efficiencies have to be investigated separately.
4. Set up a sum expressing the number of times the algorithm’s basic operation is executed.
5. Using standard formulas and rules of sum manipulation, either find a closed-form formula for the count or, at the very least, establish its order of growth.

## 2.4 Mathematical Analysis of Recursive Algorithms

1. Decide on a parameter (or parameters) indicating an input’s size.
2. Identify the algorithm’s basic operation.
3. Check whether the number of times the basic operation is executed can vary on different inputs of the same size; if it can, the worst-case, average-case, and best-case efficiencies must be investigated separately.
4. Set up a recurrence relation, with an appropriate initial condition, for the number of times the basic operation is executed.
5. Solve the recurrence or, at least, ascertain the order of growth of its solution.

## 2.5 Example: Computing the nth Fibonacci Number


## 2.6 Empirical Analysis of Algorithms

## 2.7 Algorithm Visualization

