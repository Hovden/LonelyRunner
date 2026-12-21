# The Hovden Lonely Runner Theorem Bank

**A Guided AI Mathematics Project**  
Directed by **Prof. Robert Hovden**  
University of Michigan

## The original problem

The [Lonely Runner Conjecture](https://arxiv.org/html/2409.20160v3#Thmtheorem1) asks whether every runner in a race eventually gets a moment alone. Its origins lie in [J. M. Wills’s 1968 paper on simultaneous Diophantine approximation](https://doi.org/10.1007/BF01362551).

Suppose $N \ge 2$ runners leave the same point on a circular track of circumference one. They move at distinct constant speeds $u_1,\ldots,u_N$. A runner is **lonely** when the shorter arc to every other runner is at least $1/N$ of a lap. With six runners, for instance, the chosen runner needs a clear sixth of a lap in both directions. The other five may be clustered together.

A full lap brings a runner back to the same position. So if two runners have traveled a difference of $x$ laps, their distance along the track is $\lVert x\rVert=\min_{m\in\mathbb Z}|x-m|$. The conjecture says

$$
\boxed{\displaystyle \forall i\in\lbrace 1,\ldots,N\rbrace\quad \exists t_i>0\quad \min_{j\ne i}\lVert (u_j-u_i)t_i\rVert\ge \frac{1}{N}.}
$$

The order of the quantifiers matters. Each runner gets their own time $t_i$. At that time, **all** the other runners must be far enough away from that runner at once. Checking each pair at a different time would miss the central difficulty.

## From a moment to a measure

Fix one runner as the observer. In the observer’s frame the other velocities are $u_j-u_i$. Reversing a sign leaves the circular distance unchanged. Here we study $k=N-1$ distinct positive integer relative speeds $V=\lbrace v_1,\ldots,v_k\rbrace$. The configuration repeats after one unit of time. For a separation threshold $0<\delta\le 1/2$, define the set of qualifying times and its total length by

$$
L_\delta(V)=\lbrace t\in[0,1) : \min_{v\in V}\lVert vt\rVert\ge\delta\rbrace,\qquad
\mu_\delta(V)=\mathrm{Leb}\bigl(L_\delta(V)\bigr).
$$

At $\delta=1/N$, the conjecture asks whether $L_\delta(V)$ is nonempty. The theorem bank asks **where those times occur, how long they last, and how changing one speed can change the answer**.

Consider three runners, counting the observer. Changing the second relative speed from 2 to 3 changes the answer from two isolated instants to an entire interval.

| Relative speeds | Lonely times in one period | Total duration |
| --- | --- | --- |
| $V=\lbrace 1,2\rbrace$ | $\lbrace 1/3, 2/3\rbrace$ | $0$ |
| $V=\lbrace 1,3\rbrace$ | $[4/9, 5/9]$ | $1/9$ |

Both observers become lonely. A test based only on positive duration would miss the first case.

## Discoveries to date

Prof. Hovden directs the mathematical questions. AI systems help explore speed sets, search for counterexamples, and examine proposed arguments. The results below describe the project’s work on integer speeds. These comparisons describe what each cited paper establishes. A change in the question or in the speed family does not imply a stronger numerical bound.

### Theorem A and A′ · Exact intervals and isolated times

**Theorem A** partitions the period at a prescribed threshold $\delta$ and identifies the intervals that contribute to $\mu_\delta(V)$. Write the endpoints of the disjoint components as $a_r,b_r$. The distinction between duration and existence is captured by

$$
\mu_\delta(V)=\sum_{r}(b_r-a_r),\qquad
L_\delta(V)=\bigcup_{r}[a_r,b_r].
$$

**A′** retains equality at the endpoints. A component with $a_r=b_r$ contributes a valid time even though it adds nothing to the sum. This is precisely what happens for $V=\lbrace 1,2\rbrace$ at $\delta=1/3$.

**Earlier work.** The classical reduction in [Perarnau and Serra, §2, equation (4)](https://arxiv.org/html/2409.20160v3#S2) gives candidate times $t=\ell/(v_i+v_j)$ for maximum separation. [Zhang, Propositions 2.5–2.6](https://arxiv.org/html/2608.13599v3#S2.SS2) also gives exact open intervals for a progression with one speed removed. A and A′ treat the whole period for a prescribed threshold and keep track of isolated equality cases.

### Theorem B · First returns with two primes

[Rifford](https://arxiv.org/abs/2111.13688) bounds the wait for a first lonely time in terms of laps by the slowest moving runner, with results for $3\le N\le 6$ total runners. **Theorem B** asks a more specific question. For the family governed by two distinct primes $p,q$, it gives both endpoints $[a_r,b_r]$ of the first return windows. This determines the start and duration of each such window. The two results use different hypotheses.

### Theorem C · Duration for doubling chains

Every positive integer speed has a unique form $v=2^j m$ with $m$ odd. For each odd $m$, write $S_m=\lbrace j\ge 0:2^jm\in V\rbrace$ for the exponents present in that chain. For example, the speeds $3,6,24$ give $S_3=\lbrace 0,1,3\rbrace$.

**Earlier work.** [Barajas and Serra, as stated in Theorem 18 of the survey](https://arxiv.org/html/2409.20160v3#S7.SS3), guarantee at least one lonely time when the entire sorted list satisfies $v_{i+1}\ge 2v_i$. A doubling chain groups speeds with the same odd part. Different chains can interleave, so the two conditions differ. **Theorem C** gives a uniform formula for $\mu_{1/N}(V)$ across the doubling-chain profiles studied in the project.

### Theorem D · Sharp coefficient and uniqueness

**Which quantity is sharp?** [Zhang’s classification of one-entry changes](https://arxiv.org/abs/2608.13599) concerns tightness, meaning that the maximum separation equals $1/N$. Theorem D optimizes the leading coefficient of the duration in Theorem C’s family.

Write $c(S)$ for the leading coefficient in the duration formula for an admissible profile $S$. Theorem D identifies the sharp value $c_{\ast}$ and the unique profile $S_{\ast}$ attaining it. It also bounds the gap $|c(S)-c_{\ast}|$ in terms of where $S$ first departs from the alternating pattern of $S_{\ast}$.

### Proposition 1 · Deletions from an arithmetic progression

[Zhang, §2.2](https://arxiv.org/html/2608.13599v3#S2.SS2) computes the intervals left after **one deletion** from the speeds $1,\ldots,n-1$ at the fixed threshold $1/n$. [Hu and Jing, Lemma 3.3](https://arxiv.org/html/2610.23790v1#S3.Thmtheorem3) quantify overlaps between intervals from pairs of speeds.

**Proposition 1** gives the total duration for **an arbitrary set of deletions** from a progression. For integer spacing $d\ge 1$ and deleted labels $D\subsetneq\lbrace 1,\ldots,M\rbrace$, the remaining speeds are

$
V_D=\lbrace dj:1\le j\le M, j\notin D\rbrace.
$

The comparison concerns how many labels can be removed. The reference threshold matters because $1/(M+1)$ for the original progression and $1/(M-|D|+1)$ for the remaining runners differ whenever a speed is removed.

## Release plan

The full theorem statements will appear soon, followed by the proofs. Code and research handoffs will follow much later.
