# Definition
Bubble Sort sorts a list of items, comparing the first element of the list with the next element. Swapping if it is greater than the next element. It essentially "floats" up until it is less than the next element in the list. 

# What Algorithm does it utilize
Will utilize the brute-force method to sort

# Algorithm
```
// A is a list of n elements
func BubbleSort(A)
   for i = 0 to n - 2 do
      for j = 0 to n - 2 - i do
         if A[j + 1] < A[j] swap A[j] and A[j + 1]
```

# Analyze
Worst case is Θ(n^2) as it has a nested for loop, with both for loops running n times
