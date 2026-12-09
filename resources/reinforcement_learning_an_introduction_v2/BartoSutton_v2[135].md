variance infinite. Let us now consider an idea for avoiding this large extraneous variance.

The essence of the idea is to think of discounting as determining a probability of termination or, equivalently, a degree of partial termination. For any $\gamma \in [ 0 , 1 )$ , we can think of the return $G _ { 0 }$ as partly terminating in one step, to the degree $1 - \gamma$ , producing a return of just the first reward, $R _ { 1 }$ , and as partly terminating after two steps, to the degree $( 1 - \gamma ) \gamma$ , producing a return of $R _ { 1 } + R _ { 2 }$ , and so on. The latter degree corresponds to terminating on the second step, $1 - \gamma$ , and not having already terminated on the first step, $\gamma$ . The degree of termination on the third step is thus $( 1 - \gamma ) \gamma ^ { 2 }$ , with the $\gamma ^ { 2 }$ reflecting that termination did not occur on either of the first two steps. The partial returns here are called flat partial returns:

$$
\bar { G } _ { t : h } \doteq R _ { t + 1 } + R _ { t + 2 } + \cdots + R _ { h } , \qquad 0 \leq t < h \leq T ,
$$

where $`` \mathrm{flat^{\prime\prime}}$ denotes the absence of discounting, and $`` \mathrm { p a r t i a l  } ''$ denotes that these returns do not extend all the way to termination but instead stop at h, called the horizon (and T is the time of termination of the episode). The conventional full return $G _ { t }$ can be viewed as a sum of flat partial returns as suggested above as follows:

$$
\begin{aligned} { G _ { t } } & { { } \doteq R _ { t + 1 } + \gamma R _ { t + 2 } + \gamma ^ { 2 } R _ { t + 3 } + \cdots + \gamma ^ { T - t - 1 } R _ { T } } \\ { } & { { } = ( 1 - \gamma ) R _ { t + 1 } } \\ { } & { { } \quad + ( 1 - \gamma ) \gamma \left( R _ { t + 1 } + R _ { t + 2 } \right) } \\ { } & { { } \quad + ( 1 - \gamma ) \gamma ^ { 2 } \left( R _ { t + 1 } + R _ { t + 2 } + R _ { t + 3 } \right) } \\ { } & { { } \quad \vdots } \\ { } & { { } \quad + ( 1 - \gamma ) \gamma ^ { T - t - 2 } \left( R _ { t + 1 } + R _ { t + 2 } + \cdots + R _ { T - 1 } \right) } \\ { } & { { } \quad + \gamma ^ { T - t - 1 } \left( R _ { t + 1 } + R _ { t + 2 } + \cdots + R _ { T } \right) } \\ { } & { { } = ( 1 - \gamma ) { \sum _ { h = t + 1 } ^ { T - 1 } } \gamma ^ { h - t - 1 } \bar { G } _ { t : h } + \gamma ^ { T - t - 1 } \bar { G } _ { t : T } . } \\ \end{aligned}
$$

Now we need to scale the flat partial returns by an importance sampling ratio that is similarly truncated. As $\bar { G } _ { t : h }$ only involves rewards up to a horizon $h ,$ we only need the ratio of the probabilities up to h. We define an ordinary importance-sampling estimator, analogous to (5.5), as

$$
V ( s ) \doteq \frac { \sum _ { t \in \mathcal { T } ( s ) } \left( ( 1 - \gamma ) \sum _ { h = t + 1 } ^ { T ( t ) - 1 } \gamma ^ { h - t - 1 } \rho _ { t : h - 1 } \bar { G } _ { t : h } + \gamma ^ { T ( t ) - t - 1 } \rho _ { t : T ( t ) - 1 } \bar { G } _ { t : T ( t ) } \right) } { | \mathcal { T } ( s ) | } ,\tag{5.9}
$$

and a weighted importance-sampling estimator, analogous to (5.6), as

$$
V ( s ) \doteq \frac { \sum _ { t \in \mathcal { T } ( s ) } \Bigl ( ( 1 - \gamma ) \sum _ { h = t + 1 } ^ { T ( t ) - 1 } \gamma ^ { h - t - 1 } \rho _ { t : h - 1 } \bar { G } _ { t : h } + \gamma ^ { T ( t ) - t - 1 } \rho _ { t : T ( t ) - 1 } \bar { G } _ { t : T ( t ) } \Bigr ) } { \sum _ { t \in \mathcal { T } ( s ) } \left( ( 1 - \gamma ) \sum _ { h = t + 1 } ^ { T ( t ) - 1 } \gamma ^ { h - t - 1 } \rho _ { t : h - 1 } + \gamma ^ { T ( t ) - t - 1 } \rho _ { t : T ( t ) - 1 } \right) } .\tag{5.10}
$$

We call these two estimators discounting-aware importance sampling estimators. They take into account the discount rate but have no effect (are the same as the off-policy estimators from Section 5.5) if $\gamma = 1$