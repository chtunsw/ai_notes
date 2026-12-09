## 5.6 Incremental Implementation

Monte Carlo prediction methods can be implemented incrementally, on an episode-by-episode basis, using extensions of the techniques described in Chapter 2 (Section 2.4). Whereas in Chapter 2 we averaged rewards, in Monte Carlo methods we average returns. In all other respects exactly the same methods as used in Chapter 2 can be used for onpolicy Monte Carlo methods. For o↵-policy Monte Carlo methods, we need to separately consider those that use ordinary importance sampling and those that use weighted importance sampling.

In ordinary importance sampling, the returns are scaled by the importance sampling ratio $\rho _ { t : T ( t ) - 1 } ( 5 . 3 )$ , then simply averaged, as in (5.5). For these methods we can again use the incremental methods of Chapter 2, but using the scaled returns in place of the rewards of that chapter. This leaves the case of o↵-policy methods using weighted importance sampling. Here we have to form a weighted average of the returns, and a slightly di↵erent incremental algorithm is required.

Suppose we have a sequence of returns $G _ { 1 } , G _ { 2 } , \ldots , G _ { n - 1 }$ , all starting in the same state and each with a corresponding random weight $W _ { i } ( \operatorname { e . g . , } W _ { i } = \rho _ { t _ { i } : T ( t _ { i } ) - 1 } )$ . We wish to form the estimate

$$
V _ { n } \doteq \frac { \sum _ { k = 1 } ^ { n - 1 } W _ { k } G _ { k } } { \sum _ { k = 1 } ^ { n - 1 } W _ { k } } , \qquad n \geq 2 ,\tag{5.7}
$$

and keep it up-to-date as we obtain a single additional return $G _ { n }$ . In addition to keeping track of $V _ { n }$ , we must maintain for each state the cumulative sum $C _ { n }$ of the weights given to the first n returns. The update rule for $V _ { n }$ is

$$
V _ { n + 1 } \doteq V _ { n } + \frac { W _ { n } } { C _ { n } } \Big [ G _ { n } - V _ { n } \Big ] , \qquad n \geq 1 ,\tag{5.8}
$$

and

$$
C _ { n + 1 } \doteq C _ { n } + W _ { n + 1 } ,
$$

where $C _ { 0 } \doteq 0$ (and $V _ { 1 }$ is arbitrary and thus need not be specified). The box on the next page contains a complete episode-by-episode incremental algorithm for Monte Carlo policy evaluation. The algorithm is nominally for the o↵-policy case, using weighted importance sampling, but applies as well to the on-policy case just by choosing the target and behavior policies as the same (in which case (⇡ = b), W is always 1). The approximation $Q$ converges to $q _ { \pi }$ (for all encountered state–action pairs) while actions are selected according to a potentially di↵erent policy, b.

Exercise 5.9 Modify the algorithm for first-visit MC policy evaluation (Section 5.1) to use the incremental implementation for sample averages described in Section 2.4. ⇤

Exercise 5.10 Derive the weighted-average update rule (5.8) from (5.7). Follow the pattern of the derivation of the unweighted rule (2.3). ⇤