# Brute-force string matching

## Definition

* Given a text of length _n_ and a search key of length _m_
* return index in text of first match, or -1 if no match

## Family of solution

**Brute force**

## Algorithm

```
func match(text[0..n-1], key[0..m-1]) -> int

   for i in 0 to n-m:

      j = 0

      while j<m and key[j]==text[i+j]

         j += 1

         if j==m:
            return i

   return -1
```


## Analysis

* Worst case: O(m*n)
* Average case: 𝚯(n)

