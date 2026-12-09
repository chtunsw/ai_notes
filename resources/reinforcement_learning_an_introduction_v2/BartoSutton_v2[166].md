<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
n-step TD for estimating V ⇡ v⇡
Input: a policy ⇡
Algorithm parameters: step size $\alpha \in ( 0 , 1 ]$ a positive integer n
Initialize $V ( s )$ arbitrarily, for all $s \in \mathbb { S }$
All store and access operations (for $S _ { t }$ and $R _ { t } \Big )$ can take their index mod $n + 1$
Loop for each episode:
Initialize and store $S _ { 0 } \neq$ terminal
$T \leftarrow \infty$
Loop for $t = 0 , 1 , 2 , \ldots$
$If $t &lt; T ,$$ then:
Take an action according to $\pi ( \cdot | S _ { t } )$
Observe and store the next reward as $R _ { t + 1 }$ and the next state as $S _ { t + 1 }$
If $S _ { t + 1 }$ is terminal, then $T \leftarrow t + 1$
$\tau \gets t - n + 1$ (⌧ is the time whose state’s estimate is being updated)
If $\tau \geq 0 { \mathrm { : } }$
$\begin{array} { r } { G \gets \sum _ { i = \tau + 1 } ^ { \operatorname* { m i n } ( \tau + n , T ) } \gamma ^ { i - \tau - 1 } R _ { i } } \end{array}$
If $\tau + n &lt; \dot { T } ,$ then: $G \gets G + \gamma ^ { n } V ( S _ { \tau + n } )$ (G⌧:⌧+n)
$V ( S _ { \tau } ) \leftarrow V ( S _ { \tau } ) + \alpha \left[ G - V ( S _ { \tau } ) \right]$
Until $\tau = T - 1$
</div>

place of the error in (7.2) would actually be a slightly di↵erent algorithm. Would it be a better algorithm or a worse one? Devise and program a small experiment to answer this question empirically. ⇤

The n-step return uses the value function $V _ { t + n - 1 }$ to correct for the missing rewards beyond $R _ { t + n }$ . An important property of n-step returns is that their expectation is guaranteed to be a better estimate of $v _ { \pi }$ than $V _ { t + n - 1 }$ is, in a worst-state sense. That is, the worst error of the expected n-step return is guaranteed to be less than or equal to $\gamma ^ { n }$ times the worst error under $V _ { t + n - 1 }$

$$
\operatorname* { m a x } _ { s } \Bigl | \mathbb { E } _ { \pi } [ G _ { t : t + n } | S _ { t } { = } s ] - v _ { \pi } ( s ) \Bigr | \leq \gamma ^ { n } \operatorname* { m a x } _ { s } \Bigl | V _ { t + n - 1 } ( s ) - v _ { \pi } ( s ) \Bigr | ,\tag{7.3}
$$

for all $n \geq 1$ . This is called the error reduction property of n-step returns. Because of the error reduction property, one can show formally that all n-step TD methods converge to the correct predictions under appropriate technical conditions. The n-step TD methods thus form a family of sound methods, with one-step TD methods and Monte Carlo methods as extreme members.

Example 7.1: n-step TD Methods on the Random Walk Consider using n-step TD methods on the 5-state random walk task described in Example 6.2 (page 125). Suppose the first episode progressed directly from the center state, C, to the right, through D and E, and then terminated on the right with a return of 1. Recall that the estimated values of all the states started at an intermediate value, $V ( s ) = 0 . 5$ . As a result of this experience, a one-step method would change only the estimate for the last state,