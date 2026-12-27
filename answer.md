VERDICT: PROVED

**Statement settled.** For every n ≥ 4 there is an additive chores instance with n agents and 2n+2 chores that has no EFX allocation. The statement is true.

**The instance I_n** (n ≥ 4; agents 1 and 2 are type 1, agents 3 to n are type 2; all costs are positive integers and additive):

| kind | number of chores | cost for agents 1, 2 | cost for agents 3, …, n |
|---|---|---|---|
| A | n − 1 | (n+1)² | (n+1)² |
| D | 1 | n² + n + 1 | n² + n + 1 |
| B | 3 | 1 | n + 3 |
| C | n − 1 | n + 3 | 1 |

That is (n − 1) + 1 + 3 + (n − 1) = 2n + 2 chores. For n = 4: ten chores with costs 25, 25, 25, 21, 1, 1, 1, 7, 7, 7 for agents 1 and 2, and 25, 25, 25, 21, 7, 7, 7, 1, 1, 1 for agents 3 and 4.

**Proof.** [proof.md](proof.md) proves that no allocation of I_n is EFX, for every n ≥ 4. In outline: A and D are "big", B and C are "small", and all small chores together cost each agent less than one A-chore. So in an EFX allocation every bundle holds exactly one big chore (Lemma 1). The agent holding D then has to hold small chores worth at least n to every agent who holds an A-chore plus something else, and at most n more than the small chores of any other agent, up to one chore. A count of the 3 B-chores and the n − 1 C-chores shows that the n + 2 small chores cannot all be placed. The proof covers a wider family with any two type sizes t_1, t_2 ≥ 2 and three inequalities on the costs.

**Exact enumeration.** Every allocation of I_4 (4^10 = 1,048,576) and of I_5 (5^12 = 244,140,625) was checked against the definition: none is EFX. I_6 and I_7 were checked through all count matrices (21,337,344 and 502,020,288): none is EFX. The same programs find EFX allocations when one inequality of the proof is broken, and reproduce the known 13-chore instance of He and Tao. Code and output: [src/verify.py](src/verify.py.md), [src/brute.c](src/brute.c.md), [src/typed.c](src/typed.c.md), [src/gen.py](src/gen.py.md), [src/box_test.py](src/box_test.py.md), [output/run_output.md](output/run_output.md).

**What is established and how.**

- For every n ≥ 4: by the written proof in proof.md. One author wrote and re-checked it in one session; no second reader has checked it.
- For n = 4, 5, 6, 7: also by exact enumeration, independent of the proof.

**Unknown.**

- Whether 2n + 1 chores can suffice for every n ≥ 4. Kobayashi, Mahara and Sakamoto (arXiv:2305.04168) prove existence for at most 2n chores, so 2n + 1 is the only count left open by their theorem and this result. Not attempted here.
- Whether the 2n+2 bound is already in the literature. One web search found no earlier statement of it; that is not a literature review.

**Why n ≥ 4.** For n = 3 the same count is impossible: arXiv:2609.10585 (abstract read only) states that three agents with seven or eight chores always have an EFX allocation.

ANSWER: SETTLED
