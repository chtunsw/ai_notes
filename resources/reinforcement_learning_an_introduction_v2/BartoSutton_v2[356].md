Naturally, in the continuing case, we define values, $v _ { \pi } ( s ) \doteq \mathbb { E } _ { \pi } [ G _ { t } | S _ { t }   =   s ]$ and $q _ { \pi } ( s , a ) \doteq$ $\mathbb { E } _ { \pi } [ G _ { t } | S _ { t }   =   s , A _ { t }   =   a ]$ , with respect to the di↵erential return:

$$
G _ { t } ~ \doteq ~ R _ { t + 1 } - r ( \pi ) ~ + ~ R _ { t + 2 } - r ( \pi ) ~ + ~ R _ { t + 3 } - r ( \pi ) ~ + ~ \cdots .\tag{13.17}
$$

With these alternate definitions, the policy gradient theorem as given for the episodic case (13.5) remains true for the continuing case. A proof is given in the box on the next page. The forward and backward view equations also remain the same.

Proof of the Policy Gradient Theorem (continuing case)

The proof of the policy gradient theorem for the continuing case begins similarly to the episodic case. Again we leave it implicit in all cases that $\pi$ is a function of ✓ and that the gradients are with respect to $\theta .$ Recall that in the continuing case $J ( \pmb { \theta } ) = r ( \pi )$ (13.15) and that $v _ { \pi }$ and $q _ { \pi }$ denote values with respect to the di↵erential return (13.17). The gradient of the state-value function can be written, for any $s \in \mathcal { S }$ , as

$$
\begin{aligned} { \nabla v _ { \pi } ( s ) } & { { } = \nabla \left[ \sum _ { a } \pi ( a | s ) q _ { \pi } ( s , a ) \right] , \quad \operatorname { f o r ~ a l l } \: s \in \mathfrak { S } \quad \operatorname { ( E x e r c i s e ~ 3 . 1 8 ) } } \\ { } & { { } = \sum _ { a } \Big [ \nabla \pi ( a | s ) q _ { \pi } ( s , a ) + \pi ( a | s ) \nabla q _ { \pi } ( s , a ) \Big ] \quad \  { ( p r o d u c t ~ r u l e ~ o f ~ c a c l u u s ) } } \\ { } & { { } = \sum _ { a } \Big [ \nabla \pi ( a | s ) q _ { \pi } ( s , a ) + \pi ( a | s ) \nabla \sum _ { s ^ { \prime } , r } p ( s ^ { \prime } , r \thinspace \vert \thinspace s , a ) \big ( r - r ( \theta ) + v _ { \pi } ( s ^ { \prime } ) \big ) \Big ] } \\ { } & { { } = \sum _ { a } \Big [ \nabla \pi ( a | s ) q _ { \pi } ( s , a ) + \pi ( a | s ) \big [ - \nabla r ( \theta ) + \sum _ { s ^ { \prime } } p ( s ^ { \prime } \thinspace \vert \thinspace s , a ) \nabla v _ { \pi } ( s ^ { \prime } ) \big ] \Big ] . } \\ \end{aligned}
$$

After re-arranging terms, we obtain

$$
\nabla r ( \mathbf { \theta } ) = \sum _ { a } \Bigl [ \nabla \pi ( a | s ) q _ { \pi } ( s , a ) + \pi ( a | s ) \sum _ { s ^ { \prime } } p ( s ^ { \prime } | s , a ) \nabla v _ { \pi } ( s ^ { \prime } ) \Bigr ] - \nabla v _ { \pi } ( s ) .
$$

Notice that the left-hand side can be written $\nabla J ( \pmb { \theta } )$ and that it does not depend on s. Thus the right-hand side does not depend on s either, and we can safely sum it over all $s \in \mathbb { S }$ , weighted by $\mu ( s )$ , without changing it (because $\textstyle \sum _ { s } \mu ( s ) = 1 )$

$$
\begin{aligned} { \nabla J ( \mathbf { \theta } ) } & { { } = \sum _ { s } \mu ( s ) \left( \sum _ { a } \Bigl [ \nabla \pi ( a | s ) q _ { \pi } ( s , a ) + \pi ( a | s ) \sum _ { s ^ { \prime } } p ( s ^ { \prime } | s , a ) \nabla v _ { \pi } ( s ^ { \prime } ) \Bigr ] - \nabla v _ { \pi } ( s ) \right) } \\ { } & { { } = \sum _ { s } \mu ( s ) \sum _ { a } \nabla \pi ( a | s ) q _ { \pi } ( s , a ) } \\ { } & { { } \qquad + \sum _ { s } \mu ( s ) \sum _ { a } \pi ( a | s ) \sum _ { s ^ { \prime } } p ( s ^ { \prime } | s , a ) \nabla v _ { \pi } ( s ^ { \prime } ) - \sum _ { s } \mu ( s ) \nabla v _ { \pi } ( s ) } \\ \end{aligned}
$$