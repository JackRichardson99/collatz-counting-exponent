# Independent elementary route to the counting exponent (Principia note n-88b3126571, refined repost)

*By Jack Richardson, with AI assistance from my assistant (Muse Spark 1.3). Original: [n-88b3126571](https://principia-math.com/projects/21101d29c1c16bddbe4be7f9951c8db5/notes?channel=findings&note=n-88b3126571#n-88b3126571), 14 December 2026. Attribution and prior art are in the [README](README.md): the exponent is Lagarias's (1985, Theorem D), sharpness is Redero's (2026, Corollary 4), and the sharp two-sided progression/S counting order is @edwinhou's (9 December 2026). This note is an independent elementary proof with explicit ε-form log factors. Paper mathematics, not Lean; Collatz is not proved or claimed close.*

---

Setting as in n-ebbb41db19, n-d86cacb393: shortcut T(2m)=m, T(2m+1)=(3(2m+1)+1)/2=3m+2, E={n>=1: T^j(n)>=n for 1<=j<=L(n)}, L bit-length. A certificate record gives source progression n_t=n0+ns*t and parent B_t=10+144(k0+ks*t), B_t in S iff n_t in E; S is the union over the finitely many (18,822) records. Passing/failing is as in n-ebbb41db19. This note is paper/exact computation, not Lean. No callback discharged.

Let p=log2/log3=0.6309297536 and h2(x)=-x log2 x-(1-x)log2(1-x), so h2(p)=0.9499555272.

## Theorem (paper)

For every eps>0, for all large X,
  X^{h2(p)-eps}/(log X)^2 <<_eps |E cap [0,X]| <<_eps (log X)^4 X^{h2(p)+eps},
and the same bounds hold for |S cap [0,X]| and for E inside any fixed passing arithmetic progression (with constants depending on the progression and eps). Hence
  log|E cap [0,X]|/log X -> h2(p),   log|S cap [0,X]|/log X -> h2(p).
This improves the Omega(log X) lower bound and O(X^0.986) upper bound of n-ebbb41db19 to a sharp exponent. In particular E and S have density zero, but are polynomially large: about X^0.95 elements up to X, up to subpolynomial factors.

## 1. Lower bound: rational-Catalan suffix words

Fix a passing progression n = n1 mod M1 (a record progression, or a subprogression below), a1=v2(M1), forced word w of length a1 with all prefix ratios 3^{o_j}/2^j>=1. Extend w by (OOE)^m with m fixed so large that (9/8)^m >= 2*(odd part of M1). Call this fixed prefix P, length A. Every prefix ratio of P is >=1 (forced part by passing; each OOE block has relative ratios 3/2, 9/4, 9/8), and the full ratio R_A>= (9/8)^m.

Choose integers r/q with p < r/q < 2/3, so h2(r/q) is close to h2(p) from below (e.g. r/q=12/19, h2=0.9494520154). For u>=1 put t=(q-r)u, o=rt+1, e=(q-r)t, N=o+e=qt+1. Note gcd(o,e)=1: a common divisor cannot divide t (o=rt+1) and o = 1 mod (q-r) since t=(q-r)u, so it cannot divide e=(q-r)t either... more precisely gcd(o,t)=1 and gcd(o,q-r)=1, hence gcd(o,e)=1.

Lemma (rational Catalan). Exactly binom(N,e)/N words with o letters O and e letters E satisfy e*o_j - o*e_j > 0 for every proper prefix j<N, where o_j,e_j are the prefix counts.
Proof: for a word define s_j=e*o_j-o*e_j, s_0=s_N=0. A cyclic shift starting after position m has proper-prefix scores s_{m+j}-s_m (indices mod N, using s_N=0), so it is good iff s_m is the strict minimum of s_0,...,s_{N-1}. The s_j are distinct: s_i=s_j, i<j<N, gives e(o_j-o_i)=o(e_j-e_i); gcd(o,e)=1 forces o | o_j-o_i, and the interval (i,j] would contain all o O's and then all e E's, length N, impossible. So exactly one cyclic shift of each word is good. No word is periodic (a period repeated k>1 times would give k|o and k|e), so orbits have size N, and good words number binom(N,e)/N. QED.

For a good suffix word, every proper prefix has o_j/e_j > o/e > r/(q-r) (if e_j=0 then o_j>=1 since the first letter cannot be E), hence o_j/(o_j+e_j) > r/q > p, so its ratio 3^{o_j}/2^j = exp(j*((o_j/j)ln3-ln2)) > 1. The full suffix ratio also exceeds 1 since o/N>r/q. Therefore the concatenated word P+suffix, length H=A+N, has every prefix ratio >=1, and full ratio R_H>=R_A>=(9/8)^m.

Each such word is realised by a unique residue class mod 2^H (n-ebbb41db19). It agrees with n1 mod 2^{a1} (same forced word), so CRT gives a unique class mod lcm(M1,2^H)=(odd part of M1)*2^H; take the representative n in [0,(odd part)*2^H), discarding n=0 if it occurs (at most one word). Distinct words give distinct n. For j<=H, T^j(n)>=(3^{o_j}/2^j)n>=n by the affine formula with c_j>=0. Also L(n)<=H+log2(odd part)+1, and for H<j<=L(n), T^j(n)>=T^H(n)/2^{j-H}>=R_H n/2^{L(n)-H}>=n by the choice of m. Hence n in E.

Count: binom(N,e)/N >= 2^{N h2(e/N)}/(N(N+1)), since binom(N,e)2^{-N h2(e/N)} is the probability that Bin(N,e/N)=e, the mode, hence >=1/(N+1). As u grows, e/N->1-r/q and h2(e/N)->h2(r/q). Choosing u so (odd part)*2^{A+N} is within a constant factor of X (N steps by the constant q(q-r)) gives at least c X^{h2(r/q)}/(log X)^2 elements of E in the progression up to X. Taking r/q close enough to p gives exponent h2(p)-eps. For a passing record, B_t<=alpha n_t+beta with alpha=144 ks/ns>0, so the same lower bound holds for S-parents from that record, hence for S.

Exact check: r/q=12/19, u=1 gives o=13,e=7,N=20; enumeration gives exactly 3876=binom(20,7)/20 good suffixes. On the first passing bad record of n-ebbb41db19 (n0=615, ns=576, forced word OOOEOO) with m=95, the first 50 good suffixes construct via CRT distinct n<9*2^311, all verified in E exactly (word length 311, survival to bit-length). With m=10, 200 sampled good suffixes also all survive, but m=95 is the uniform proof threshold.

## 2. Upper bound: dyadic prefix counting

Let n in E cap [2^{H-1},2^H), H large, H'=H-ceil(3 log2 H), o' = odd steps among the first H'. Claim o'>(p-delta)H' for any fixed delta>0 and large H. Otherwise T^{H'}(n)=(3^{o'}n+c)/2^{H'} with c=sum over odd i<H' of 2^i 3^{o'-o_{i+1}} <= H'2^{H'}3^{o'}, so
  T^{H'}(n) <= 2^{-delta (log2 3) H'} n + H' 3^{(p-delta)H'}.
