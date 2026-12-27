# src/brute.c

```c
// Exact brute-force EFX enumeration for additive chores.
// Input (stdin): n m, then n rows of m positive integers (costs c_i(g)).
// Enumerates all n^m allocations; prints number of EFX allocations and the first one found.
#include <stdio.h>
#include <stdlib.h>
#define MAXN 10
#define MAXM 40
static int n,m; static long long c[MAXN][MAXM];
static int owner[MAXM];
static long long bc[MAXN][MAXN]; // bc[i][j] = c_i(X_j)
static long long cntEFX=0, total=0; static int first[MAXM]; static int have=0;
static int is_efx(void){
  for(int i=0;i<n;i++){
    long long mn=-1;
    for(int g=0;g<m;g++) if(owner[g]==i && (mn<0||c[i][g]<mn)) mn=c[i][g];
    if(mn<0) continue;               // empty bundle: nothing to check
    long long tau=bc[i][i]-mn;       // removing the cheapest chore is the binding case
    for(int j=0;j<n;j++) if(j!=i && tau>bc[i][j]) return 0;
  }
  return 1;
}
static void rec(int g){
  if(g==m){ total++; if(is_efx()){ if(!have){have=1; for(int h=0;h<m;h++) first[h]=owner[h];} cntEFX++; } return; }
  for(int j=0;j<n;j++){
    owner[g]=j; for(int i=0;i<n;i++) bc[i][j]+=c[i][g];
    rec(g+1);
    for(int i=0;i<n;i++) bc[i][j]-=c[i][g];
  }
}
int main(void){
  if(scanf("%d %d",&n,&m)!=2) return 2;
  for(int i=0;i<n;i++) for(int g=0;g<m;g++){ if(scanf("%lld",&c[i][g])!=1) return 2; if(c[i][g]<=0){printf("NONPOSITIVE COST\n"); return 3;} }
  rec(0);
  printf("n=%d m=%d allocations=%lld EFX=%lld\n",n,m,total,cntEFX);
  if(have){ printf("first EFX allocation (owner of each chore):"); for(int g=0;g<m;g++) printf(" %d",first[g]); printf("\n"); }
  return 0;
}
```
