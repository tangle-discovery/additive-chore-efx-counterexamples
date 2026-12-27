# src/box_test.py

```python
#!/usr/bin/env python3
"""Tests the Theorem of proof.md beyond the single member I_n: for small type sizes it runs
./typed on EVERY integer triple (r, d, q) in a box that satisfies (H1)-(H3) and reports how many
of them have an EFX allocation (the Theorem says: none)."""
import subprocess, sys

def hyp(t1, t2, r, d, q):
    rho = r - d
    return (d > 0 and r > max((t1 + 1) + (t2 + 1) * q, (t1 + 1) * q + (t2 + 1))
            and max(t1, t2) + 2 <= rho <= q - 3)

for (t1, t2, qmax, slack) in [(2, 2, 12, 3), (2, 3, 10, 2), (3, 2, 10, 2), (3, 3, 9, 1)]:
    tested = bad = 0
    for q in range(1, qmax + 1):
        smax = max((t1 + 1) + (t2 + 1) * q, (t1 + 1) * q + (t2 + 1))
        for r in range(smax + 1, smax + 1 + slack):
            for d in range(1, r):
                if hyp(t1, t2, r, d, q):
                    out = subprocess.run(["./typed", str(t1), str(t2), str(r), str(d), str(q)],
                                         capture_output=True, text=True).stdout.splitlines()[0]
                    tested += 1
                    if not out.endswith("EFX=0"):
                        bad += 1
                        print("COUNTEREXAMPLE TO THE THEOREM:", out)
    print("t1=%d t2=%d: q<=%d, r in (S, S+%d]: triples satisfying (H1)-(H3) tested=%d, with an EFX allocation=%d"
          % (t1, t2, qmax, slack, tested, bad))
```
