# GCD

## Definition

The greatest common denominator of two non-negative integers is the largest integer that divides evenly into both m and n

## Example algorithm: Euclid's algorithm

```
func gcd(int m, int n) 

   while n != 0:
      
     r = m % n
     m = n
     n = r
```

## Analyze

Upper bound (might be better than this)
`gcd(n) \in O(n)`
