# output/run_output.txt (verbatim output of the verification kit, 2026-12-14)

```text
$ python3 verify.py
hypotheses (H1)-(H3) hold for n = 4..2000: True
control n=4 with cost(D)=22: allocations=1048576 EFX=144 witness owner list=[0, 1, 2, 3, 0, 1, 2, 3, 3, 3]
I_4: agents=4 chores=10 allocations=1048576 EFX=0
RESULT: no EFX allocation for n = 4..4

$ gcc -O2 -o brute brute.c && gcc -O2 -o typed typed.c
$ python3 gen.py 4 | ./brute
n=4 m=10 allocations=1048576 EFX=0
$ python3 gen.py 5 | ./brute
n=5 m=12 allocations=244140625 EFX=0

# canonical family I_n = I(2, n-2; (n+1)^2, n^2+n+1, n+3), typed enumeration
$ ./typed 2 2 25 21 7
t1=2 t2=2 n=4 chores=10 r=25 d=21 q=7 count_matrices=32000 EFX=0
$ ./typed 2 3 36 31 8
t1=2 t2=3 n=5 chores=12 r=36 d=31 q=8 count_matrices=857500 EFX=0
$ ./typed 2 4 49 43 9
t1=2 t2=4 n=6 chores=14 r=49 d=43 q=9 count_matrices=21337344 EFX=0
$ ./typed 2 5 64 57 10
t1=2 t2=5 n=7 chores=16 r=64 d=57 q=10 count_matrices=502020288 EFX=0

# other members of the general theorem
$ ./typed 3 3 37 32 8
t1=3 t2=3 n=6 chores=14 r=37 d=32 q=8 count_matrices=24004512 EFX=0
$ ./typed 3 2 36 31 8
t1=3 t2=2 n=5 chores=12 r=36 d=31 q=8 count_matrices=857500 EFX=0
$ ./typed 2 4 80 73 12
t1=2 t2=4 n=6 chores=14 r=80 d=73 q=12 count_matrices=21337344 EFX=0
$ ./typed 2 2 40 34 10
t1=2 t2=2 n=4 chores=10 r=40 d=34 q=10 count_matrices=32000 EFX=0

# controls: one hypothesis broken each time, the checker must find EFX allocations
$ ./typed 2 2 25 22 7
t1=2 t2=2 n=4 chores=10 r=25 d=22 q=7 count_matrices=32000 EFX=4
first EFX count matrix (rows = agents, columns = A D B C):
  0 1 3 0
  1 0 0 1
  1 0 0 1
  1 0 0 1
$ ./typed 2 2 25 20 7
t1=2 t2=2 n=4 chores=10 r=25 d=20 q=7 count_matrices=32000 EFX=4
first EFX count matrix (rows = agents, columns = A D B C):
  0 1 1 1
  1 0 2 0
  1 0 0 1
  1 0 0 1
$ ./typed 2 2 24 20 7
t1=2 t2=2 n=4 chores=10 r=24 d=20 q=7 count_matrices=32000 EFX=12
first EFX count matrix (rows = agents, columns = A D B C):
  0 0 3 3
  1 0 0 0
  1 0 0 0
  1 1 0 0

# known instance of He and Tao (n=4, 13 chores: 3 x 20|20, 5 x 1|7, 5 x 7|1) and the same with 19 in place of 20
$ ./brute < ht13.txt
n=4 m=13 allocations=67108864 EFX=0
$ sed 's/20/19/g' ht13.txt | ./brute
n=4 m=13 allocations=67108864 EFX=1680
first EFX allocation (owner of each chore): 0 0 2 1 1 1 1 1 1 1 3 3 3

# the Theorem on every triple (r, d, q) of a box that satisfies (H1)-(H3)
$ python3 box_test.py
t1=2 t2=2: q<=12, r in (S, S+3]: triples satisfying (H1)-(H3) tested=63, with an EFX allocation=0
t1=2 t2=3: q<=10, r in (S, S+2]: triples satisfying (H1)-(H3) tested=12, with an EFX allocation=0
t1=3 t2=2: q<=10, r in (S, S+2]: triples satisfying (H1)-(H3) tested=12, with an EFX allocation=0
t1=3 t2=3: q<=9, r in (S, S+1]: triples satisfying (H1)-(H3) tested=3, with an EFX allocation=0
```
