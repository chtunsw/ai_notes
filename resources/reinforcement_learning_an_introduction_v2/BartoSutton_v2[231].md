to the 19 states of the tabular problem. In particular, recall that state transitions were up to 100 states to the left or right. A typical transition would then be of 50 states to the right or left, which is quantitatively analogous to the single-state state transitions of the 19-state tabular system. To complete the match, we use here the same performance measure—an unweighted average of the RMS error over all states and over the first 10 episodes—rather than a VE objective as is otherwise more appropriate when using function approximation. ■

The semi-gradient n-step TD algorithm used in the example above is the natural extension of the tabular n-step TD algorithm presented in Chapter 7 to semi-gradient function approximation. Pseudocode is given in the box below.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
n-step semi-gradient TD for estimating $x = \frac { 1 } { 2 } \times \frac { 1 } { 2 }$
Input: the policy ⇡ to be evaluated
Input: a di↵erentiable function $\hat { v } : \mathbb { S } ^ { + } \times \mathbb { R } ^ { d } \to \mathbb { R }$ such that ˆv(terminal,·) = 0
Algorithm parameters: step size $\alpha &gt; 0$ a positive integer n
Initialize value-function weights w arbitrarily $\left( \mathrm { e . g . , } \mathbf { w } = \mathbf { 0 } \right)$
All store and access operations $( S _ { t }$ and $R _ { t } )$ can take their index mod $n + 1$
Loop for each episode:
Initialize and store $S _ { 0 } \neq$ terminal
$T \leftarrow \infty$
Loop for $t = 0 , 1 , 2 , \ldots$ :
If $t &lt; T ,$ then:
Take an action according to ⇡ $r ( \cdot | S _ { t } )$
Observe and store the next reward as $R _ { t + 1 }$ and the next state as $S _ { t + 1 }$
If $S _ { t + 1 }$ is terminal, then $T \leftarrow t + 1$
$\tau \leftarrow t - n + 1 \quad ( \tau$ is the time whose state’s estimate is being updated)
$If $\tau \geq 0 ;$$
$\begin{array} { r } { G \gets \sum _ { i = \tau + 1 } ^ { \operatorname* { m i n } ( \tau + n , T ) } \gamma ^ { i - \tau - 1 } R _ { i } } \end{array}$
If $\tau + n &lt; \dot { T } ,$ then: $G \gets G + \gamma ^ { n } \hat { v } ( S _ { \tau + n } \mathbf { , } \mathbf { w } )$ $( G _ { \tau : \tau + n } )$
$\mathbf { w } \leftarrow \mathbf { w } + \alpha \left[ G - \hat { v } ( S _ { \tau } \mathbf { , } \mathbf { w } ) \right] \nabla \hat { v } ( S _ { \tau } \mathbf { , } \mathbf { w } )$
Until $\tau = T - 1$
</div>

The key equation of this algorithm, analogous to (7.2), is

$$
\mathbf { w } _ { t + n } \doteq \mathbf { w } _ { t + n - 1 } + \alpha \left[ G _ { t : t + n } - \hat { v } ( S _ { t } \mathbf { , } \mathbf { w } _ { t + n - 1 } ) \right] \nabla \hat { v } ( S _ { t } \mathbf { , } \mathbf { w } _ { t + n - 1 } ) , \qquad 0 \leq t < T ,\tag{9.15}
$$

where the n-step return is generalized from (7.1) to

$$
G _ { t : t + n } \doteq R _ { t + 1 } + \gamma R _ { t + 2 } + \cdots + \gamma ^ { n - 1 } R _ { t + n } + \gamma ^ { n } \hat { v } ( S _ { t + n } , \mathbf { w } _ { t + n - 1 } ) , \quad 0 \leq t \leq T - n .\tag{9.16}
$$

Exercise 9.1 Show that tabular methods such as presented in Part I of this book are a special case of linear function approximation. What would the feature vectors be? ⇤