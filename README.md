# The Hovden Lonely Runner Theorem Bank

**A Directed AI Project**  
Directed by **Prof. Robert Hovden**  
Materials Science and Engineering · University of Michigan

*Chipping away at the Lonely Runner Conjecture.*

How far can a runner get from their nearest neighbor on a circular track? This project brings together theorems, proofs, code, and data to study that question one family of speeds at a time.

## The conjecture

Suppose $N \ge 2$ runners start together on a track of circumference one. Each runs at a distinct constant speed. The **Lonely Runner Conjecture** says that every runner has a time when all the others are at least $1/N$ of a lap away, measured along the shorter arc. Each runner may have a different time.

Choose one runner as the observer. Subtract that runner’s speed from all the others to get $N-1$ nonzero relative velocities $v_1, \ldots, v_{N-1}$. Write $\lVert x \rVert$ for the distance from $x$ to the nearest integer. The goal is to find a time $t>0$ such that

$$
\min_{1 \le i \le N-1} \lVert v_i t \rVert \ge \frac{1}{N}.
$$

## Why the bound is sharp

**Classical example · Consecutive speeds.** For an observer with relative speeds $1,2,\ldots,N-1$, the greatest possible distance to the nearest runner is exactly $1/N$.

**Proof.** At $t=1/N$ the runners are equally spaced, so the observer attains the bound. To see why no time can do better, place the $N$ points

$$
0,\ t,\ 2t,\ \ldots,\ (N-1)t \pmod{1}
$$

in order around the track. Their $N$ circular gaps sum to one, so some gap is at most $1/N$. Label each point by its speed, starting with zero for the observer. If the endpoints of that gap have labels $i$ and $j$, their separation is also the distance from the observer to the runner with speed $|i-j|$. That speed belongs to our list. The argument still works when points coincide, since the gap is then zero. ∎

The key step is that **every difference of two speeds appears again as a speed relative to the observer**, up to sign. For speeds $0,1,3,7$, the difference $7-3=4$ is missing. At $t=1/4$, runners 3 and 7 coincide while the observer is a full quarter lap from the nearest runner. The smallest gap on the track is zero, yet the observer is lonely.

### An exact check for speeds 0, 1, 2, and 3

At $t=1/4$, the three other runners have traveled $1/4$, $1/2$, and $3/4$ of a lap. The last runner is only a quarter lap away in the opposite direction.

```python
from fractions import Fraction

speeds = (1, 2, 3)
t = Fraction(1, 4)
positions = [(v * t) % 1 for v in speeds]
distances = [min(x, 1 - x) for x in positions]
assert min(distances) == Fraction(1, 4)
```

This exact calculation checks one time for one observer. The gap argument above gives the upper bound for every time and every size of this family.

## How the project uses AI

Prof. Hovden directs the research questions and priorities. AI tools help propose lemmas, look for counterexamples, draft proofs, and write verification code. A useful entry makes it possible for a reader to challenge the argument or reproduce the calculation.

| Entry | What to look for |
| --- | --- |
| Established result | A source, precise hypotheses, and an explanation of how the result applies. |
| Proposed proof | The argument, its dependencies, any gaps, and the review status. |
| Computation | The inputs, code, arithmetic used, and exact range of cases checked. |
| Open question | A testable statement and the obstacle that remains. |

Each entry should identify who or what checked it. An AI critique, a human review, and a machine-checked proof provide different kinds of evidence. Any formal verification should identify exactly which statement was checked.

This introduction and its Python example were drafted with OpenAI Codex. The consecutive-speed example illustrates a classical bound and carries no claim of novelty.

## Further reading

Guillem Perarnau and Oriol Serra, *The Lonely Runner Conjecture turns 60* (2024, revised 2025), arXiv:2409.20160. This survey covers the history of the problem, its equivalent formulations, and open questions.
