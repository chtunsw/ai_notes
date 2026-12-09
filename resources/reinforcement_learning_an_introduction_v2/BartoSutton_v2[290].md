## The projection matrix

For a linear function approximator, the projection operation is linear, which implies that it can be represented as an $| \mathfrak { S } | \times | \mathfrak { S } |$ matrix:

$$
{ \Pi } \doteq \mathbf { X } \left( \mathbf { X } ^ { \top } \mathbf { D } \mathbf { X } \right) ^ { - 1 } \mathbf { X } ^ { \top } \mathbf { D } ,\tag{11.14}
$$

where, as in Section 9.4, D denotes the $| \mathfrak { S } | \times | \mathfrak { S } |$ diagonal matrix with the $\mu ( s )$ on the diagonal, and X denotes the $| \mathbb { S } | \times d$ matrix whose rows are the feature vectors $\mathbf { x } ( s ) ^ { \top }$ , one for each state s. If the inverse in (11.14) does not exist, then the pseudoinverse is substituted. Using these matrices, the squared norm of a vector can be written

$$
\left\| \boldsymbol { v } \right\| _ { \mu } ^ { 2 } = \boldsymbol { v } ^ { \top } \mathbf { D } \boldsymbol { v } ,\tag{11.15}
$$

and the approximate linear value function can be written

$$
v _ { \mathbf { w } } = \mathbf { X } \mathbf { w } .\tag{11.16}
$$

The true value function $v _ { \pi }$ is the only value function that solves (11.13) exactly. If an approximate value function $v _ { \mathbf { w } }$ were substituted for $v _ { \pi }$ , the di↵erence between the right and left sides of the modified equation could be used as a measure of how far o↵ $v _ { \mathbf { W } }$ is from $v _ { \pi }$ . We call this the Bellman error at state s:

$$
\begin{aligned} { \bar { \delta } _ { \mathbf { w } } ( s ) } & { { } \doteq \left( \sum _ { a } \pi ( a | s ) \sum _ { s ^ { \prime } , r } p ( s ^ { \prime } , r \thinspace | \thinspace s , a ) \left[ r + \gamma v _ { \mathbf { w } } ( s ^ { \prime } ) \right] \right) - v _ { \mathbf { w } } ( s ) } \\ { } & { { } = \mathbb { E } _ { \pi } \big [ R _ { t + 1 } + \gamma v _ { \mathbf { w } } ( S _ { t + 1 } ) - v _ { \mathbf { w } } ( S _ { t } ) \big | S _ { t } = s , A _ { t } \sim \pi \big ] \: , } \\ \end{aligned}\tag{11.17}
$$

(11.18)

which shows clearly the relationship of the Bellman error to the TD error (11.3). The Bellman error is the expectation of the TD error.

The vector of all the Bellman errors, at all states, $\bar { \delta } _ { \mathbf { w } } \in \mathbb { R } ^ { | \mathcal { S } | }$ , is called the Bellman error vector (shown as BE in Figure 11.3). The overall size of this vector, in the norm, is an overall measure of the error in the value function, called the Mean Squared Bellman Error :

$$
\overline { { \mathrm { B E } } } ( \mathbf { w } ) = \left\| \bar { \delta } _ { \mathbf { w } } \right\| _ { \mu } ^ { 2 } .\tag{11.19}
$$

It is not possible in general to reduce the $\overline { { \mathrm { B E } } }$ to zero (at which point $v _ { \mathbf { w } } = v _ { \pi } )$ , but for linear function approximation there is a unique value of w for which the BE is minimized. This point in the representable-function subspace (labeled min BE in Figure 11.3) is di↵erent in general from that which minimizes the VE (shown as $\Pi v _ { \pi } )$ . Methods that seek to minimize the BE are discussed in the next two sections.

The Bellman error vector is shown in Figure 11.3 as the result of applying the Bellman operator $B _ { \pi } : \mathbb { R } ^ { | \mathfrak { S } | } \to \mathbb { R } ^ { | \mathfrak { S } | }$ to the approximate value function. The Bellman operator is