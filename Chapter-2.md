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
The Fibonacci Sequence is a homogenous second-order linear recurrence with constant coefficients. To find the next number in the series, you sum the two numbers preceding it. The pseudo-code for finding this by recursing to the beginning is:
```
func fiboCreator(n)
   if n <= 1 return n
   else return fiboCreator(n - 1) + fiboCreator(n - 2)
```
Time complexity: Theta(x^n)

This is all very good if you want a number relatively early on in the Fibonacci Sequence, but what if you want the 400,000th number? That is going to take a LOT of time to compute.

Consider the much more time-efficient approach where you add as you go:
```
func fabulousFiboFinder(n)
   FibArray[0] = 0
   FibArray[1] = 1
   for index = 2 to index = n
      FibArray[index] = FibArray[index - 1] + FibArray[index - 2]
      index = index + 1
   return FibArray[n]
```
This algorithm only makes n - 1 additions, making this algorithm O(n).

## 2.6 Empirical Analysis of Algorithms

## 2.7 Algorithm Visualization

