## 5.9 \*Per-decision Importance Sampling

There is one more way in which the structure of the return as a sum of rewards can be taken into account in o↵-policy importance sampling, a way that may be able to reduce variance even in the absence of discounting (that is, even if $\gamma = 1 )$ . In the o↵-policy estimators (5.5) and (5.6), each term of the sum in the numerator is itself a sum:

$$
\begin{aligned} { \rho _ { t : T - 1 } G _ { t } } & { { } = \rho _ { t : T - 1 } \left( R _ { t + 1 } + \gamma R _ { t + 2 } + \cdots + \gamma ^ { T - t - 1 } R _ { T } \right) } \\ { } & { { } = \rho _ { t : T - 1 } R _ { t + 1 } + \gamma \rho _ { t : T - 1 } R _ { t + 2 } + \cdots + \gamma ^ { T - t - 1 } \rho _ { t : T - 1 } R _ { T } . } \\ \end{aligned}\tag{5.11}
$$

The o↵-policy estimators rely on the expected values of these terms, which can be written in a simpler way. Note that each sub-term of (5.11) is a product of a random reward and a random importance-sampling ratio. For example, the first sub-term can be written, using (5.3), as

$$
\rho _ { t : T - 1 } R _ { t + 1 } = \frac { \pi ( A _ { t } | S _ { t } ) } { b ( A _ { t } | S _ { t } ) } \frac { \pi ( A _ { t + 1 } | S _ { t + 1 } ) } { b ( A _ { t + 1 } | S _ { t + 1 } ) } \frac { \pi ( A _ { t + 2 } | S _ { t + 2 } ) } { b ( A _ { t + 2 } | S _ { t + 2 } ) } \cdots \frac { \pi ( A _ { T - 1 } | S _ { T - 1 } ) } { b ( A _ { T - 1 } | S _ { T - 1 } ) } R _ { t + 1 } .\tag{5.12}
$$

Of all these factors, one might suspect that only the first and the last (the reward) are related; all the others are for events that occurred after the reward. Moreover, the expected value of all these other factors is one:

$$
\mathbb { E } \bigg [ \frac { \pi ( A _ { k } | S _ { k } ) } { b ( A _ { k } | S _ { k } ) } \bigg ] \doteq \sum _ { a } b ( a | S _ { k } ) \frac { \pi ( a | S _ { k } ) } { b ( a | S _ { k } ) } = \sum _ { a } \pi ( a | S _ { k } ) = 1 .\tag{5.13}
$$

With a few more steps, one can show that, as suspected, all of these other factors have no e↵ect in expectation, in other words, that

$$
\mathbb { E } [ \rho _ { t : T - 1 } R _ { t + 1 } ] = \mathbb { E } [ \rho _ { t : t } R _ { t + 1 } ] \thinspace .\tag{5.14}
$$

If we repeat this process for the kth sub-term of (5.11), we get

$$
\mathbb { E } [ \rho _ { t : T - 1 } R _ { t + k } ] = \mathbb { E } [ \rho _ { t : t + k - 1 } R _ { t + k } ] \thinspace .
$$

It follows then that the expectation of our original term (5.11) can be written

$$
\mathbb { E } [ \rho _ { t : T - 1 } G _ { t } ] = \mathbb { E } \Big [ \tilde { G } _ { t } \Big ] \: ,
$$

where

$$
\begin{aligned} { \tilde { G } _ { t } = \rho _ { t : t } R _ { t + 1 } + \gamma \rho _ { t : t + 1 } R _ { t + 2 } + \gamma ^ { 2 } \rho _ { t : t + 2 } R _ { t + 3 } + \cdots + \gamma ^ { T - t - 1 } \rho _ { t : T - 1 } R _ { T } . } \\ \end{aligned}
$$

We call this idea per-decision importance sampling. It follows immediately that there is an alternate importance-sampling estimator, with the same unbiased expectation (in the first-visit case) as the ordinary-importance-sampling estimator (5.5), using $\tilde { G } _ { t } ;$

$$
V ( s ) \doteq \frac { \sum _ { t \in \mathbb { T } ( s ) } \tilde { G } _ { t } } { | \mathbb { T } ( s ) | } ,\tag{5.15}
$$