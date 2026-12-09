<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
O↵-policy MC prediction (policy evaluation) for estimating $( 0 ) \approx 2 0 0$
Input: an arbitrary target policy $\pi$
Initialize, for all $s \in \mathcal { S } ,   a \in \mathcal { A } ( s )$
$Q ( s , a ) \in \mathbb { R }$ (arbitrarily)
$C ( s , a ) \gets 0$
Loop forever (for each episode):
b any policy with coverage of $\pi$
Generate an episode following b: $S _ { 0 } , A _ { 0 } , R _ { 1 } , \ldots , S _ { T - 1 } , A _ { T - 1 } , R _ { T }$
$G \gets 0$
$W \leftarrow 1$
Loop for each step of episode, $t = T   -   1 , T   -   2 , \ldots , 0 ,$ while $W \neq 0 :$
$G \leftarrow \gamma G + R _ { t + 1 }$
$C ( S _ { t } , A _ { t } ) \leftarrow C ( S _ { t } , A _ { t } ) + W$
$\begin{array} { r } { Q ( S _ { t } , A _ { t } ) \leftarrow Q ( S _ { t } , A _ { t } ) + \frac { W } { C ( S _ { t } , A _ { t } ) } \left[ G - Q ( S _ { t } , A _ { t } ) \right] } \end{array}$
$\begin{array} { r } { W \leftarrow W \frac { \pi ( A _ { t } | S _ { t } ) } { b ( A _ { t } | S _ { t } ) } } \end{array}$
</div>

## 5.7 O↵-policy Monte Carlo Control

We are now ready to present an example of the second class of learning control methods we consider in this book: o↵-policy methods. Recall that the distinguishing feature of on-policy methods is that they estimate the value of a policy while using it for control. In o↵-policy methods these two functions are separated. The policy used to generate behavior, called the behavior policy, may in fact be unrelated to the policy that is evaluated and improved, called the target policy. An advantage of this separation is that the target policy may be deterministic (e.g., greedy), while the behavior policy can continue to sample all possible actions.

O↵-policy Monte Carlo control methods use one of the techniques presented in the preceding two sections. They follow the behavior policy while learning about and improving the target policy. These techniques require that the behavior policy has a nonzero probability of selecting all actions that might be selected by the target policy (coverage). To explore all possibilities, we require that the behavior policy be soft (i.e., that it select all actions in all states with nonzero probability).

The box on the next page shows an o↵-policy Monte Carlo control method, based on GPI and weighted importance sampling, for estimating $\pi _ { * }$ and $q _ { * }$ . The target policy $\pi \approx \pi _ { * }$ is the greedy policy with respect to $Q ,$ which is an estimate of $q _ { \pi }$ . The behavior policy $b$ can be anything, but in order to assure convergence of $\pi$ to the optimal policy, an infinite number of returns must be obtained for each pair of state and action. This can be assured by choosing $b$ to be "-soft. The policy $\pi$ converges to optimal at all encountered states even though actions are selected according to a di↵erent soft policy $b ,$ which may change between or even within episodes.