## 10.2 Semi-gradient n-step Sarsa

We can obtain an n-step version of episodic semi-gradient Sarsa by using an n-step return as the update target in the semi-gradient Sarsa update equation (10.1). The n-step return immediately generalizes from its tabular form (7.4) to a function approximation form:

$$
G _ { t : t + n } \doteq R _ { t + 1 } { + } \gamma R _ { t + 2 } { + } { \cdots } { + } \gamma ^ { n - 1 } R _ { t + n } { + } \gamma ^ { n } \hat { q } ( S _ { t + n } , A _ { t + n } , \mathbf { w } _ { t + n - 1 } ) , \quad t { + } n < T ,\tag{10.4}
$$

with $G _ { t : t + n } \doteq G _ { t } { \mathrm { ~ i f ~ } } t + n \geq T ,$ , as usual. The n-step update equation is

$$
\mathbf { w } _ { t + n } \doteq \mathbf { w } _ { t + n - 1 } + \alpha \left[ G _ { t : t + n } - \hat { q } ( S _ { t } , A _ { t } , \mathbf { w } _ { t + n - 1 } ) \right] \nabla \hat { q } ( S _ { t } , A _ { t } , \mathbf { w } _ { t + n - 1 } ) , \qquad 0 \leq t < T .\tag{10.5}
$$

Complete pseudocode is given in the box below.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
Episodic semi-gradient n-step Sarsa for estimating $0 . 0 6 \approx 0 . 0 6$ or q⇡
Input: a di↵erentiable action-value function parameterization $\hat { q } : \mathcal { S } \times \mathcal { A } \times \mathbb { R } ^ { d } \rightarrow$ R
Input: a policy $\pi$ (if estimating $q _ { \pi } )$
Algorithm parameters: step size $\alpha &gt; 0 ,$ small $\varepsilon &gt; 0 ,$ a positive integer n
Initialize value-function weights $\mathbf { w } \in \mathbb { R } ^ { d }$ arbitrarily $\left( \mathrm { e . g . ,  \mathbf { w } = \mathbf { 0 } } \right)$
All store and access operations $( S _ { t } ,   A _ { t } ,$ and $R _ { t } \big )$ can take their index mod $n + 1$
Loop for each episode:
Initialize and store $S _ { 0 } \neq$ terminal
Select and store an action $A _ { 0 } \sim \pi ( \cdot | S _ { 0 } )$ or "-greedy wrt $\hat { q } ( S _ { 0 } , \cdot , \mathbf { w } )$
$T \leftarrow \infty$
Loop for $t = 0 , 1 , 2 , \ldots :$
If $t &lt; T ,$ then:
Take action $A _ { t }$
Observe and store the next reward as $R _ { t + 1 }$ and the next state as $S _ { t + 1 }$
If $S _ { t + 1 }$ is terminal, then:
$T \leftarrow t + 1$
else:
Select and store $A _ { t + 1 } \sim \pi ( \cdot | S _ { t + 1 } )$ or "-greedy wrt $\hat { q } ( S _ { t + 1 } , \cdot , \mathbf { w } )$
$\tau \gets t - n + 1$ (⌧ is the time whose estimate is being updated)
$If $\tau \geq 0 ;$$
$\begin{array} { r } { G \gets \sum _ { i = \tau + 1 } ^ { \operatorname* { m i n } ( \tau + n , T ) } \gamma ^ { i - \tau - 1 } R _ { i } } \end{array}$
If $\tau + n &lt; \dot { T } ,$ , then $\begin{array} { r } { G \gets G + \gamma ^ { n } \hat { q } ( S _ { \tau + n } , A _ { \tau + n } , \mathbf { w } ) } \end{array}$ $( G _ { \tau : \tau + n } )$
$\mathbf { w } \leftarrow \mathbf { w } + \alpha \left[ G - \hat { q } ( S _ { \tau } , A _ { \tau } , \mathbf { w } ) \right] \nabla \hat { q } ( S _ { \tau } , A _ { \tau } , \mathbf { w } )$
Until $\tau = T - 1$
</div>

As we have seen before, performance is best if an intermediate level of bootstrapping is used, corresponding to an n larger than 1. Figure 10.3 shows how this algorithm tends to learn faster and obtain a better asymptotic performance at $n   =   8$ than at n = 1 on the Mountain Car task. Figure 10.4 shows the results of a more detailed study of the e↵ect of the parameters ↵ and n on the rate of learning on this task.