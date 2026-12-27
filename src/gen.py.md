# src/gen.py

```python
# Writes the instance I_n (n agents, 2n+2 chores) in the input format of brute.c:
#   first line "n m", then n rows of m positive integers c_i(g).
# Agents 1,2 are type 1; agents 3..n are type 2.
# Chores: A (n-1 chores) cost (n+1)^2 to all; D (1 chore) cost n^2+n+1 to all;
#         B (3 chores) cost 1 to type 1 and n+3 to type 2; C (n-1 chores) cost n+3 to type 1 and 1 to type 2.
import sys
n = int(sys.argv[1])
r, d, q = (n + 1) ** 2, n * n + n + 1, n + 3
row1 = [r] * (n - 1) + [d] + [1] * 3 + [q] * (n - 1)
row2 = [r] * (n - 1) + [d] + [q] * 3 + [1] * (n - 1)
assert len(row1) == 2 * n + 2 and min(row1 + row2) > 0
print(n, 2 * n + 2)
for i in range(n):
    print(*(row1 if i < 2 else row2))
```
