# No EFX allocation with n agents and 2n+2 chores, for every n ≥ 4

**Result.** For every n ≥ 4 the instance I_n below has n agents, exactly 2n+2 chores, strictly positive integer additive costs, and no EFX allocation.

Status of each part: the proof in sections 2 to 4 covers every n ≥ 4 and was written and checked by one author in one session; it has not been read by a second person. Section 5 is an exact computer enumeration that confirms it for n = 4, 5, 6, 7.

## 1. The instance I_n

Fix n ≥ 4. Agents 1 and 2 are **type 1**; agents 3, …, n are **type 2**. There are four kinds of chores.

| kind | number of chores | cost for a type-1 agent | cost for a type-2 agent |
|---|---|---|---|
| A | n − 1 | (n+1)² | (n+1)² |
| D | 1 | n² + n + 1 | n² + n + 1 |
| B | 3 | 1 | n + 3 |
| C | n − 1 | n + 3 | 1 |

Number of chores: (n − 1) + 1 + 3 + (n − 1) = 2n + 2. Every cost is a positive integer. Costs are additive.

For n = 4 this is 10 chores with cost rows

```
agents 1,2:  25 25 25 | 21 | 1 1 1 | 7 7 7
agents 3,4:  25 25 25 | 21 | 7 7 7 | 1 1 1
```

## 2. A more general family, and the theorem

The proof uses only three inequalities, so it is stated for a family that contains I_n.

Let t_1, t_2 ≥ 2 be integers, n = t_1 + t_2, and let r, d, q be positive numbers. Write ρ = r − d. The instance I(t_1, t_2; r, d, q) has t_1 agents of type 1, t_2 agents of type 2, and these chores:

| kind | number of chores | cost for type 1 | cost for type 2 |
|---|---|---|---|
| A | n − 1 | r | r |
| D | 1 | d | d |
| U_1 (called B above) | t_1 + 1 | 1 | q |
| U_2 (called C above) | t_2 + 1 | q | 1 |

It has (n − 1) + 1 + (t_1 + 1) + (t_2 + 1) = 2n + 2 chores. For s in {1, 2} write s' for the other type. A type-s agent pays 1 for each chore of U_s and q for each chore of U_s'.

**Hypotheses.**

