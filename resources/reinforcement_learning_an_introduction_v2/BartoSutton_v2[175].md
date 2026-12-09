We can think of the 3-step tree-backup update as consisting of 6 half-steps, alternating between sample half-steps from an action to a subsequent state, and expected half-steps considering from that state all possible actions with their probabilities of occuring under the policy.

Now let us develop the detailed equations for the n-step tree-backup algorithm. The one-step return (target) is the same as that of Expected Sarsa,

$$
G _ { t : t + 1 } \doteq R _ { t + 1 } + \gamma \sum _ { a } \pi ( a | S _ { t + 1 } ) Q _ { t } ( S _ { t + 1 } , a ) ,\tag{7.15}
$$

for $t < T - 1$ , and the two-step tree-backup return is

$$
\begin{aligned} { G _ { t : t + 2 } } & { { } \doteq R _ { t + 1 } + \gamma \sum _ { a \neq A _ { t + 1 } } \pi ( a | S _ { t + 1 } ) Q _ { t + 1 } ( S _ { t + 1 } , a ) } \\ { } & { { } \quad + \gamma \pi ( A _ { t + 1 } | S _ { t + 1 } ) \Big ( R _ { t + 2 } + \gamma \sum _ { a } \pi ( a | S _ { t + 2 } ) Q _ { t + 1 } ( S _ { t + 2 } , a ) \Big ) } \\ { } & { { } = R _ { t + 1 } + \gamma \sum _ { a \neq A _ { t + 1 } } \pi ( a | S _ { t + 1 } ) Q _ { t + 1 } ( S _ { t + 1 } , a ) + \gamma \pi ( A _ { t + 1 } | S _ { t + 1 } ) G _ { t + 1 : t + 2 } , } \\ \end{aligned}
$$

for $t < T - 2$ . The latter form suggests the general recursive definition of the tree-backup n-step return:

$$
G _ { t : t + n } \doteq R _ { t + 1 } + \gamma \sum _ { a \neq A _ { t + 1 } } \pi ( a | S _ { t + 1 } ) Q _ { t + n - 1 } ( S _ { t + 1 } , a ) \; + \; \gamma \pi ( A _ { t + 1 } | S _ { t + 1 } ) G _ { t + 1 : t + n } ,\tag{7.16}
$$

for $t < T - 1 , n \geq 2$ , with the $n = 1$ case handled by (7.15) except for $G _ { T - 1 : t + n } \doteq R _ { T }$ This target is then used with the usual action-value update rule from n-step Sarsa:

$$
Q _ { t + n } ( S _ { t } , A _ { t } ) \doteq Q _ { t + n - 1 } ( S _ { t } , A _ { t } ) + \alpha \left[ G _ { t : t + n } - Q _ { t + n - 1 } ( S _ { t } , A _ { t } ) \right] ,
$$

for $0 \; \leq \; t \; < \; T$ , while the values of all other state–action pairs remain unchanged: $Q _ { t + n } ( s , a ) = Q _ { t + n - 1 } ( s , a )$ , for all $s , a$ such that $s \neq S _ { t }$ or $a   \neq   A _ { t }$ . Pseudocode for this algorithm is shown in the box on the next page.

Exercise 7.11 Show that if the approximate action values are unchanging, then the tree-backup return (7.16) can be written as a sum of expectation-based TD errors:

$$
G _ { t : t + n } = Q ( S _ { t } , A _ { t } ) + \sum _ { k = t } ^ { \operatorname* { m i n } ( t + n - 1 , T - 1 ) } \delta _ { k } \prod _ { i = t + 1 } ^ { k } \gamma \pi ( A _ { i } | S _ { i } ) ,
$$

where $\delta _ { t } \doteq R _ { t + 1 } + \gamma \bar { V } _ { t } ( S _ { t + 1 } ) - Q ( S _ { t } , A _ { t } )$ and $\bar { V } _ { t }$ is given by (7.8).