complete return:

$$
G _ { t } \doteq R _ { t + 1 } + \gamma R _ { t + 2 } + \gamma ^ { 2 } R _ { t + 3 } + \cdots + \gamma ^ { T - t - 1 } R _ { T } ,
$$

where $T$ is the last time step of the episode. Let us call this quantity the target of the update. Whereas in Monte Carlo updates the target is the return, in one-step updates the target is the first reward plus the discounted estimated value of the next state, which we call the one-step return:

$$
G _ { t : t + 1 } \doteq R _ { t + 1 } + \gamma V _ { t } ( S _ { t + 1 } ) ,
$$

where $V _ { t } : \mathcal { S } \rightarrow \mathbb { R }$ here is the estimate at time t of $v _ { \pi }$ . The subscripts on $G _ { t : t + 1 }$ indicate that it is a truncated return for time t using rewards up until time t+1, with the discounted estimate $\gamma V _ { t } ( S _ { t + 1 } )$ taking the place of the other terms $\begin{array} { r } { \gamma R _ { t + 2 }   +   \gamma ^ { 2 } R _ { t + 3 }   +   \cdots   +   \gamma ^ { T - t - 1 } R _ { T } } \end{array}$ of the full return, as discussed in the previous chapter. Our point now is that this idea makes just as much sense after two steps as it does after one. The target for a two-step update is the two-step return:

$$
G _ { t : t + 2 } \doteq R _ { t + 1 } + \gamma R _ { t + 2 } + \gamma ^ { 2 } V _ { t + 1 } ( S _ { t + 2 } ) ,
$$

where now $\gamma ^ { 2 } V _ { t + 1 } ( S _ { t + 2 } )$ corrects for the absence of the terms $\gamma ^ { 2 } R _ { t + 3 } + \gamma ^ { 3 } R _ { t + 4 } + \cdots +$ $\gamma ^ { T - t - 1 } R _ { T }$ . Similarly, the target for an arbitrary n-step update is the n-step return:

$$
G _ { t : t + n } \doteq R _ { t + 1 } + \gamma R _ { t + 2 } + \cdots + \gamma ^ { n - 1 } R _ { t + n } + \gamma ^ { n } V _ { t + n - 1 } ( S _ { t + n } ) ,\tag{7.1}
$$

for all $n , t$ such that $n \geq 1$ and $0 \leq t < T - n$ All n-step returns can be considered approximations to the full return, truncated after n steps and then corrected for the remaining missing terms by $V _ { t + n - 1 } ( S _ { t + n } )$ . If $t + n \geq T$ (if the n-step return extends to or beyond termination), then all the missing terms are taken as zero, and the n-step return defined to be equal to the ordinary full return $( G _ { t : t + n } \doteq G _ { t } { \mathrm { ~ i f ~ } } t + n \geq T )$

Note that n-step returns for $n > 1$ involve future rewards and states that are not available at the time of transition from t to $t + 1$ . No real algorithm can use the n-step return until after it has seen $R _ { t + n }$ and computed $V _ { t + n - 1 }$ The first time these are available is $t + n$ . The natural state-value learning algorithm for using n-step returns is thus

$$
V _ { t + n } ( S _ { t } ) \doteq V _ { t + n - 1 } ( S _ { t } ) + \alpha \big [ G _ { t : t + n } - V _ { t + n - 1 } ( S _ { t } ) \big ] , \qquad 0 \leq t < T ,\tag{7.2}
$$

while the values of all other states remain unchanged: $V _ { t + n } ( s ) = V _ { t + n - 1 } ( s )$ , for all $s   \neq   S _ { t }$ We call this algorithm n-step TD. Note that no changes at all are made during the first $n - 1$ steps of each episode. To make up for that, an equal number of additional updates are made at the end of the episode, after termination and before starting the next episode. Complete pseudocode is given in the box on the next page.

Exercise 7.1 In Chapter 6 we noted that the Monte Carlo error can be written as the sum of TD errors (6.6) if the value estimates don’t change from step to step. Show that the n-step error used in (7.2) can also be written as a sum TD errors (again if the value estimates don’t change) generalizing the earlier result. ⇤

Exercise 7.2 (programming) With an n-step method, the value estimates do change from step to step, so an algorithm that used the sum of TD errors (see previous exercise) in