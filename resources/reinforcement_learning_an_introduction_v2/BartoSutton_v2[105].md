case is when policy evaluation is stopped after just one sweep (one update of each state). This algorithm is called value iteration. It can be written as a particularly simple update operation that combines the policy improvement and truncated policy evaluation steps:

$$
\begin{array} { l l l } { v _ { k + 1 } ( s ) } & { \doteq } & { \displaystyle \operatorname* { m a x } _ { a } \mathbb { E } [ R _ { t + 1 } + \gamma v _ { k } ( S _ { t + 1 } ) | S _ { t } { = } s , A _ { t } { = } a ] } \\ { } & { = } & { \displaystyle \operatorname* { m a x } _ { a } \sum _ { s ^ { \prime } , r } p ( s ^ { \prime } , r \lfloor s , a ) \Big [ r + \gamma v _ { k } ( s ^ { \prime } ) \Big ] , } \\ \end{array}\tag{4.10}
$$

for all $s \in \mathcal { S }$ . For arbitrary $v _ { 0 }$ , the sequence $\{ v _ { k } \}$ can be shown to converge to $v _ { * }$ under the same conditions that guarantee the existence of $v _ { * }$

Another way of understanding value iteration is by reference to the Bellman optimality equation (4.1). Note that value iteration is obtained simply by turning the Bellman optimality equation into an update rule. Also note how the value iteration update is identical to the policy evaluation update (4.5) except that it requires the maximum to be taken over all actions. Another way of seeing this close relationship is to compare the backup diagrams for these algorithms on page 59 (policy evaluation) and on the left of Figure 3.4 (value iteration). These two are the natural backup operations for computing $v _ { \pi }$ and $v _ { * }$

Finally, let us consider how value iteration terminates. Like policy evaluation, value iteration formally requires an infinite number of iterations to converge exactly to $v _ { * }$ . In practice, we stop once the value function changes by only a small amount in a sweep. The box below shows a complete algorithm with this kind of termination condition.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
Value Iteration, for estimating ⇡ ⇡ ⇡⇤
Algorithm parameter: a small threshold $\theta &gt; 0$ determining accuracy of estimation
Initialize $V ( s )$ , for all $s \in \mathbb { S } ^ { + }$ arbitrarily except that $V ( t e r m i n a l ) = 0$
Loop:
$\Delta \gets 0$
Loop for each $s \in \mathcal { S } ;$
$v \gets V ( s )$
$\begin{array} { r } { V ( s ) \gets \operatorname* { m a x } _ { a } \sum _ { s ^ { \prime } , r } p ( s ^ { \prime } , r \lfloor s , a ) \big [ r + \gamma V ( s ^ { \prime } ) \big ] } \end{array}$
$\Delta \leftarrow \operatorname* { m a x } ( \Delta , | v - \overset { \cdot } { V } ( s ) | )$
until $\Delta &lt; \theta$
Output a deterministic policy, $\pi \approx \pi _ { * } ,$ such that
$\pi ( s ) = \arg \max _ { a } \sum _ { s ^ { \prime } , r } \hat { p ( s ^ { \prime } , r | s , a ) } [ \hat { r } + \gamma V ( s ^ { \prime } ) ]$
</div>

Value iteration e↵ectively combines, in each of its sweeps, one sweep of policy evaluation and one sweep of policy improvement. Faster convergence is often achieved by interposing multiple policy evaluation sweeps between each policy improvement sweep. In general, the entire class of truncated policy iteration algorithms can be thought of as sequences of sweeps, some of which use policy evaluation updates and some of which use value iteration updates. Because the max operation in (4.10) is the only di↵erence between