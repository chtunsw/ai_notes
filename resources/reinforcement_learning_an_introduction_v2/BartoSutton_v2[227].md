the inner product between w and $\mathbf { x } ( s )$ :

$$
\hat { v } ( s \mathbf { , } \mathbf { w } ) \doteq \mathbf { w } ^ { \top } \mathbf { x } ( s ) \doteq \sum _ { i = 1 } ^ { d } w _ { i } x _ { i } ( s ) .\tag{9.8}
$$

In this case the approximate value function is said to be linear in the weights, or simply linear.

The vector $\mathbf { x } ( s )$ is called a feature vector representing state s. Each component $x _ { i } ( s )$ of $\mathbf { x } ( s )$ is the value of a function $x _ { i } : \mathcal { S } \rightarrow \mathbb { R }$ . We think of a feature as the entirety of one of these functions, and we call its value for a state s a feature $o f   s .$ . For linear methods, features are basis functions because they form a linear basis for the set of approximate functions. Constructing d-dimensional feature vectors to represent states is the same as selecting a set of d basis functions. Features may be defined in many di↵erent ways; we cover a few possibilities in the next sections.

It is natural to use SGD updates with linear function approximation. The gradient of the approximate value function with respect to w in this case is

$$
\nabla \hat { v } ( s \mathbf { , } \mathbf { w } ) = \mathbf { x } ( s ) .
$$

Thus, in the linear case the general SGD update (9.7) reduces to a particularly simple form:

$$
\mathbf { w } _ { t + 1 } \doteq \mathbf { w } _ { t } + \alpha \Big [ U _ { t } - \hat { v } ( S _ { t } \mathbf { , } \mathbf { w } _ { t } ) \Big ] \mathbf { x } ( S _ { t } ) .
$$

Because it is so simple, the linear SGD case is one of the most favorable for mathematical analysis. Almost all useful convergence results for learning systems of all kinds are for linear (or simpler) function approximation methods.

In particular, in the linear case there is only one optimum (or, in degenerate cases, one set of equally good optima), and thus any method that is guaranteed to converge to or near a local optimum is automatically guaranteed to converge to or near the global optimum. For example, the gradient Monte Carlo algorithm presented in the previous section converges to the global optimum of the VE under linear function approximation if ↵ is reduced over time according to the usual conditions.

The semi-gradient TD(0) algorithm presented in the previous section also converges under linear function approximation, but this does not follow from general results on SGD; a separate theorem is necessary. The weight vector converged to is also not the global optimum, but rather a point near the local optimum. It is useful to consider this important case in more detail, specifically for the continuing case. The update at each time t is

$$
\begin{aligned} { \mathbf { w } _ { t + 1 } } & { { } \doteq \mathbf { w } _ { t } + \alpha \Big ( R _ { t + 1 } + \gamma \mathbf { w } _ { t } ^ { \top } \mathbf { x } _ { t + 1 } - \mathbf { w } _ { t } ^ { \top } \mathbf { x } _ { t } \Big ) \mathbf { x } _ { t } } \\ { } & { { } = \mathbf { w } _ { t } + \alpha \Big ( R _ { t + 1 } \mathbf { x } _ { t } - \mathbf { x } _ { t } \big ( \mathbf { x } _ { t } - \gamma \mathbf { x } _ { t + 1 } \big ) ^ { \top } \mathbf { w } _ { t } \Big ) , } \\ \end{aligned}\tag{9.9}
$$

where here we have used the notational shorthand $\mathbf { x } _ { t } = \mathbf { x } ( S _ { t } )$ . Once the system has reached steady state, for any given $\mathbf { w } _ { t } ,$ the expected next weight vector can be written

$$
\mathbb { E } [ \mathbf { w } _ { t + 1 } | \mathbf { w } _ { t } ] = \mathbf { w } _ { t } + \alpha ( \mathbf { b } - \mathbf { A } \mathbf { w } _ { t } ) ,\tag{9.10}
$$