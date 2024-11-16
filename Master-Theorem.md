# Master Theorem

## Statement
We have a recurrence of the form 
 * $$T(n)=aT(n/b)+f(n)$$, where $$a≥1$$ and $$b>1$$. 
    - $$n/b$$ can mean a nearby integer.

## Compare $$a$$ to $$b^d$$
- Case 1: If $$ a < b^d$$, then $$T(n)$$ is $$\Theta(n^d)$$.
- Case 2: If $$ a = b^d$$, then $$T(n)$$ is $$\Theta(n^d log n)$$.
- Case 3: If $$ a > b^d$$, then $$T(n)$$ is $$\Theta(n^k)$$, where $$k = log_ba$$.

