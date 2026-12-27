# src/verify.py

```python
#!/usr/bin/env python3
"""Exact check of the 2n+2-chore instance I_n (standard library only).

  python3 verify.py            -> hypothesis check for n = 4..2000, full enumeration for n = 4
  python3 verify.py 5          -> same, full enumeration for n = 4 and n = 5 (slow in Python)

I_n: agents 1,2 are type 1, agents 3..n are type 2.
  A: n-1 chores, cost (n+1)^2 for every agent
  D: 1 chore,    cost n^2+n+1 for every agent
  B: 3 chores,   cost 1 for type 1, n+3 for type 2
  C: n-1 chores, cost n+3 for type 1, 1 for type 2
The enumeration visits every one of the n^(2n+2) allocations and applies the definition of EFX
literally (every agent, every chore of her bundle, every other agent)."""
import sys


def instance(n):
    r, d, q = (n + 1) ** 2, n * n + n + 1, n + 3
    row1 = [r] * (n - 1) + [d] + [1] * 3 + [q] * (n - 1)
    row2 = [r] * (n - 1) + [d] + [q] * 3 + [1] * (n - 1)
    return [row1 if i < 2 else row2 for i in range(n)]


def is_efx(cost, owner):
    n, m = len(cost), len(owner)
    for i in range(n):
        ci = cost[i]
        bundle = [0] * n
        for g in range(m):
            bundle[owner[g]] += ci[g]
        for g in range(m):
            if owner[g] == i:
                rest = bundle[i] - ci[g]          # c_i(X_i minus g)
                for j in range(n):
                    if j != i and rest > bundle[j]:
                        return False
    return True


def count_efx(cost):
    """Number of EFX allocations among all n^m allocations, and one witness if any."""
    n, m = len(cost), len(cost[0])
    owner = [0] * m
    total = efx = 0
    witness = None
    while True:
        total += 1
        if is_efx(cost, owner):
            efx += 1
            if witness is None:
                witness = owner[:]
        g = m - 1
        while g >= 0 and owner[g] == n - 1:
            owner[g] = 0
            g -= 1
        if g < 0:
            return total, efx, witness
        owner[g] += 1


def hypotheses(n):
    """The inequalities the proof uses, for t1 = 2, t2 = n-2."""
    t1, t2 = 2, n - 2
    r, d, q = (n + 1) ** 2, n * n + n + 1, n + 3
    rho = r - d
    s1 = (t1 + 1) + (t2 + 1) * q
    s2 = (t1 + 1) * q + (t2 + 1)
    return (t1 >= 2 and t2 >= 2 and r > max(s1, s2) and max(t1, t2) + 2 <= rho <= q - 3
            and min(r, d, q) > 0 and (n - 1) + 1 + (t1 + 1) + (t2 + 1) == 2 * n + 2)


if __name__ == "__main__":
    top = int(sys.argv[1]) if len(sys.argv) > 1 else 4
    assert all(hypotheses(n) for n in range(4, 2001))
    print("hypotheses (H1)-(H3) hold for n = 4..2000: True")
    # control: the checker must find EFX allocations when one hypothesis is broken (d = 22, rho = 3)
    bad = instance(4)
    for row in bad:
        row[3] = 22
    total, efx, witness = count_efx(bad)
    print("control n=4 with cost(D)=22: allocations=%d EFX=%d witness owner list=%s" % (total, efx, witness))
    assert efx > 0
    for n in range(4, top + 1):
        cost = instance(n)
        assert all(v > 0 for row in cost for v in row) and len(cost[0]) == 2 * n + 2
        total, efx, witness = count_efx(cost)
        print("I_%d: agents=%d chores=%d allocations=%d EFX=%d" % (n, n, len(cost[0]), total, efx))
        assert total == n ** (2 * n + 2) and efx == 0
    print("RESULT: no EFX allocation for n = 4..%d" % top)
```
