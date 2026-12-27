# src/typed.c

```c
// Exact enumeration of ALL allocations of the two-type instance I(t1,t2; r,d,q), up to the
// obvious symmetry: chores of one kind have identical cost vectors, so whether an allocation
// is EFX depends only on its count matrix cnt[i][k] = number of kind-k chores held by agent i.
// Every allocation has a count matrix and every count matrix is enumerated, so "EFX=0" below
// means that no allocation at all is EFX.
//
// Agents: 0..t1-1 are type 1, t1..n-1 are type 2 (n = t1+t2).
// Kinds:  0 = A (n-1 chores, cost r | r)      1 = D (1 chore, cost d | d)
//         2 = B (t1+1 chores, cost 1 | q)     3 = C (t2+1 chores, cost q | 1)
// usage: typed t1 t2 r d q
#include <stdio.h>
#include <stdlib.h>
#define MAXN 12
#define K 4
static int n, t1, t2;
static long long cost[2][K];
static int mult[K], cnt[MAXN][K];
static unsigned long long matrices = 0, efx = 0;
static int first[MAXN][K], have = 0;

static int is_efx(void) {
  long long bc[2][MAXN];                       // bc[t][j] = cost of bundle j for an agent of type t
  for (int t = 0; t < 2; t++) for (int j = 0; j < n; j++) {
    long long s = 0; for (int k = 0; k < K; k++) s += cnt[j][k] * cost[t][k]; bc[t][j] = s; }
  for (int i = 0; i < n; i++) {
    int t = (i < t1) ? 0 : 1; long long mn = -1;
    for (int k = 0; k < K; k++) if (cnt[i][k] && (mn < 0 || cost[t][k] < mn)) mn = cost[t][k];
    if (mn < 0) continue;                      // empty bundle
    long long tau = bc[t][i] - mn;             // worst case: remove the cheapest chore
    for (int j = 0; j < n; j++) if (j != i && tau > bc[t][j]) return 0;
  }
  return 1;
}
static void rec(int k, int i, int rem) {
  if (k == K) { matrices++; if (is_efx()) { if (!have) { have = 1; for (int a = 0; a < n; a++) for (int b = 0; b < K; b++) first[a][b] = cnt[a][b]; } efx++; } return; }
  if (i == n - 1) { cnt[i][k] = rem; rec(k + 1, 0, (k + 1 < K) ? mult[k + 1] : 0); return; }
  for (int c = 0; c <= rem; c++) { cnt[i][k] = c; rec(k, i + 1, rem - c); }
}
int main(int argc, char **argv) {
  if (argc != 6) { fprintf(stderr, "usage: typed t1 t2 r d q\n"); return 2; }
  t1 = atoi(argv[1]); t2 = atoi(argv[2]); n = t1 + t2;
  long long r = atoll(argv[3]), d = atoll(argv[4]), q = atoll(argv[5]);
  if (n > MAXN || r <= 0 || d <= 0 || q <= 0) return 2;
  mult[0] = n - 1; mult[1] = 1; mult[2] = t1 + 1; mult[3] = t2 + 1;
  cost[0][0] = r; cost[0][1] = d; cost[0][2] = 1; cost[0][3] = q;
  cost[1][0] = r; cost[1][1] = d; cost[1][2] = q; cost[1][3] = 1;
  rec(0, 0, mult[0]);
  printf("t1=%d t2=%d n=%d chores=%d r=%lld d=%lld q=%lld count_matrices=%llu EFX=%llu\n",
         t1, t2, n, mult[0] + mult[1] + mult[2] + mult[3], r, d, q, matrices, efx);
  if (have) { printf("first EFX count matrix (rows = agents, columns = A D B C):\n");
    for (int a = 0; a < n; a++) printf("  %d %d %d %d\n", first[a][0], first[a][1], first[a][2], first[a][3]); }
  return 0;
}
```
