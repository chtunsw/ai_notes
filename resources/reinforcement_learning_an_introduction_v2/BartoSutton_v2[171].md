For example, if any one of the actions would never be taken by $\pi ( \mathrm { i . e . , } \pi ( A _ { k } | S _ { k } ) = 0 )$ then the n-step return should be given zero weight and be totally ignored. On the other hand, if by chance an action is taken that $\pi$ would take with much greater probability than b does, then this will increase the weight that would otherwise be given to the return. This makes sense because that action is characteristic of $\pi$ (and therefore we want to learn about it) but is selected only rarely by b and thus rarely appears in the data. To make up for this we have to over-weight it when it does occur. Note that if the two policies are actually the same (the on-policy case) then the importance sampling ratio is always 1. Thus our new update (7.9) generalizes and can completely replace our earlier n-step TD update. Similarly, our previous n-step Sarsa update can be completely replaced by a simple o↵-policy form:

$$
Q _ { t + n } ( S _ { t } , A _ { t } ) \doteq Q _ { t + n - 1 } ( S _ { t } , A _ { t } ) + \alpha \rho _ { t + 1 : t + n } \left[ G _ { t : t + n } - Q _ { t + n - 1 } ( S _ { t } , A _ { t } ) \right] ,\tag{7.11}
$$

for $0 \leq t < T$ . Note that the importance sampling ratio here starts and ends one step later than for n-step TD (7.9). This is because here we are updating a state–action pair. We do not have to care how likely we were to select the action; now that we have selected it we want to learn fully from what happens, with importance sampling only for subsequent actions. Pseudocode for the full algorithm is shown in the box below.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
O↵-policy n-step Sarsa for estimating Q ⇡ q⇤ or q⇡
Input: an arbitrary behavior policy b such that $b ( a | s ) &gt; 0 ,$ for all $s \in \mathfrak { S } , a \in \mathcal { A }$
Initialize $Q ( s , a )$ arbitrarily, for all $s \in \mathfrak { S } , a \in \mathcal { A }$
Initialize $\pi$ to be greedy with respect to $Q ,$ or as a fixed given policy
Algorithm parameters: step size $\alpha \in ( 0 , 1 ]$ a positive integer n
All store and access operations (for $S _ { t } ,   A _ { t }$ and $R _ { t } \big )$ can take their index mod $n + 1$
Loop for each episode:
Initialize and store $S _ { 0 } \neq$ terminal
Select and store an action $A _ { 0 } \sim b ( \cdot | S _ { 0 } )$
$T \leftarrow \infty$
Loop for $t = 0 , 1 , 2 , \ldots :$
If $t &lt; T ,$ then:
Take action $A _ { t }$
Observe and store the next reward as $R _ { t + 1 }$ and the next state as $S _ { t + 1 }$
If $S _ { t + 1 }$ is terminal, then:
$T \gets t + 1$
else:
Select and store an action $A _ { t + 1 } \sim b ( \cdot | S _ { t + 1 } )$
$\tau \gets t - n + 1$ (⌧ is the time whose estimate is being updated)
If $\tau \geq 0 ;$
$\rho \stackrel { - } { \leftarrow } \textstyle \prod _ { i = \tau + 1 } ^ { \operatorname* { m i n } ( \tau + n - 1 , T - 1 ) } \frac { \pi ( A _ { i } | S _ { i } ) } { L ( A _ { i } | S _ { i } ) }$ $\rho \gets \textstyle \prod _ { i = \tau + 1 } ^ { \operatorname* { m i n } ( \tau + 1 ) }$ $\frac { \dots } { b ( A _ { i } | S _ { i } ) }$ $( \rho _ { \tau + 1 : t + n - 1 } )$
$\begin{array} { r } { G \gets \sum _ { i = \tau + 1 } ^ { \operatorname* { m i n } ( \tau + n , T ) } \gamma ^ { i - \tau - 1 } \overset { \leftrightarrow } { R } _ { i } } \end{array}$
If $\tau + n &lt; \dot { T } ,$ then: $G \leftarrow G + \gamma ^ { n } Q ( S _ { \tau + n } , A _ { \tau + n } )$ $( G _ { \tau : \tau + n } )$
$Q ( S _ { \tau } , A _ { \tau } ) \leftarrow Q ( S _ { \tau } , A _ { \tau } ) + \alpha \rho \left[ G - Q ( S _ { \tau } , A _ { \tau } ) \right]$
If ⇡ is being learned, then ensure that $\pi ( \cdot | S _ { \tau } )$ is greedy wrt $Q$
Until $\tau = T - 1$
</div>