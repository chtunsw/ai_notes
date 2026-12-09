for all $s \in \mathcal { S } ,   a \in \mathcal { A } ( s )$ , and $s ^ { \prime } \in \mathbb { S } ^ { + }$ . As we shall see, DP algorithms are obtained by turning Bellman equations such as these into assignments, that is, into update rules for improving approximations of the desired value functions.

## 4.1 Policy Evaluation (Prediction)

First we consider how to compute the state-value function $v _ { \pi }$ for an arbitrary policy $\pi .$ This is called policy evaluation in the DP literature. We also refer to it as the prediction problem. Recall from Chapter 3 that, for all $s \in \mathbb { S }$

$$
v _ { \pi } ( s ) \doteq \mathbb { E } _ { \pi } [ G _ { t } | S _ { t }   =   s ]
$$

$$
= \mathbb { E } _ { \pi } [ R _ { t + 1 } + \gamma G _ { t + 1 } | S _ { t } \mathop { = } s ]\tag{from (3.9)}
$$

$$
= \mathbb { E } _ { \pi } [ R _ { t + 1 } + \gamma v _ { \pi } ( S _ { t + 1 } ) | S _ { t } \mathop { = } s ]\tag{4.3}
$$

$$
= \sum _ { a } \pi ( a | s ) \sum _ { s ^ { \prime } , r } p ( s ^ { \prime } , r \lfloor s , a ) \Big [ r + \gamma v _ { \pi } ( s ^ { \prime } ) \Big ] ,\tag{4.4}
$$

where $\pi ( a | s )$ is the probability of taking action a in state s under policy $\pi ,$ and the expectations are subscripted by ⇡ to indicate that they are conditional on ⇡ being followed. The existence and uniqueness of $v _ { \pi }$ are guaranteed as long as either $\gamma < 1$ or eventual termination is guaranteed from all states under the policy ⇡.

If the environment’s dynamics are completely known, then (4.4) is a system of $\| \mathcal { S } \|$ simultaneous linear equations in |S| unknowns (the $v _ { \pi } ( s ) ,   s \in \mathfrak { S } )$ . In principle, its solution is a straightforward, if tedious, computation. For our purposes, iterative solution methods are most suitable. Consider a sequence of approximate value functions $v _ { 0 } , v _ { 1 } , v _ { 2 } , \ldots ,$ each mapping $\mathcal { S } ^ { + }$ to R (the real numbers). The initial approximation, $v _ { 0 } ,$ is chosen arbitrarily (except that the terminal state, if any, must be given value 0), and each successive approximation is obtained by using the Bellman equation for $v _ { \pi } ( 4 . 4 )$ as an update rule:

$$
\begin{array} { l l l } { v _ { k + 1 } ( s ) } & { \doteq } & { \displaystyle \mathbb { E } _ { \pi } [ R _ { t + 1 } + \gamma v _ { k } ( S _ { t + 1 } ) \mid S _ { t } { = } s ] } \\ { } & { = } & { \displaystyle \sum _ { a } \pi ( a | s ) \sum _ { s ^ { \prime } , r } p ( s ^ { \prime } , r \lfloor s , a ) \Big [ r + \gamma v _ { k } ( s ^ { \prime } ) \Big ] , } \\ \end{array}\tag{4.5}
$$

for all $s \in \mathcal { S }$ . Clearly, $v _ { k } = v _ { \pi }$ is a fixed point for this update rule because the Bellman equation for $v _ { \pi }$ assures us of equality in this case. Indeed, the sequence $\{ v _ { k } \}$ can be shown in general to converge to $v _ { \pi }$ as $k \to \infty$ under the same conditions that guarantee the existence of $v _ { \pi }$ . This algorithm is called iterative policy evaluation.

To produce each successive approximation, $v _ { k + 1 }$ from $v _ { k }$ , iterative policy evaluation applies the same operation to each state s: it replaces the old value of s with a new value obtained from the old values of the successor states of $s ,$ and the expected immediate rewards, along all the one-step transitions possible under the policy being evaluated. We call this kind of operation an expected update. Each iteration of iterative policy evaluation updates the value of every state once to produce the new approximate value function