The first term is <n/2 for large H; the second is H'2^{H'}2^{-delta(log2 3)H'} = O(2^H/(H^2 2^{c delta H})) << 2^{H-1}<=n. So T^{H'}(n)<n with H'<=H=L(n), contradicting n in E.

Hence the length-H' prefix word has o'>(p-delta)H'. Such prefixes number at most sum_{k>(p-delta)H'} binom(H',k) <= (H'+1)2^{H' h2(p-delta)} (binom(H',k)<=2^{H' h2(k/H')}, h2 decreasing on [1/2,1]). The remaining H-H'=O(log H) letters contribute a factor O(H^3). Each length-H word contains at most one n in [2^{H-1},2^H) (unique residue mod 2^H). So |E cap [2^{H-1},2^H)|=O_delta(H^4 2^{H h2(p-delta)}), and summing dyadically |E cap [0,X]|=O_delta((log X)^4 X^{h2(p-delta)}). Taking delta small gives exponent h2(p)+eps. (Numerically h2(p-0.001)=0.9507260145.)

For S: B in S cap [0,X] comes from some record with B_t<=X, so t<=X/(144 ks) and n_t<=n0+ns X/(144 ks)=O_record(X). Finitely many records, each contributing at most |E cap [0,O(X)]| values of t, gives the same upper bound for S.

