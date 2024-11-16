# Coin row problem

## Definition

* Given a row of _n_ coins
* Determine max amount of money that can be picked up
  - Subject to constraint that no two adjacent coins can be picked up

## Family of problem

* [[Dynamic programming]]


## Algorithm

```
func maxNonAdjacent(coins[1..n]) -> int

   define array F[1..n]

   F[0] = 0

   F[1] = coins[1]

   for i in 2..n:

      F[i] = max( F[i-2] + coins[i],
                  F[i-1])

   return F[n]
```