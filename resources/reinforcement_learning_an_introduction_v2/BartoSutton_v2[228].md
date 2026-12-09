where

$$
\mathbf { b } \doteq \mathbb { E } [ R _ { t + 1 } \mathbf { x } _ { t } ] \in \mathbb { R } ^ { d } \quad \operatorname { a n d } \quad \mathbf { A } \doteq \mathbb { E } \Big [ \mathbf { x } _ { t } \big ( \mathbf { x } _ { t } - \gamma \mathbf { x } _ { t + 1 } \big ) ^ { \top } \Big ] \in \mathbb { R } ^ { d } \times \mathbb { R } ^ { d }\tag{9.11}
$$

From (9.10) it is clear that, if the system converges, it must converge to the weight vector $\mathbf { w } _ { \mathrm { T D } }$ at which

$$
\begin{aligned} { \mathbf { b } - \mathbf { A } \mathbf { w } _ { \operatorname { T D } } } & { { } = \mathbf { 0 } } \\ { \Rightarrow \qquad \qquad \quad \mathbf { b } } & { { } = \mathbf { A } \mathbf { w } _ { \operatorname { T D } } } \\ { \Rightarrow \qquad \quad \mathbf { w } _ { \operatorname { T D } } } & { { } \doteq \mathbf { A } ^ { - 1 } \mathbf { b } . } \\ \end{aligned}\tag{9.12}
$$

This quantity is called the TD fixed point. In fact linear semi-gradient TD(0) converges to this point. Some of the theory proving its convergence, and the existence of the inverse above, is given in the box.

## Proof of Convergence of Linear TD(0)

What properties assure convergence of the linear TD(0) algorithm (9.9)? Some insight can be gained by rewriting (9.10) as

$$
\mathbb { E } [ \mathbf { w } _ { t + 1 } | \mathbf { w } _ { t } ] = ( \mathbf { I } - \alpha \mathbf { A } ) \mathbf { w } _ { t } + \alpha \mathbf { b } .\tag{9.13}
$$

Note that the matrix A multiplies the weight vector $\mathbf { w } _ { t }$ and not b; only A is important to convergence. To develop intuition, consider the special case in which A is a diagonal matrix. If any of the diagonal elements are negative, then the corresponding diagonal element of $\mathbf { I } \mathrm { ~ - ~ } \alpha \mathbf { A }$ will be greater than one, and the corresponding component of $\mathbf { w } _ { t }$ will be amplified, which will lead to divergence if continued. On the other hand, if the diagonal elements of A are all positive, then ↵ can be chosen smaller than one over the largest of them, such that $\mathbf { I } - \alpha \mathbf { A }$ is diagonal with all diagonal elements between 0 and 1. In this case the first term of the update tends to shrink $\mathbf { w } _ { t } ,$ and stability is assured. In general, $\mathbf { w } _ { t }$ will be reduced toward zero whenever A is positive definite, meaning $y ^ { \top } \mathbf { A } y > 0$ for any real vector $y \neq 0$ . Positive definiteness also ensures that the inverse $\mathbf { A } ^ { - 1 }$ exists.

For linear TD(0), in the continuing case with $\gamma < 1$ the A matrix (9.11) can be written

$$
\begin{aligned} { \mathbf { A } } & { { } = \sum _ { s } \mu ( s ) \sum _ { a } \pi ( a | s ) \sum _ { r , s ^ { \prime } } p ( r , s ^ { \prime } \thinspace \vert \thinspace s , a ) \mathbf { x } ( s ) \big ( \mathbf { x } ( s ) - \gamma \mathbf { x } ( s ^ { \prime } ) \big ) ^ { \top } } \\ { } & { { } = \sum _ { s } \mu ( s ) \sum _ { s ^ { \prime } } p ( s ^ { \prime } \thinspace \vert \thinspace s ) \mathbf { x } ( s ) \big ( \mathbf { x } ( s ) - \gamma \mathbf { x } ( s ^ { \prime } ) \big ) ^ { \top } } \\ { } & { { } = \sum _ { s } \mu ( s ) \mathbf { x } ( s ) \bigg ( \mathbf { x } ( s ) - \gamma \sum _ { s ^ { \prime } } p ( s ^ { \prime } \thinspace \vert \thinspace s ) \mathbf { x } ( s ^ { \prime } ) \bigg ) ^ { \top } } \\ { } & { { } = \mathbf { X } ^ { \top } \mathbf { D } ( \mathbf { I } - \gamma \mathbf { P } ) \mathbf { X } , } \\ \end{aligned}
$$

where $\mu ( s )$ is the stationary distribution under ⇡, $p ( s ^ { \prime } | s )$ is the probability of