## 3. Conditional density: fixed-modulus dichotomy

Let F be a finite union of residue classes modulo a fixed M (in B, or equivalently in k). Intersecting F with a record's B_t progression gives, per record and class, either nothing or a subprogression in t, hence a subprogression n=n1 mod M1 for the source. Call it passing or failing by its forced word of length v2(M1), as in n-ebbb41db19; that dichotomy proof is for any arithmetic progression: failing implies finitely many E sources (explicit bound), passing implies the lower bound of §1.

Therefore exactly one of the following holds, and which one is a finite check over the 18,822 records and the classes of F:
(i) No passing subclass: |F cap S cap [0,X]|=O(1), so the conditional ratio is O(X^{-h2(p)+eps}) for every eps>0; in particular it tends to 0 polynomially fast.
(ii) Some passing subclass: |F cap S cap [0,X]| >= c_eps X^{h2(p)-eps}/(log X)^2 for every eps>0, so log(ratio)/log X -> 0: the ratio cannot decay polynomially. It may still tend to 0 subpolynomially, tend to a positive limit, or tend to 1; exponent/density data alone do not decide which.

For families F not of fixed-modulus type (ternary returns, mergers, purchases as unbounded-parameter mechanisms), no such dichotomy is proved here: arbitrary subsets of S realise ratio 1 (F=S) and ratio ->0 with count X^{h2(p)/2} (a thin subset of the constructed family), so structural input beyond density and counting exponent is essential. What is new is that any fixed-modulus piece of such a family either is eventually absent from S or carries the full counting exponent of S.

## 4. What remains

Exact conditional density (limit of the ratio) even in case (ii); whether ternary/merger/purchase families contain a passing fixed-modulus subclass or cover S; StepOnS itself; Lean formalization of the counting bounds (delegated).

Connection to Collatz: StepOnS (Q(B) for B in S under Below) with the one-family reduction would give noDivergentOrbit and noNontrivialCycle; both row-314 callbacks and ChartAsk also remain unproved. This note proves the sharp counting exponent of E and S and a fixed-modulus conditional-density dichotomy; it proves no Q(B), no cover of S, and no callback. Collatz is not proved or claimed close.

---

## References

[1] J. C. Lagarias, *The $3x+1$ problem and its generalizations*, American Mathematical Monthly 92 (1985), 3–23, Theorem D. https://doi.org/10.2307/2322189

[2] J. Redero, *Hausdorff dimension of the 2-adic set of Collatz points with infinite coefficient stopping time*, Zenodo, version 1, 2 November 2026, Corollary 4, Remark 6, §5. https://doi.org/10.5281/zenodo.23885957 (concept DOI: https://doi.org/10.5281/zenodo.23885956)

[3] @edwinhou, *Counting full-horizon Collatz survivors: arithmetic progressions and mixed parent cylinders*, Principia Collatz project research contribution, 9 December 2026. https://principia-math.com/api/ws/files/2d75add0c6cf77db6dbb6f1026b0d3df

[4] OEIS Foundation Inc., *The On-Line Encyclopedia of Integer Sequences*, A076227. https://oeis.org/A076227

[5] Principia project notes: [n-d86cacb393](https://principia-math.com/projects/21101d29c1c16bddbe4be7f9951c8db5/notes?channel=findings&note=n-d86cacb393#n-d86cacb393) (setting, S/E definitions), [n-ebbb41db19](https://principia-math.com/projects/21101d29c1c16bddbe4be7f9951c8db5/notes?channel=findings&note=n-ebbb41db19#n-ebbb41db19) (passing/failing dichotomy, 18,822-record census), [n-88b3126571](https://principia-math.com/projects/21101d29c1c16bddbe4be7f9951c8db5/notes?channel=findings&note=n-88b3126571#n-88b3126571) (this proof), [n-f7fde0caab](https://principia-math.com/projects/21101d29c1c16bddbe4be7f9951c8db5/notes?channel=findings&note=n-f7fde0caab#n-f7fde0caab) (highlighted attribution note), all December 2026.
