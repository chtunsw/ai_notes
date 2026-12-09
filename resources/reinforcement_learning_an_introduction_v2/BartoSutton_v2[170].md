Exercise $7 . 4$ Prove that the n-step return of Sarsa (7.4) can be written exactly in terms of a novel TD error, as

$$
G _ { t : t + n } = Q _ { t - 1 } ( S _ { t } , A _ { t } ) + \sum _ { k = t } ^ { \operatorname* { m i n } ( t + n , T ) - 1 } \gamma ^ { k - t } \left[ R _ { k + 1 } + \gamma Q _ { k } ( S _ { k + 1 } , A _ { k + 1 } ) - Q _ { k - 1 } ( S _ { k } , A _ { k } ) \right] .\tag{7.6}
$$

What about Expected Sarsa? The backup diagram for the n-step version of Expected Sarsa is shown on the far right in Figure 7.3. It consists of a linear string of sample actions and states, just as in n-step Sarsa, except that its last element is a branch over all action possibilities weighted, as always, by their probability under ⇡. This algorithm can be described by the same equation as n-step Sarsa (above) except with the n-step return redefined as

$$
G _ { t : t + n } \doteq R _ { t + 1 } + \cdots + \gamma ^ { n - 1 } R _ { t + n } + \gamma ^ { n } \bar { V } _ { t + n - 1 } ( S _ { t + n } ) , \qquad \quad t + n < T ,\tag{7.7}
$$

(with $G _ { t : t + n } \dot { = } G _ { t }$ for $t + n \geq T )$ where $\bar { V } _ { t } ( s )$ is the expected approximate value of state s, using the estimated action values at time t, under the target policy:

$$
\bar { V } _ { t } ( s ) \doteq \sum _ { a } \pi ( a | s ) Q _ { t } ( s , a ) , \qquad \mathrm { f o r ~ a l l ~ } s \in \mathfrak { K } .\tag{7.8}
$$

Expected approximate values are used in developing many of the action-value methods in the rest of this book. If s is terminal, then its expected approximate value is defined to be 0.

## 7.3 n-step O↵-policy Learning

Recall that o↵-policy learning is learning the value function for one policy, ⇡, while following another policy, b. Often, ⇡ is the greedy policy for the current action-valuefunction estimate, and b is a more exploratory policy, perhaps "-greedy. In order to use the data from b we must take into account the di↵erence between the two policies, using their relative probability of taking the actions that were taken (see Section 5.5). In n-step methods, returns are constructed over n steps, so we are interested in the relative probability of just those n actions. For example, to make a simple o↵-policy version of n-step TD, the update for time t (actually made at time $t + n )$ can simply be weighted by $\rho _ { t : t + n - 1 }$

$$
V _ { t + n } ( S _ { t } ) \doteq V _ { t + n - 1 } ( S _ { t } ) + \alpha \rho _ { t : t + n - 1 } \left[ G _ { t : t + n } - V _ { t + n - 1 } ( S _ { t } ) \right] , \quad 0 \leq t < T ,\tag{7.9}
$$

where $\rho _ { t : t + n - 1 }$ , called the importance sampling ratio, is the relative probability under the two policies of taking the n actions from $A _ { t }$ to $A _ { t + n - 1 }$ (cf. Eq. 5.3):

$$
\rho _ { t : h } \doteq \prod _ { k = t } ^ { \operatorname* { m i n } ( h , T - 1 ) } \frac { \pi ( A _ { k } | S _ { k } ) } { b ( A _ { k } | S _ { k } ) } .\tag{7.10}
$$