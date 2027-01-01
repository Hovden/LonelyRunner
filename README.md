# The Lonely Runner Conjecture

**Fourier analysis, diffraction and the structure of integer speed sets**

[Robert Hovden](https://roberthovden.com/)

**[Paper X · Subexponential speed bound](papers/LR-10-polynomial-majority-v0.6.0_stripped.pdf)** · **[Paper IX · Full manuscript](papers/LR-09-speed-ratios-v0.3.1.pdf)** · [Lean proof](verification/LR-09-speed-ratios-v0.3.1-Lean.zip) · [All editions](#available-editions) · **[Paper VIII · Full manuscript](papers/LR-08-prime-windows-v0.5.0.pdf)** · [Accelerations](papers/LR-02-vacancies-v0.2.2_stripped.pdf) · [Duration](papers/LR-01-lonely-times-v0.2.2_stripped.pdf) · [Diffraction](papers/LR-03-diffraction-v0.2.2_stripped.pdf)

How much can a diffraction pattern tell us about the instant a runner is alone?

Imagine $N$ runners starting together on a circular track of circumference one. They run at distinct constant speeds. Choose any one runner as the observer. The Lonely Runner Conjecture asks whether, at some time, every other runner is at least $1/N$ of a lap from that observer.

[Jörg M. Wills](https://doi.org/10.1007/BF01362551) posed the conjecture in 1968 as a problem in Diophantine approximation, and [Thomas W. Cusick](https://doi.org/10.1007/BF01832623) gave it a geometric formulation in 1973.

## A subexponential speed bound for testing the Lonely Runner Conjecture

[Terence Tao](https://arxiv.org/pdf/1701.02048v4#page=6) showed that the conjecture can be checked up to any fixed number of runners by testing finitely many integer speed lists. [Romanos Diogenes Malikiosis, Francisco Santos and Matthias Schymura](https://arxiv.org/pdf/2411.06903v2#page=3) reduced the speed bound for a first counterexample to $N^{O(N)}$.

**[Paper X](papers/LR-10-polynomial-majority-v0.6.0_stripped.pdf) brings that bound below every fixed exponential.** Even without assuming any smaller cases, a failure at a sufficiently large $N$ forces a failure at some $M$ with $N/3 < M \le N$, where all $M-1$ relative speeds are positive integers at most $\exp(C(M\log M)^{2/3})$.

This rules out the possibility that counterexamples persist at arbitrarily large runner counts but occur only at exponentially large speeds. The conjecture itself remains open.

The sharper count in [Theorem 11](papers/LR-10-polynomial-majority-v0.6.0_stripped.pdf#page=3) is $(1/2+c)N < M \le N$ for an absolute $c>0$. The new race may have different speeds. The constants and the threshold for sufficiently large $N$ are implicit.

## The observer’s test

For commensurate relative speeds we can rescale time so the $k=N-1$ nonzero relative speeds $v_1,\ldots,v_k$ are integers. The condition becomes

$$
\min_{1\leq j\leq k} \lVert v_j t\rVert \geq \frac{1}{N},
$$

where the double bars denote distance to the nearest integer.

## A time can exist even when its duration is zero

For four runners with relative speeds $1,2,3$, the observer is lonely at exactly $t=1/4$ and $t=3/4$ in a unit period. At both instants the closest runner is exactly a quarter lap away. No open interval of time works. This distinction between a single contact and a positive duration matters throughout the series.

## From motion to diffraction

Give the observer velocity zero and include it in the signed velocity set $S$. At frequency $s$ the complex amplitude and intensity are

$$
U_S(s)=\sum_{v\in S} e^{2\pi i v s}, \qquad I_S(s)=|U_S(s)|^2.
$$

Each term is a runner's position on the unit circle when $s=t$. The Fourier coefficients of the intensity count pairs of velocities with each difference. The observer's question singles out one runner. This series studies what survives that change of viewpoint, how arithmetic progressions organize the motion, and what changes when speeds are removed or replaced.

A useful way to select Fourier orders is to average over equally spaced settings. For integer velocities and a positive integer $m$,

$$
\frac{1}{m}\sum_{h=0}^{m-1}U_S(h/m)=\sum_{v\in S}\mathbf{1}_{m\mid v}.
$$

The right side counts velocities divisible by $m$. Each contributes one to the average. The other terms cancel. Suk Hyun Sung and Robert Hovden use this selection in a Bessel expansion in [*On Infinite Series of Bessel Functions of the First Kind*, Theorem 1, equation (1.1)](https://arxiv.org/abs/2211.01148v1). Their treatment motivated the use of periodic averaging here. The runner applications use finite character sums. Paper III gives an example in which the averages distinguish arrays that intensity alone cannot distinguish.

## Available editions

**Papers VIII and IX include the full proofs and Lean sources.** Their original statements remain available. Papers I, II, III and X have complete Lean proofs. Their statement editions are public and their full proofs remain private. Each statement edition includes a novelty assessment and the scope of computational verification. For integer speeds, $\beta$ denotes the fraction of a unit period when every distance is strictly greater than $1/N$.

| Paper | Question | Result | Editions |
|---|---|---|---|
| X | How far must we search for a counterexample? | A subexponential speed bound at comparable counts and an exact test for isolated equality | [v0.6.0](papers/LR-10-polynomial-majority-v0.6.0_stripped.pdf) · [Edition DOI](https://doi.org/10.5281/zenodo.25805849) · [All versions](https://doi.org/10.5281/zenodo.25805848) |
| VIII | Does a speed bound of $2k$ suffice? | Yes, through $2k+2$, with all equality cases and times | [Full PDF](papers/LR-08-prime-windows-v0.5.0.pdf) · [Full DOI and Lean archive](https://doi.org/10.5281/zenodo.25844959) · [Statement](papers/LR-08-prime-windows-v0.5.0_stripped.pdf) · [Statement DOI](https://doi.org/10.5281/zenodo.25676425) · [All versions](https://doi.org/10.5281/zenodo.25676424) |
| II | Which accelerations preserve equality? | A converse to the Goddyn–Wong criterion for two families of simultaneous changes in the faster half | [v0.2.2](papers/LR-02-vacancies-v0.2.2_stripped.pdf) · [Edition DOI](https://doi.org/10.5281/zenodo.25672088) · [All versions](https://doi.org/10.5281/zenodo.25672087) |
| IX | How much separation guarantees positive duration? | A constant numerator for common starts answers Problem 7 of Perarnau and Serra | [Full PDF](papers/LR-09-speed-ratios-v0.3.1.pdf) · [Full DOI](https://doi.org/10.5281/zenodo.25776105) · [Lean ZIP](verification/LR-09-speed-ratios-v0.3.1-Lean.zip) · [Statement](papers/LR-09-speed-ratios-v0.3.0_stripped.pdf) · [Statement DOI](https://doi.org/10.5281/zenodo.25672092) · [All versions](https://doi.org/10.5281/zenodo.25672091) |
| I | How long is the observer strictly lonely? | Exact duration, isolated contacts and sharp limiting costs | [v0.2.2](papers/LR-01-lonely-times-v0.2.2_stripped.pdf) · [Edition DOI](https://doi.org/10.5281/zenodo.25672094) · [All versions](https://doi.org/10.5281/zenodo.25672093) |
| III | What does ordinary diffraction miss? | Equal intensities, disjoint lonely times and a calibrated reference | [v0.2.2](papers/LR-03-diffraction-v0.2.2_stripped.pdf) · [Edition DOI](https://doi.org/10.5281/zenodo.25672096) · [All versions](https://doi.org/10.5281/zenodo.25672095) |

### X · A majority progression and least clearance in the lonely runner problem

**Which race does the bound apply to?** At a sufficiently large first failure, [Corollary 3](papers/LR-10-polynomial-majority-v0.6.0_stripped.pdf#page=1) bounds every counterexample after rescaling to positive integer speed magnitudes with greatest common divisor one. Without any assumption on smaller races, [Theorem 11](papers/LR-10-polynomial-majority-v0.6.0_stripped.pdf#page=3) gives a possibly different race at a count $M$ greater than half of $N$. [Theorem 10](papers/LR-10-polynomial-majority-v0.6.0_stripped.pdf#page=3) tests $N$ itself using a larger bound on the product of the speeds.

**Why a progression?** Paper IX places a majority of the speeds in a band of bounded ratio when strict lonely time is rare. [Theorem 1](papers/LR-10-polynomial-majority-v0.6.0_stripped.pdf#page=1) goes further for integer speeds. It places more than $(1/2+c)N$ distinct speed magnitudes among the first $N^A$ multiples of a single positive integer, for absolute $c,A>0$ and sufficiently large $N$. For any prescribed positive tolerance, sufficiently small strict duration guarantees that this majority alone still has strict duration below the tolerance at $1/N$.

**How accurately can one search?** Write $L_N$ for the least possible best clearance among all races with $N$ runners. [Theorem 2](papers/LR-10-polynomial-majority-v0.6.0_stripped.pdf#page=1) bounds speeds in terms of the gap below $L_{N-1}$. [Theorem 8](papers/LR-10-polynomial-majority-v0.6.0_stripped.pdf#page=2) uses bounded integer lists to approximate $L_N$ to within $\Delta/N^2$ for $0<\Delta\le 1$. [Theorem 12](papers/LR-10-polynomial-majority-v0.6.0_stripped.pdf#page=3) detects even isolated equality by a finite Fourier sum.

**What if the speeds are given?** [Beck, Hoşten and Schymura](https://arxiv.org/abs/1606.01783v4) describe clearance using integer lap counts. Suppose $101t=j+x$ with $j$ an integer and $0\le x<1$. At speeds $101,202,303$ the lap counts are $j$, $2j+\lfloor 2x\rfloor$ and $3j+\lfloor 3x\rfloor$. One integer and a choice of phase interval determine all three. [Theorem 13](papers/LR-10-polynomial-majority-v0.6.0_stripped.pdf#page=4) uses this idea to reduce the large-$N$ decision problem to fewer than $N/2$ integer variables per system. It also allows unequal clearance requirements on the two sides of the observer for each speed.

For an explicit list of positive integer speeds generated by a fixed number of steps with polynomially bounded integer coefficients, the reduction and [Lenstra’s theorem](https://doi.org/10.1287/moor.8.4.538) give a polynomial-time algorithm for the exact optimum and an attaining time, even when the steps are unknown. A majority on one progression can leave linearly many exceptions. This argument gives no polynomial running time for arbitrary speed lists.

Lean checked the formal statements of all thirteen results across 1,229 project modules. Six local proof checkers accepted the same export of all 6,681 named project theorems and their dependencies. The running-time argument uses an external theorem and is outside that verification.

### VIII · Equality at twice the runner count

[Full manuscript](papers/LR-08-prime-windows-v0.5.0.pdf) · [Original statement](papers/LR-08-prime-windows-v0.5.0_stripped.pdf) · [Lean verification archive on Zenodo](https://doi.org/10.5281/zenodo.25844959) · [All versions](https://doi.org/10.5281/zenodo.25676424)

Paper II starts with the speeds $1,2,\ldots,k$ and asks what happens when some runners speed up. Doubling a speed can take it as high as $2k$. This leads to a broader question. If we allow **any** $k$ positive integer speeds up to $2k$, must there always be a time when all $k$ runners are at least $1/(k+1)$ of a lap from the observer?

[Terence Tao](https://arxiv.org/pdf/1701.02048#page=7) proved that a maximum speed of $1.2k$ suffices and proposed $2k$ as a target. The bound applies after expressing the relative speeds as integers and dividing out their common factor. For example, with three moving runners the target allows every choice of three speeds from 1 through 6.

The example $1,2,3$ shows why equality matters even within this range. A test that guarantees a positive duration would miss both isolated lonely times. Paper I detects those contacts, and Paper II identifies families in which acceleration preserves equality.

**[Paper VIII, page 2](papers/LR-08-prime-windows-v0.5.0_stripped.pdf#page=2), answers yes.** For one observer among $N=k+1$ runners, the bound extends to $2N=2k+2$. Theorem 7 and Corollary 8 classify the lists whose best clearance is exactly $1/N$ and give all their lonely times. Every other list under this bound attains at least $1/N+1/(4N^2)$. Lean checks the classification for every runner count, including repeated magnitudes. The unrestricted conjecture remains open.

**Significance.** [Ren, Study H](https://zenodo.org/records/25183000) reports existence at a higher speed bound. Paper VIII identifies every equality case and its lonely times at height $2N$ for every runner count. We make no priority claim for existence at this height.

### II · A converse to the Goddyn–Wong acceleration theorem in the faster half

Goddyn and Wong gave a sufficient condition for simultaneous accelerations in 2006. For a common multiplier and for independently chosen doubles and triples, our results give necessity throughout the faster half. The general primitive converse remains open here.

**Which changes preserve the exact threshold?** Fix $N\ge3$ and retain the radius $1/N$ after any edits. Begin with $1,\ldots,N-1$. Remove a set $D$ of speeds from the faster half $[N/2,N)$ and insert at most $|D|$ speeds from $[N,2N]$. The best clearance is exactly $1/N$ precisely when the insertions are the doubles $2D$ and a divisibility test holds for every vacancy.

For a common integer multiplier $r\ge2$ of any size, the test asks whether every integer $F$ in $N-d\le F<r(N-d)$ has a common factor greater than one with $d$, for each $d\in D$. At equality the only lonely times modulo one are the reduced fractions $a/N$. Otherwise strict duration is at least $1/[N^2(2N-1)]$ in the bounded problem and at least $N^{-3-o(1)}$ uniformly in the multiplier problem. The paper also gives an exact deletion formula and a sharp error estimate for arbitrary spacing.

Independent doublings and triplings obey the same test with a separate multiplier at each vacancy. When the test fails, strict duration is at least $1/[3N(N-1)(N-2)]$. For a nonempty deletion set in the faster half with least element $d$, insert any set $Y$ of at most $|D|$ positive integers with $\sum_{y\in Y}1/y\le (N-d)/(32Nd)$. The paper proves $\beta\ge 1/(100N^3)$, even when $2|Y|=N$.

**Significance.** The same test works for independently chosen doubles and triples, including coincident images, by using the appropriate multiplier at each changed speed. In a separate insertion theorem the direct interval estimate loses its leading term when exactly half the runner count is inserted. Averaging equally spaced phases and counting coincidences between entries and exits restores a positive bound. Lean verifies Theorems 1, 2, 9 and 10, the deletion results and the sharpness limits. All 20 replay jobs passed.

[Alvarez’s candidate](https://github.com/Gusanidas/lonely-runner-classification/tree/b77cb0f06523976f3d42c71545c3163dce3c2b1d) includes uniform and mixed converses under $2r_d(N-d)<N$ at each change. The two families here remove that restriction.

### IX · Speed concentration and strict lonely time

[Full manuscript](papers/LR-09-speed-ratios-v0.3.1.pdf) · [Original statement](papers/LR-09-speed-ratios-v0.3.0_stripped.pdf) · [Lean proof archive](verification/LR-09-speed-ratios-v0.3.1-Lean.zip) · [All versions](https://doi.org/10.5281/zenodo.25672091)

[Perarnau and Serra’s Problem 7](https://arxiv.org/pdf/2409.20160v3#page=35) asks whether a smaller gap between successive speeds still guarantees a lonely time. Earlier results for $k$ moving runners and one observer used a sufficient ratio of the form $1+c\log(k)/k$ for large $k$. Can the numerator grow more slowly than $\log k$?

**A constant suffices for a common start.** Let $N=k+1$ with $k\ge2$. Order the $k$ positive real magnitudes of the relative speeds. For explicit absolute constants $C_{\ast},\eta>0$, suppose that $v_{i+1}\ge(1+C_{\ast}/k)v_i$ for every $0\le i<k-1$. Then

$$
 \lim_{X\to\infty}
 \frac{\lvert\lbrace t\in[0,X]:\min_i\lVert v_i t\rVert>(1+\eta/4)/N\rbrace\rvert}{X}>\eta.
$$

The observer therefore has more than the required clearance for a fraction of time bounded below independently of the number of runners. For integer speeds a witness lies in $(0,1)$. With one moving runner the best clearance is exactly half a lap.

**Why it works.** Runners starting together can return to the observer at exactly the same time. In a group of collision intervals with the same center, the widest interval covers the others. [Page 8](papers/LR-09-speed-ratios-v0.3.1.pdf#page=8) illustrates this for speeds 1 and 2. Tracking these centers at two nearby times gives a concentration test. If the fraction of time with all distances strictly above $1/N$ is small, a band of fixed ratio must contain more than half the speeds. The growth condition rules out such a band for sufficiently long lists. The proof handles the shorter lists separately.

**Scope.** The constants are extremely conservative. At radius $1/N$ the conclusion on duration still holds when each starting phase shifts by at most $\eta/(4N)$ of a lap. For arbitrary starting phases and $N\ge66$, a separate sufficient ratio

$$
\left(\frac{2000N}{\log N}\right)^{1/\lfloor5N/24\rfloor}
$$

gives lower time density at least $1/1000$ at strict radius $1/N$. The unrestricted conjecture remains open.

**Verification.** The [table on page 19](papers/LR-09-speed-ratios-v0.3.1.pdf#page=19) links the printed claims to Lean. After extracting the archive, open `proofs/PaperIX.lean`. The theorem `PaperIX.problem7` gives the original closed inequality and proves that the numerator divided by $\log k$ tends to zero. The stronger duration statement is `PaperIX.main_result`. The archive contains 46 Lean source files and the project configuration with pinned dependencies. With Lean and Lake installed, run `lake exe cache get` and then `lake build PaperIX:elabArts` from the extracted directory.

### I · The Measure of Lonely Times for Integer Speeds

**How much of a period is lonely?** A partition by reduced fractions and missing orders gives the exact duration at any speed height. A separate endpoint test finds isolated equality. A first-return estimate also gives an exact criterion under the paper’s two-prime hypotheses.

Take the first $N-1$ speeds whose exponents of a prime $p$ belong to a chosen set containing zero. Let $r$ be the fewest replacements needed to reach a dilate of the consecutive list. The duration formula has error $O(\log^2(2+r)/N)$ even when both the prime and the exponent set vary.

For positive omitted density, the even exponents uniquely minimize limiting duration per unit of omitted density. The minimum increases from $0.0494076442\ldots$ at two to $2-12/\pi^2$ in the limit. Keeping an initial segment of exponents approaches the sharp upper slope. When both $p$ and $r$ diverge, $N\beta/r$ tends to $2-12/\pi^2$.

**Significance.** The paper connects the exact endpoint test to a quantitative estimate with two sharp limiting slopes in a structured family. Lean verifies Theorems A, A′ and B–E and Lemma 1. All eight computational checks passed.

### III · Equal diffraction, different lonely times

**Can diffraction identify a lonely time?** For every $N=9L$ with $L\ge2$, two arrays have identical intensity at every frequency and identical counts of every unmarked pattern of span less than $2L$. At span $2L$ a three-point pattern distinguishes them. Their lonely times are disjoint. One observer has only isolated contacts. The other has positive strict duration. The best clearance they can attain together is $1/(11L)$.

Changing the observer’s scattering weight lets a single reading separate the two candidates at any known frequency within $1/(400N)$ of $1/N$. If the velocities are known, a first-arrival calculation recovers isolated contacts as well as intervals. The [order selection of Sung and Hovden](https://arxiv.org/pdf/2211.01148v1#page=2) gives averages of one and two for this pair when $m=N$.

**Significance.** The construction shows what an unmarked diffraction pattern can miss and what an observer reference can recover. For the second array the strict fraction tends to a constant between $0.08036$ and $0.08042$ with error $O(\log(2L)/L)$. The paper also gives the full closed windows at arbitrary speed height, allowing individual exclusion radii. Lean verifies the six results and equation (2), including the limiting argument and numerical bounds. Ten computational checks passed.

## Verification and authorship

Lean 4.37.1 with Mathlib checks the stated formal results. The verification section of each PDF identifies the results checked. For Paper IX, the complete archive was rebuilt and all 46 modules passed kernel replay. For Paper VIII, the archive of 621 modules and the trace files they read was rebuilt and replayed. At 185 MB it exceeds the GitHub file limit, so it is on Zenodo only. A formal check does not establish priority, confirm that every sentence matches the formal statement or constitute peer review.

[Robert Hovden](https://roberthovden.com/) directed the research and proposed the diffraction viewpoint. Hovden continuously reviewed intermediate outputs and used them to prioritize new research goals. Codex (OpenAI) and Claude (Anthropic) assisted with research, computation, formal proofs, writing and critical review.

Human review has been cursory. No proof has been validated by a human.
