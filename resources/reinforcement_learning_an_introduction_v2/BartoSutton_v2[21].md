| $\delta _ { t }$ $\delta _ { t } ^ { s } , \delta _ { t } ^ { a }$ | temporal-difference (TD) error at t (a random variable) (Section 6.1) state- and action-specific forms of the TD error (Section 12.9) |
| --- | --- |
| $n$ | in n-step methods, n is the number of steps of bootstrapping |
| $d$ | dimensionality—the number of components of $\mathbf { w }$ |
| $d ^ { \prime }$ | $\theta$ alternate dimensionality—the number of components of |
| $\mathbf { w } , \mathbf { w } _ { t }$ | d-vector of weights underlying an approximate value function |
| $w _ { i } , w _ { t , i }$ | ith component of learnable weight vector |
| $\hat { v } ( s , \mathbf { w } )$ | approximate value of state s given weight vector w |
| $v _ { \mathbf { w } } ( s )$ | $\hat { v } ( s , \mathbf { w } )$ alternate notation for |
| $\hat { q } ( s , a , \mathbf { w } )$ | $s , a$ approximate value of state-action pair given weight vector w |
| $\nabla \hat { v } ( s , \mathbf { w } )$ | $\hat { v } ( s , \mathbf { w } )$ column vector of partial derivatives of with respect to w |
| $\nabla \hat { q } ( s , a , \mathbf { w } )$ | $\hat { q } ( s , a , \mathbf { w } )$ column vector of partial derivatives of with respect to w |
| $\mathbf { x } ( s )$ | vector of features visible when in state s |
| $\mathbf { x } ( s , a )$ | vector of features visible when in state s taking action a |
| $x _ { i } ( s ) , x _ { i } ( s , a )$ | $\mathbf { x } ( s )$ $\mathbf { x } ( s , a )$ ith component of vector or |
| $\mathbf { x } _ { t }$ | $\mathbf { x } ( S _ { t } )$ $\mathbf { x } ( S _ { t } , A _ { t } )$ shorthand for or |
| $\mathbf { w } ^ { \top } \mathbf { x }$ | $\begin{array} { r } { \mathbf { w } ^ { \top } \mathbf { x } \doteq \sum _ { i } w _ { i } x _ { i } ; \mathrm { e . g . , } \; \hat { v } ( s \mathbf { , } \mathbf { w } ) \doteq \mathbf { w } ^ { \top } \mathbf { x } ( s ) } \end{array}$ inner product of vectors, |
| $\mathbf { v } , \mathbf { v } _ { t }$ | secondary d-vector of weights, used to learn w (Chapter 11) |
| $\mathbf { z } _ { t }$ | d-vector of eligibility traces at time t (Chapter 12) |
| $\theta , \theta _ { t }$ | parameter vector of target policy (Chapter 13) |
| $\pi ( a \| s , \pmb { \theta } )$ | probability of taking action a in state s given parameter vector θ |
| $\pi _ { \theta }$ | policy corresponding to parameter θ |
| $\nabla \pi ( a \| s , \pmb { \theta } )$ | $\pi ( a \| s , \pmb { \theta } )$ column vector of partial derivatives of with respect to |
| $J ( \pmb { \theta } )$ | performance measure for the policy $\pi _ { \theta }$ |
| $\nabla J ( \pmb { \theta } )$ | $J ( \pmb { \theta } )$ with respect to column vector of partial derivatives of |
| $h ( s , a , \pmb { \theta } )$ | $\theta$ preference for selecting action a in state s based on |
|  |  |
| $b ( a \| s )$ $b ( s )$ | behavior policy used to select actions while learning about target policy $b : \mathcal { S } \mapsto \mathbb { R }$ a baseline function for policy-gradient methods |
| $b$ | branching factor for an MDP or search tree |
| $\rho _ { t : h }$ | importance sampling ratio for time t through time h (Section 5.5) |
| $\rho _ { t }$ | $\rho _ { t } \doteq \rho _ { t : t }$ importance sampling ratio for time t alone, |
| $r ( \pi )$ | average reward (reward rate) for policy (Section 10.3) $\pi$ |
| $\bar { R } _ { t }$ | $r ( \pi )$ estimate of at time t |
|  |  |
| $\mu ( s )$ | on-policy distribution over states (Section 9.2) $\mu ( s )$ $s \in \mathbb { S }$ \|S\|-vector of the for all |
| $\mu$ |  |
| $\\\| v \\\| _ { \mu } ^ { 2 }$ | $\begin{array} { r } { \left\\\| v \right\\\| _ { \mu } ^ { 2 } \doteq \sum _ { s \in \mathcal { S } } \mu ( s ) v ( s ) ^ { 2 } } \end{array}$ µ-weighted squared norm of value function i.e., $v ,$ |
| $\eta ( s )$ | expected number of visits to state s per episode (page 199) |
| $\Pi$ | projection operator for value functions (page 268) |
| $B _ { \pi }$ | Bellman operator for value functions (Section 11.4) |