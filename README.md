# The Lonely Runner Conjecture

**Fourier analysis, diffraction and the structure of integer speed sets**

Robert Hovden

**[Five statement editions](#statement-editions)** · [Tao’s speed bound](papers/LR-08-prime-windows-v0.5.0_stripped.pdf) · [Accelerations](papers/LR-02-vacancies-v0.2.2_stripped.pdf) · [Speed ratios](papers/LR-09-speed-ratios-v0.3.0_stripped.pdf) · [Duration](papers/LR-01-lonely-times-v0.2.2_stripped.pdf) · [Diffraction](papers/LR-03-diffraction-v0.2.2_stripped.pdf)

How much can a diffraction pattern tell us about the instant a runner is alone?

Imagine $N$ runners starting together on a circular track of circumference one. They run at distinct constant speeds. Choose any one runner as the observer. The Lonely Runner Conjecture asks whether, at some time, every other runner is at least $1/N$ of a lap from that observer.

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

The right side counts velocities divisible by $m$. Each contributes one to the average. The other terms cancel. Suk Hyun Sung and Robert Hovden use this selection in a Bessel expansion in [*On Infinite Series of Bessel Functions of the First Kind*, Theorem 1, equation (1.1)](https://arxiv.org/abs/2211.01148). Their treatment motivated the use of periodic averaging here. The runner applications use finite character sums. Paper III gives an example in which the averages distinguish arrays that intensity alone cannot distinguish.

## Statement editions

Each PDF gives the statements, novelty assessment and scope of verification. Paper VIII runs to three pages and the other editions to four. Proofs and the corresponding Lean sources are planned for the full editions. For integer speeds, $\beta$ denotes the fraction of a unit period when every distance is strictly greater than $1/N$.

| Paper | Question | Result | PDF |
|---|---|---|---|
| VIII | Does a speed bound of $2k$ suffice? | Yes, through $2k+2$, with all equality cases and times | [v0.5.0](papers/LR-08-prime-windows-v0.5.0_stripped.pdf) · [Edition DOI](https://doi.org/10.5281/zenodo.25676425) · [All versions](https://doi.org/10.5281/zenodo.25676424) |
| II | Which accelerations preserve equality? | A converse to the Goddyn–Wong criterion for two families of simultaneous changes in the faster half | [v0.2.2](papers/LR-02-vacancies-v0.2.2_stripped.pdf) · [Edition DOI](https://doi.org/10.5281/zenodo.25672088) · [All versions](https://doi.org/10.5281/zenodo.25672087) |
| IX | How much separation guarantees positive duration? | A constant numerator for common starts answers Problem 7 of Perarnau and Serra | [v0.3.0](papers/LR-09-speed-ratios-v0.3.0_stripped.pdf) · [Edition DOI](https://doi.org/10.5281/zenodo.25672092) · [All versions](https://doi.org/10.5281/zenodo.25672091) |
| I | How long is the observer strictly lonely? | Exact duration, isolated contacts and sharp limiting costs | [v0.2.2](papers/LR-01-lonely-times-v0.2.2_stripped.pdf) · [Edition DOI](https://doi.org/10.5281/zenodo.25672094) · [All versions](https://doi.org/10.5281/zenodo.25672093) |
| III | What does ordinary diffraction miss? | Equal intensities, disjoint lonely times and a calibrated reference | [v0.2.2](papers/LR-03-diffraction-v0.2.2_stripped.pdf) · [Edition DOI](https://doi.org/10.5281/zenodo.25672096) · [All versions](https://doi.org/10.5281/zenodo.25672095) |

### VIII · Equality at twice the runner count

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

[Problem 7 of Perarnau and Serra](https://arxiv.org/pdf/2409.20160v3#page=35) asks for a sublogarithmic numerator in the successive speed ratio. **A constant suffices.** Let $N=k+1$ with $k\ge2$ and order the positive real speed magnitudes. For a common start there are explicit absolute constants $C_{\ast},\eta>0$ such that

$$
 v_{i+1}\ge(1+C_{\ast}/k)v_i
 \quad\Longrightarrow\quad
 \lim_{X\to\infty}\frac{\lvert\lbrace t\in[0,X]:\min_i\lVert v_i t\rVert>(1+\eta/4)/N\rbrace\rvert}{X}>\eta.
$$

For integer speeds a witness lies in $(0,1)$. The proof keeps the phase information at coincident rational centers. If the strict fraction is small, a single interval of fixed speed ratio contains more than half the population. The ratio condition prevents this for large lists. The constants are very large. Lean verifies the strict bound for every $k\ge2$ and permits small independent shifts of the initial phases. With one moving runner, the maximum clearance is exactly half a lap.

Let $N=k+1\ge66$, $d=\lfloor5N/24\rfloor$, and take $k$ positive real relative speeds. If each successive ratio is at least

$$
\left(\frac{2000N}{\log N}\right)^{1/d},
$$

the observer is strictly lonely with lower time density at least $1/1000$. Starting phases are arbitrary. There are arbitrarily long interval lengths that work for every phase choice and every translation of the interval. A second test allows repeated speeds. Small density forces a band of comparable speeds in the sorted list.

The proof averages one period of a newly added runner and bounds the motion of an earlier group. Lean verifies all six finite-delay results. These allow arbitrary phases and retain a logarithmic numerator. The separate common-start calculation uses the phases of retained rational centers to evaluate the exact second moment.

### I · The Measure of Lonely Times for Integer Speeds

**How much of a period is lonely?** A partition by reduced fractions and missing orders gives the exact duration at any speed height. A separate endpoint test finds isolated equality. A first-return estimate also gives an exact criterion under the paper’s two-prime hypotheses.

Take the first $N-1$ speeds whose exponents of a prime $p$ belong to a chosen set containing zero. Let $r$ be the fewest replacements needed to reach a dilate of the consecutive list. The duration formula has error $O(\log^2(2+r)/N)$ even when both the prime and the exponent set vary.

For positive omitted density, the even exponents uniquely minimize limiting duration per unit of omitted density. The minimum increases from $0.0494076442\ldots$ at two to $2-12/\pi^2$ in the limit. Keeping an initial segment of exponents approaches the sharp upper slope. When both $p$ and $r$ diverge, $N\beta/r$ tends to $2-12/\pi^2$.

**Significance.** The paper connects the exact endpoint test to a quantitative estimate with two sharp limiting slopes in a structured family. Lean verifies Theorems A, A′ and B–E and Lemma 1. All eight computational checks passed.

### III · Equal diffraction, different lonely times

**Can diffraction identify a lonely time?** For every $N=9L$ with $L\ge2$, two arrays have identical intensity at every frequency and identical counts of every unmarked pattern of span less than $2L$. At span $2L$ a three-point pattern distinguishes them. Their lonely times are disjoint. One observer has only isolated contacts. The other has positive strict duration. The best clearance they can attain together is $1/(11L)$.

Changing the observer’s scattering weight lets a single reading separate the two candidates at any known frequency within $1/(400N)$ of $1/N$. If the velocities are known, a first-arrival calculation recovers isolated contacts as well as intervals. The [order selection of Sung and Hovden](https://arxiv.org/pdf/2211.01148#page=2) gives averages of one and two for this pair when $m=N$.

**Significance.** The construction shows what an unmarked diffraction pattern can miss and what an observer reference can recover. For the second array the strict fraction tends to a constant between $0.08036$ and $0.08042$ with error $O(\log(2L)/L)$. The paper also gives the full closed windows at arbitrary speed height, allowing individual exclusion radii. Lean verifies the six results and equation (2), including the limiting argument and numerical bounds. Ten computational checks passed.

## Verification and authorship

Lean 4.37.1 with Mathlib checks the stated formal results. The last page of each PDF identifies the results checked and the scope of the computational verification. A formal check does not establish priority, confirm that every sentence matches the formal statement or constitute peer review.

Robert Hovden directed the research and proposed the diffraction viewpoint. Hovden continuously reviewed intermediate outputs and used them to prioritize new research goals. Codex (OpenAI) and Claude (Anthropic) assisted with research, computation, formal proofs, writing and critical review.

Human review has been cursory. No proof has been validated by a human.
