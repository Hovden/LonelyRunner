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
\mu_\delta(V)=\operatorname{Leb}\bigl(L_\delta(V)\bigr).
$$

At $\delta=1/N$, the conjecture asks whether $L_\delta(V)$ is nonempty. The theorem bank asks **where those times occur, how long they last, and how changing one speed can change the answer**.

Consider three runners, counting the observer. Changing the second relative speed from 2 to 3 changes the answer from two isolated instants to an entire interval.

| Relative speeds | Lonely times in one period | Total duration |
| --- | --- | --- |
| $V=\lbrace 1,2\rbrace$ | $\lbrace 1/3, 2/3\rbrace$ | $0$ |
| $V=\lbrace 1,3\rbrace$ | $[4/9, 5/9]$ | $1/9$ |

Both observers become lonely. A test based only on positive duration would miss the first case.

## Discoveries to date

Prof. Hovden directs the mathematical questions. AI systems help explore speed sets, search for counterexamples, and examine proposed arguments. The results below describe the project’s work on integer speeds. They do not settle the full conjecture.

### Theorem A and A′ · Exact intervals and isolated times

**Theorem A** partitions the period at a prescribed threshold $\delta$ and identifies the intervals that contribute to $\mu_\delta(V)$. Write the endpoints of the disjoint components as $a_r,b_r$. The distinction between duration and existence is captured by

$$
\mu_\delta(V)=\sum_{r: a_r<b_r}(b_r-a_r),\qquad
L_\delta(V)=\bigcup_{r: a_r\le b_r}[a_r,b_r].
$$

**A′** retains equality at the endpoints. A component with $a_r=b_r$ contributes a valid time even though it adds nothing to the sum. This is precisely what happens for $V=\lbrace 1,2\rbrace$ at $\delta=1/3$.

### Theorem B · First returns with two primes

For distinct primes $p$ and $q$, Theorem B gives the first return windows in the project’s two-prime family. A window $[a_r,b_r]$ specifies both when the observer first qualifies in that part of the cycle and how long the separation persists. The total $\mu_\delta(V)$ alone cannot recover $a_r$ or $b_r$.

### Theorem C · Duration for doubling chains

Every positive integer speed has a unique form $v=2^j m$ with $m$ odd. For each odd $m$, write $S_m=\lbrace j\ge 0:2^jm\in V\rbrace$ for the exponents present in that chain. For example, the speeds $3,6,24$ give $S_3=\lbrace 0,1,3\rbrace$. Theorem C gives a uniform formula for $\mu_{1/N}(V)$ across the doubling-chain profiles studied in the project.

### Theorem D · Sharp coefficient and uniqueness

Which doubling pattern is extremal? Write $c(S)$ for the leading coefficient in the duration formula for an admissible profile $S$. Theorem D identifies the sharp value $c_{\ast}$ and the unique profile $S_{\ast}$ attaining it. It also bounds the gap $|c(S)-c_{\ast}|$ in terms of where $S$ first departs from the alternating pattern of $S_{\ast}$.

### Proposition 1 · Deletions from an arithmetic progression

Start with $M$ equally spaced speeds and remove the labels in $D\subsetneq\lbrace 1,\ldots,M\rbrace$. For positive integer spacing $d$, the retained speeds and runner count are

$$
V_D=\lbrace dj:1\le j\le M, j\notin D\rbrace,\qquad N=M-|D|+1.
$$

Proposition 1 gives an exact expression for $\mu_{1/N}(V_D)$ after arbitrary deletions. The threshold uses the surviving runners, including the observer, so changing $D$ can change both the speed set and the separation required.

## Release plan

The full theorem statements will appear soon, followed by the proofs. Code and research handoffs will follow much later.