- (H1) r > (t_s + 1) + (t_s' + 1)·q for s = 1 and for s = 2.
- (H2) ρ ≥ max(t_1, t_2) + 2.
- (H3) ρ ≤ q − 3.

**Theorem.** If t_1, t_2 ≥ 2 and (H1), (H2), (H3) hold, then I(t_1, t_2; r, d, q) has no EFX allocation.

**I_n is a member.** I_n = I(2, n − 2; (n+1)², n² + n + 1, n + 3), so t_1 = 2, t_2 = n − 2 ≥ 2, q = n + 3 and ρ = (n+1)² − (n² + n + 1) = n.

- (H1), s = 1: 3 + (n − 1)(n + 3) = n² + 2n = (n+1)² − 1 < r.
- (H1), s = 2: (n − 1) + 3(n + 3) = 4n + 8, and r − (4n + 8) = n² − 2n − 7 = (n − 1)² − 8 ≥ 1 because n ≥ 4.
- (H2): max(2, n − 2) + 2 = n = ρ, because n ≥ 4.
- (H3): q − 3 = n = ρ.

So the Theorem gives the Result.

## 3. Notation and two lemmas

Assume t_1, t_2 ≥ 2 and (H1) to (H3). Three consequences are used below:

- (F1) 0 < ρ, so d < r. (By (H2).)
- (F2) q ≥ ρ + 3 ≥ max(t_1, t_2) + 5, so q > t_s + 1 for both s. (By (H3), (H2).)
- (F3) t_s + 1 ≤ ρ − 1 for both s. (By (H2).)

The chores of kinds A and D are **big** (there are n of them); the chores of U_1 and U_2 are **small** (there are n + 2 of them). For a set S of chores and a type s write P_s(S) for its cost to a type-s agent. For a set E of small chores,

P_s(E) = |E ∩ U_s| + q·|E ∩ U_s'|.

By (H1), the cost of all small chores together is less than r for either type: P_s(U_1 ∪ U_2) = (t_s + 1) + (t_s' + 1)q < r.

Let X = (X_1, …, X_n) be an allocation and suppose it is EFX. Recall the definition: for every agent i with X_i nonempty, every g in X_i and every j ≠ i, c_i(X_i − g) ≤ c_i(X_j). An agent of type s has c_i = P_s.

**Lemma 1.** Every bundle contains exactly one big chore.

*Proof.* Suppose a bundle X_i contains at least two big chores, and let s be the type of agent i. There is only one D, so X_i contains an A-chore, and we can choose a big chore g in X_i such that X_i − g still contains an A-chore (take g = D if D is in X_i, otherwise any A-chore of X_i). Then P_s(X_i − g) ≥ r. The other n − 1 bundles contain at most n − 2 big chores in total, so some bundle X_j with j ≠ i contains no big chore. It consists of small chores, so P_s(X_j) ≤ P_s(U_1 ∪ U_2) < r ≤ P_s(X_i − g). This violates EFX. Hence every bundle has at most one big chore. There are n big chores and n bundles, so every bundle has exactly one. ∎

By Lemma 1 exactly one agent, call her **z**, holds D, and each of the other n − 1 agents holds exactly one A-chore; call them **A-holders**. For every agent i let E_i be the set of small chores in X_i (her *extras*). So X_z = {D} ∪ E_z and X_i = {one A-chore} ∪ E_i for an A-holder i. All n + 2 small chores are allocated, so

|E_1| + … + |E_n| = n + 2.  (1)

**Lemma 2.** Let i be an A-holder of type s.

- (a) If E_i is nonempty, then P_s(E_z) ≥ ρ.
- (b) If some other A-holder j has E_j empty, then |E_i| ≤ 1.
- (c) Let σ be the type of z and let g be a chore in E_z. Then P_σ(E_i) ≥ P_σ(E_z − g) − ρ.

*Proof.* (a) Take g in E_i. Then P_s(X_i − g) = r + P_s(E_i − g) ≥ r, and EFX of agent i towards z gives r ≤ P_s(X_z) = d + P_s(E_z), that is P_s(E_z) ≥ r − d = ρ.

(b) Suppose |E_i| ≥ 2 and take g in E_i. Then E_i − g is nonempty and all costs are strictly positive, so P_s(X_i − g) = r + P_s(E_i − g) > r = P_s(X_j), because X_j is a single A-chore. This violates EFX of agent i towards j.

(c) EFX of agent z towards i, removing g from X_z: d + P_σ(E_z − g) ≤ P_σ(X_i) = r + P_σ(E_i). ∎

## 4. Proof of the Theorem

Suppose X is an EFX allocation and keep the notation above. Let σ be the type of z and σ' the other type. Put

x = |E_z ∩ U_σ| (small chores of z that cost her 1),  y = |E_z ∩ U_σ'| (small chores of z that cost her q).

Then P_σ(E_z) = x + q·y and P_σ'(E_z) = q·x + y. Also x ≤ t_σ + 1 ≤ ρ − 1 and y ≤ t_σ' + 1 ≤ ρ − 1 by (F3).

Among the A-holders, t_σ − 1 ≥ 1 have type σ (all type-σ agents except z) and t_σ' ≥ 2 have type σ'.

**Case 0: x = 0 and y = 0.** Then P_s(E_z) = 0 < ρ for both types, so by Lemma 2(a) every A-holder has no extras. Then no small chore is allocated, contradicting (1).

**Case 1: x ≥ 1 and y = 0.** Then P_σ(E_z) = x ≤ ρ − 1 < ρ. By Lemma 2(a) every A-holder of type σ has no extras, and there is at least one such A-holder. By Lemma 2(b) every other A-holder has at most one extra; these are the t_σ' A-holders of type σ' (the remaining A-holders of type σ have none). Hence the number of allocated small chores is at most x + t_σ' ≤ (t_σ + 1) + t_σ' = n + 1, contradicting (1).

**Case 2: x = 0 and y ≥ 1.** Then P_σ'(E_z) = y ≤ ρ − 1 < ρ. By Lemma 2(a) every A-holder of type σ' has no extras, and there are t_σ' ≥ 2 of them. By Lemma 2(b) each of the t_σ − 1 A-holders of type σ has at most one extra. Hence the number of allocated small chores is at most y + (t_σ − 1) ≤ (t_σ' + 1) + (t_σ − 1) = n, contradicting (1).

**Case 3: x ≥ 1 and y ≥ 1.** Take g in E_z ∩ U_σ; it costs z exactly 1, so P_σ(E_z − g) = (x − 1) + q·y. For an A-holder i put u_i = |E_i ∩ U_σ| and v_i = |E_i ∩ U_σ'|, so P_σ(E_i) = u_i + q·v_i. Lemma 2(c) and (H3) give, for every A-holder i,

u_i + q·v_i ≥ (x − 1) + q·y − ρ ≥ (x − 1) + q·y − (q − 3) = q·(y − 1) + x + 2.  (2)

*Claim.* Every A-holder i has v_i ≥ y, or has v_i = y − 1 and u_i ≥ x + 2.

Indeed, u_i ≤ |U_σ| = t_σ + 1 < q by (F2). If v_i ≤ y − 2, then u_i + q·v_i < q + q·(y − 2) = q·(y − 1), contradicting (2). If v_i = y − 1, then (2) reads u_i ≥ x + 2.

Let k be the number of A-holders with v_i ≥ y. The chores of U_σ' held by z and by these k agents are distinct, so (k + 1)·y ≤ |U_σ'| = t_σ' + 1. Since y ≥ 1, this gives k ≤ t_σ'. So at least (n − 1) − t_σ' = t_σ − 1 A-holders have u_i ≥ x + 2 ≥ 3. Counting the chores of U_σ held by z and by these agents:

t_σ + 1 = |U_σ| ≥ x + 3·(t_σ − 1) ≥ 1 + 3·t_σ − 3 = 3·t_σ − 2,

so 2·t_σ ≤ 3, contradicting t_σ ≥ 2.

Cases 0 to 3 cover all values of (x, y), and each ends in a contradiction. So no EFX allocation exists. ∎

**Where each assumption enters.** (H1) is used only in Lemma 1; (H2) only through x, y ≤ ρ − 1 in Cases 0 to 2 and through (F2); (H3) only in (2); t_σ ≥ 2 and t_σ' ≥ 2 in Cases 1 to 3 (this is where n ≥ 4 is needed); strict positivity of costs in Lemma 2(b). The proof nowhere uses that costs are integers.

## 5. Exact enumeration

Code: [src/verify.py](src/verify.py.md), [src/brute.c](src/brute.c.md), [src/gen.py](src/gen.py.md), [src/typed.c](src/typed.c.md), [src/box_test.py](src/box_test.py.md). Full output: [output/run_output.md](output/run_output.md).

| what was enumerated | program | result |
|---|---|---|
| I_4, all 4^10 = 1,048,576 allocations | `python3 verify.py` | 0 EFX allocations |
| I_4, all 4^10 allocations | `python3 gen.py 4 \| ./brute` | 0 EFX allocations |
| I_5, all 5^12 = 244,140,625 allocations | `python3 gen.py 5 \| ./brute` | 0 EFX allocations |
| I_4, I_5, I_6, I_7, all count matrices (32,000; 857,500; 21,337,344; 502,020,288) | `./typed 2 n−2 (n+1)² n²+n+1 n+3` | 0 EFX allocations each |
| four other members of the family of section 2 (n = 4, 5, 6) | `./typed …` | 0 EFX allocations each |
| every integer triple (r, d, q) meeting (H1) to (H3) in a box, for type sizes (2,2), (2,3), (3,2), (3,3): 90 instances | `python3 box_test.py` | 0 of the 90 has an EFX allocation |

`verify.py` and `brute.c` are two independent programs that go through every allocation and apply the EFX definition directly; they do not use the proof. `typed.c` enumerates count matrices (how many chores of each kind each agent holds). Chores of one kind have identical cost vectors, so whether an allocation is EFX depends only on its count matrix, and every allocation has one; `typed.c` agrees with the full enumerations at n = 4 and n = 5 and reaches n = 6 and n = 7.

**The checker can fail.** Run on instances that break one hypothesis each, it finds EFX allocations:

| instance (n = 4, q = 7) | hypothesis broken | EFX count matrices found |
|---|---|---|
| r = 25, d = 22 (ρ = 3) | (H2) | 4 |
| r = 25, d = 20 (ρ = 5) | (H3) | 4 |
| r = 24, d = 20 | (H1), r equals the small total 24 | 12 |

It also reproduces the known 13-chore instance of He and Tao for n = 4 (0 EFX allocations among 4^13) and finds 1,680 EFX allocations when their large cost 20 is replaced by 19.

To re-run everything (about one minute on one core):

```
python3 verify.py
gcc -O2 -o brute brute.c && gcc -O2 -o typed typed.c
python3 gen.py 4 | ./brute
python3 gen.py 5 | ./brute
./typed 2 2 25 21 7
./typed 2 3 36 31 8
./typed 2 4 49 43 9
./typed 2 5 64 57 10
python3 box_test.py
```

## 6. Relation to the sources, and what stays open

- He and Tao (arXiv:2606.08872, version 3, Theorem 1 and Appendix A) use n − 1 chores of a common large cost and two groups of 2⌈n/2⌉ + 1 chores, n + 1 + 4⌈n/2⌉ chores in all (13 for n = 4). I_n keeps their two agent types and their n − 1 large chores, and adds one chore D whose cost is n below the large cost. Then every bundle holds exactly one big chore (Lemma 1), and n + 2 small chores are enough for the counting argument. I_n has four cost levels and four kinds of chores; theirs has three and three.
- Kobayashi, Mahara and Sakamoto (arXiv:2305.04168, abstract, case (i)) prove that an EFX allocation exists whenever the number of chores is at most 2n. So for n ≥ 4 the only count not settled by their theorem and this page is 2n + 1 chores. That case is **unknown** here; it was not attempted.
- The bound n ≥ 4 in the statement cannot be lowered to n = 3: arXiv:2609.10585 ("EFX Allocations for Three Agents and Seven or Eight Chores"; only its abstract was read) states that every instance with three agents and seven or eight chores has an EFX allocation, and 8 = 2n + 2 for n = 3. The proof here needs two agents of each type, which is where n ≥ 4 enters.
- Whether this 2n+2 bound already appears in the literature is **unknown**. One web search on 2026-12-14 returned the two named sources, arXiv:2609.10585 and papers citing He and Tao, and none of the returned summaries states an instance with fewer chores than He and Tao's. That is one search, not a literature review.
