estimating expected values under one distribution given samples from another. We apply importance sampling to o↵-policy learning by weighting returns according to the relative probability of their trajectories occurring under the target and behavior policies, called the importance-sampling ratio. Given a starting state $S _ { t } .$ , the probability of the subsequent state–action trajectory, $A _ { t } , S _ { t + 1 } , A _ { t + 1 } , \ldots , S _ { T }$ , occurring under any policy $\pi$ is

$$
\begin{aligned} { } & { { } \operatorname* { P r } \{ A _ { t } , S _ { t + 1 } , A _ { t + 1 } , \ldots , S _ { T } \mid S _ { t } , A _ { t : T - 1 } \sim \pi \} } \\ { } & { { } \quad = \pi ( A _ { t } | S _ { t } ) p ( S _ { t + 1 } \thinspace \vert \thinspace S _ { t } , A _ { t } ) \pi ( A _ { t + 1 } | S _ { t + 1 } ) \cdots p ( S _ { T } \thinspace \vert \thinspace S _ { T - 1 } , A _ { T - 1 } ) } \\ { } & { { } \quad = \prod _ { k = t } ^ { T - 1 } \pi ( A _ { k } | S _ { k } ) p ( S _ { k + 1 } \thinspace \vert \thinspace S _ { k } , A _ { k } ) , } \\ \end{aligned}
$$

where $p$ here is the state-transition probability function defined by (3.4). Thus, the relative probability of the trajectory under the target and behavior policies (the importancesampling ratio) is

$$
\rho _ { t : T - 1 } \doteq \frac { \prod _ { k = t } ^ { T - 1 } \pi ( A _ { k } | S _ { k } ) p ( S _ { k + 1 } \thinspace | \thinspace S _ { k } , A _ { k } ) } { \prod _ { k = t } ^ { T - 1 } b ( A _ { k } | S _ { k } ) p ( S _ { k + 1 } \thinspace | \thinspace S _ { k } , A _ { k } ) } = \prod _ { k = t } ^ { T - 1 } \frac { \pi ( A _ { k } | S _ { k } ) } { b ( A _ { k } | S _ { k } ) } .\tag{5.3}
$$

Although the trajectory probabilities depend on the MDP’s transition probabilities, which are generally unknown, they appear identically in both the numerator and denominator, and thus cancel. The importance sampling ratio ends up depending only on the two policies and the sequence, not on the MDP.

Recall that we wish to estimate the expected returns (values) under the target policy, but all we have are returns $G _ { t }$ due to the behavior policy. These returns have the wrong expectation $\mathbb { E } [ G _ { t } | S _ { t }   =   s ] = v _ { b } ( s )$ and so cannot be averaged to obtain $v _ { \pi }$ . This is where importance sampling comes in. The ratio $\rho _ { t : T - 1 }$ transforms the returns to have the right expected value:

$$
\mathbb { E } [ \rho _ { t : T - 1 } G _ { t } | S _ { t } \mathop { = } s ] = v _ { \pi } ( s ) .\tag{5.4}
$$

Now we are ready to give a Monte Carlo algorithm that averages returns from a batch of observed episodes following policy b to estimate $v _ { \pi } ( s )$ . It is convenient here to number time steps in a way that increases across episode boundaries. That is, if the first episode of the batch ends in a terminal state at time 100, then the next episode begins at time $t = 1 0 1$ . This enables us to use time-step numbers to refer to particular steps in particular episodes. In particular, we can define the set of all time steps in which state s is visited, denoted ${ \mathfrak { T } } ( s )$ . This is for an every-visit method; for a first-visit method, ${ \mathfrak { T } } ( s )$ would only include time steps that were first visits to s within their episodes. Also, let $T ( t )$ denote the first time of termination following time t, and $G _ { t }$ denote the return after t up through $T ( t )$ . Then $\{ G _ { t } \} _ { t \in \mathbb { T } ( s ) }$ are the returns that pertain to state $s ,$ and $\left\{ \rho _ { t : T ( t ) - 1 } \right\} _ { t \in \mathcal { T } ( s ) }$ are the corresponding importance-sampling ratios. To estimate $v _ { \pi } ( s )$ , we simply scale the returns by the ratios and average the results:

$$
V ( s ) \doteq \frac { \sum _ { t \in \mathcal { I } ( s ) } \rho _ { t : T ( t ) - 1 } G _ { t } } { | \mathcal { I } ( s ) | } .\tag{5.5}
$$