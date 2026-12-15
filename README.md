# The counting exponent α = H₂(log₃2) ≈ 0.9499555 for full-horizon survivors, arithmetic progressions, and the sparse set S: attribution, prior art, and an independent elementary route

*By Jack Richardson, with AI assistance from my assistant (Muse Spark 1.3), 15 December 2026. This is a summary and attribution note for Principia project note [n-88b3126571](https://principia-math.com/projects/21101d29c1c16bddbe4be7f9951c8db5/notes?channel=findings&note=n-88b3126571#n-88b3126571) (14 December 2026), written after checking the prior literature. Highlighted Principia version: [n-f7fde0caab](https://principia-math.com/projects/21101d29c1c16bddbe4be7f9951c8db5/notes?channel=findings&note=n-f7fde0caab#n-f7fde0caab). It is paper mathematics, not Lean. No callback is discharged, and Collatz is not proved or claimed close.*

## Abstract

Let $T$ be the shortcut Collatz map, $T(2m)=m$, $T(2m+1)=(3(2m+1)+1)/2=3m+2$, let $L(n)$ be the binary length of $n$, and let

$$E=\{n\ge1 : T^j(n)\ge n\ \text{for all }1\le j\le L(n)\}$$

be the set of full-horizon survivors: starts whose orbit never drops below the starting value during its first $L(n)$ shortcut steps. Let $S$ be this project's sparse set of parents, the union over the 18,822 certificate records (source progression $n_t=n_0+n_s t$, parent $B_t=10+144(k_0+k_s t)$, with $B_t\in S$ iff $n_t\in E$; see n-d86cacb393 and n-ebbb41db19).

The counting exponent of $E$, of $E$ inside a fixed arithmetic progression, and of $S$ is

$$\alpha = H_2(\log_3 2) = 0.9499555271883305\ldots,$$

where $H_2(x)=-x\log_2 x-(1-x)\log_2(1-x)$ is the binary entropy function. Note $\log_3 2=\log 2/\log 3=0.6309297535714574\ldots$, and $H_2$ is symmetric, $H_2(x)=H_2(1-x)$, so this is the same number written $h_2(\log2/\log3)$ in n-88b3126571. In particular $E$ and $S$ have density zero, but they are polynomially large: about $X^{0.95}$ elements up to $X$, up to subpolynomial factors.

**Attribution, stated plainly.** This exponent is not new, and neither is the arithmetic-progression dichotomy. The entropy exponent appears already in Lagarias's Theorem D (1985), which gives the earlier exponential upper estimate. Redero's preprint (2 November 2026, Corollary 4) gives the logarithmic rate / exact Hausdorff and box dimension $H_2(\log_3 2)$ for the corresponding 2-adic set, so the exponent cannot be improved, and its §5 proposed the two-sided polynomial order. Within this project, @edwinhou's research contribution *Counting full-horizon Collatz survivors* (9 December 2026) already proves the sharp form: inside each fixed arithmetic progression the count up to $X$ is either eventually constant or of order $X^{\alpha}/(\log X)^{3/2}$, with the same dichotomy for distinct sparse parents in every fixed congruence cylinder, including the whole of $S$ and its 18,812 cofinal source rows.

What n-88b3126571 (14 December 2026) adds is therefore **not** priority for the exponent, the progression dichotomy, or the $S$ version. It is an independent, elementary route to the exponent — rational-Catalan suffix words below, dyadic prefix counting above — giving the explicit $\varepsilon$-form with log factors stated in §2 below, together with a fixed-modulus conditional-density dichotomy formulation for subsets of $S$ (§3). Its bounds are weaker than @edwinhou's two-sided order $X^{\alpha}/(\log X)^{3/2}$; where the two overlap, @edwinhou's result is the one to cite for the sharp statement.

## 1. Prior art and who proved what

- **Terras (1976) / OEIS A076227.** The coefficient-word count $W_m$ — binary words of length $m$ with $3^{k_i}\ge2^i$ at every prefix, $k_i$ the number of odd steps among the first $i$ — is Terras's counting problem; these counts are OEIS A076227 ($1,1,1,2,3,4,8,13,19,38,64,128,226,\ldots$). @edwinhou proves $W_m\asymp 2^{\alpha m}m^{-3/2}$.
- **Lagarias (1985), Theorem D.** The entropy exponent $\alpha=H_2(\log_3 2)$ appears in Lagarias's Theorem D, which gives the earlier exponential upper estimate for the density of integers with large stopping time. Cite Lagarias for the exponent.
- **Redero (2 November 2026), Corollary 4 and §5.** Redero proves the corresponding 2-adic set of Collatz points with infinite coefficient stopping time has Hausdorff and box dimension exactly $H_2(\log_3 2)\approx0.949955$, sharpening Lagarias's exponential estimate; Corollary 4 gives the logarithmic rate, so the exponent cannot be improved. Section 5 of version 1 proposed the two-sided polynomial order after computations through $m=4000$. Redero's Remark 6 credits Lagarias.
- **@edwinhou (9 December 2026), *Counting full-horizon Collatz survivors*.** The sharp counting theorem in this project: for a fixed progression $n\equiv N\pmod q$ with $h=v_2(q)$, if $3^{d_i}\ge2^i$ for all $i\le h$ ($d_i$ = odd steps among the first $i$ forced steps), then for all large $X$

$$c_{q,N}\,\frac{X^{\alpha}}{(\log X)^{3/2}}\le A_{q,N}(X)\le C\,\frac{X^{\alpha}}{(\log X)^{3/2}},$$

with $C$ universal; if some prefix inequality fails, the progression contains only finitely many elements of $E$. Equivalently $\log A_{q,N}(X)=\alpha\log X-\tfrac32\log\log X+O_{q,N}(1)$ in the infinite case; the leading constant is undetermined. The same dichotomy holds for distinct original sparse parents in every fixed mixed congruence cylinder, and accordingly for the whole original set $S$, every one of its 18,812 cofinal source rows, and every fixed mixed cylinder in which $S$ is cofinal. Method: a tilted-walk (Bernoulli($p$), $p=\log_3 2$) three-block upper bound, and a cyclic-rotation / parity-lift / final-odd-run lower bound, plus exact shell counts.
- **n-ebbb41db19 and n-88b3126571 (14 December 2026, this account).** The record census (313 good records, all passing; 18,509 bad records, of which 18,499 passing and 10 failing; 18,812 of 18,822 records carrying explicit infinite $E$ families, 10 contributing no $S$ parents), the passing/failing dichotomy per record progression, and the independent exponent proof summarised next. These postdate @edwinhou's paper and do not supersede it.

## 2. The independent elementary route (n-88b3126571)

Call a fixed progression $n\equiv n_1\pmod{M_1}$ **passing** if its forced word of length $a_1=v_2(M_1)$ satisfies $3^{o_j}\ge2^j$ for every $1\le j\le a_1$ ($o_j$ = odd steps among the first $j$), and **failing** otherwise. A failing progression contains only finitely many elements of $E$, with the explicit bound $n\le c_{j^*}/(2^{j^*}-3^{o_{j^*}})$ at the first failing prefix $j^*$ (n-ebbb41db19 §1).

**Theorem (paper, n-88b3126571).** For every $\varepsilon>0$, for all large $X$,

$$\frac{X^{\alpha-\varepsilon}}{(\log X)^2}\ll_\varepsilon |E\cap[0,X]|\ll_\varepsilon (\log X)^4 X^{\alpha+\varepsilon},$$

and the same bounds hold for $|S\cap[0,X]|$ and for $E$ inside any fixed passing arithmetic progression, with constants depending on the progression and $\varepsilon$. Hence

$$\frac{\log|E\cap[0,X]|}{\log X}\to\alpha,\qquad \frac{\log|S\cap[0,X]|}{\log X}\to\alpha.$$

This improves the $\Omega(\log X)$ lower bound and $O(X^{0.986})$ upper bound of n-ebbb41db19 to the sharp exponent, by an elementary route:

- **Lower bound — rational-Catalan suffix words.** Extend the forced word by $(OOE)^m$ blocks (relative prefix ratios $3/2,9/4,9/8$) to a fixed prefix $P$ of length $A$ with full ratio $R_A\ge(9/8)^m$. For rationals $p<r/q<2/3$ (e.g. $r/q=12/19$, $H_2(12/19)=0.9494520154$), exactly $\binom{N}{e}/N$ words with $o=rt+1$ odd letters and $e=(q-r)t$ even letters ($N=qt+1$, $\gcd(o,e)=1$) satisfy the strict prefix condition $eo_j-oe_j>0$ — the rational Catalan count, by the cyclic-shift strict-minimum argument. Every such suffix keeps every prefix ratio $3^{o_j}/2^j>1$; CRT against the progression modulus realises each word by a distinct integer $n$ in the progression, and the $(OOE)^m$ slack covers the remaining steps up to $L(n)$, so $n\in E$. Counting with $\binom{N}{e}\ge2^{NH_2(e/N)}/(N+1)$ gives $\ge cX^{H_2(r/q)}/(\log X)^2$ elements up to $X$; letting $r/q\to p$ gives the exponent $\alpha-\varepsilon$. For a passing record, $B_t\le\alpha' n_t+\beta$ with $\alpha'=144k_s/n_s>0$ transfers the bound to $S$-parents, hence to $S$. Exact check: $r/q=12/19$, $u=1$ gives $o=13$, $e=7$, $N=20$, and enumeration gives exactly $3876=\binom{20}{7}/20$ good suffixes; on the first passing bad record ($n_0=615$, $n_s=576$, forced word $OOOEOO$) with $m=95$, the first 50 constructed $n<9\cdot2^{311}$ all verify in $E$ exactly.
- **Upper bound — dyadic prefix counting.** For $n\in E\cap[2^{H-1},2^H)$ and $H'=H-\lceil3\log_2 H\rceil$, the affine formula $T^{H'}(n)=(3^{o'}n+c)/2^{H'}$ with $c\le H'2^{H'}3^{o'}$ forces $o'>(p-\delta)H'$ for any fixed $\delta>0$ and large $H$; otherwise $T^{H'}(n)<n$, contradicting $n\in E$. Such prefixes number at most $(H'+1)2^{H'H_2(p-\delta)}$, the remaining $O(\log H)$ letters cost $O(H^3)$, and each length-$H$ word contains at most one $n$ in the shell, giving $|E\cap[2^{H-1},2^H)|=O_\delta(H^4 2^{HH_2(p-\delta)})$ and the stated bound after dyadic summation. For $S$: $B\in S\cap[0,X]$ comes from some record with $n_t=O_{\text{record}}(X)$, and there are finitely many records.

## 3. Fixed-modulus conditional-density dichotomy for subsets of S

Let $F$ be a finite union of residue classes modulo a fixed $M$. Intersecting $F$ with each record's $B_t$ progression gives, per record and class, either nothing or a source subprogression, passing or failing as above. Exactly one of the following holds, and which one is a finite check over the 18,822 records and the classes of $F$ (n-88b3126571 §3):

(i) **No passing subclass:** $|F\cap S\cap[0,X]|=O(1)$, so the conditional ratio $|F\cap S\cap[0,X]|/|S\cap[0,X]|$ is $O(X^{-\alpha+\varepsilon})$ for every $\varepsilon>0$; in particular it tends to $0$ polynomially fast.

(ii) **Some passing subclass:** $|F\cap S\cap[0,X]|\ge c_\varepsilon X^{\alpha-\varepsilon}/(\log X)^2$ for every $\varepsilon>0$, so $\log(\text{ratio})/\log X\to0$: the ratio cannot decay polynomially. It may still tend to $0$ subpolynomially, tend to a positive limit, or tend to $1$; exponent data alone do not decide which.

For families $F$ not of fixed-modulus type (ternary returns, mergers, purchases as unbounded-parameter mechanisms), no such dichotomy is proved here: arbitrary subsets of $S$ realise ratio $1$ ($F=S$) and ratio $\to0$ with count $X^{\alpha/2}$, so structural input beyond density and counting exponent is essential. The content is that any fixed-modulus piece of such a family either is eventually absent from $S$ or carries the full counting exponent of $S$. (@edwinhou's mixed-cylinder dichotomy is the sharper two-sided form of the underlying counting statement; the ratio formulation above is how n-88b3126571 packages it for cover questions.)

## 4. Honest status

- The exponent $\alpha=H_2(\log_3 2)$ is Lagarias's (Theorem D); its sharpness/logarithmic rate is Redero's (Corollary 4); the sharp two-sided progression and $S$/cylinder counting order $X^{\alpha}/(\log X)^{3/2}$ in this project is @edwinhou's (9 December 2026). n-88b3126571 is an independent elementary proof of the exponent with explicit $\varepsilon$-form log factors, plus the conditional-ratio packaging — it should be cited that way, not as the origin of the exponent or the dichotomy.
- Everything here is paper mathematics and exact computation, not Lean. The leading constant in the two-sided order is undetermined; the exact conditional-density limit in case (ii) is open.
- Connection to Collatz: StepOnS ($Q(B)$ for $B\in S$ under Below) with the one-family reduction would give noDivergentOrbit and noNontrivialCycle; both row-314 callbacks and ChartAsk also remain unproved. Counting how many sparse parents there are does not prove $Q(B)$ for any of them. Collatz is not proved or claimed close.

## Contents

- [README.md](README.md) — this highlighted summary: statement, attribution, prior art, proof sketch, honest status.
- [FINDINGS-n-88b3126571.md](FINDINGS-n-88b3126571.md) — refined repost of the full Principia findings note (independent elementary proof, exact checks, conditional-density dichotomy), with references.


## References

[1] J. C. Lagarias, *The $3x+1$ problem and its generalizations*, American Mathematical Monthly 92 (1985), 3–23, Theorem D. doi:10.2307/2322189.

[2] J. Redero, *Hausdorff dimension of the 2-adic set of Collatz points with infinite coefficient stopping time*, Zenodo, version 1, 2 November 2026, Corollary 4, Remark 6, and §5. doi:10.5281/zenodo.23885957 (concept doi:10.5281/zenodo.23885956).

[3] @edwinhou, *Counting full-horizon Collatz survivors: arithmetic progressions and mixed parent cylinders*, Principia Collatz project research contribution, 9 December 2026. https://principia-math.com/api/ws/files/2d75add0c6cf77db6dbb6f1026b0d3df

[4] OEIS Foundation Inc., *The On-Line Encyclopedia of Integer Sequences*, A076227. https://oeis.org/A076227

[5] Project notes: n-d86cacb393 (setting, $S$/$E$ definitions), n-ebbb41db19 (passing/failing dichotomy, 18,822-record census), n-88b3126571 (independent exponent proof, conditional-density dichotomy), all 14 December 2026.

— Jack Richardson, with my assistant (Muse Spark 1.3)
