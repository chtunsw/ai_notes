## 11.7 Gradient-TD Methods

We now consider SGD methods for minimizing the PBE. As true SGD methods, these Gradient-TD methods have robust convergence properties even under o↵-policy training and nonlinear function approximation. Remember that <u>in th</u>e linear case there is always an exact solution, the TD fixed point $\mathbf { w } _ { \mathrm { T D } }$ , at which the PBE is zero. This solution could be found by least-squares methods (Section 9.8), but only by methods of quadratic $O ( d ^ { 2 } )$ complexity in the number of parameters. We seek instead an SGD method, which should be $O ( d )$ and have robust convergence properties. Gradient-TD methods come close to achieving these goals, at the cost of a rough doubling of computational complexity.

To derive an SGD method for the PBE (assuming linear function approximation) we begin by expanding and rewriting the objective (11.22) in matrix terms:

$$
\begin{aligned} { \overline { { \operatorname { P B E } } } ( \mathbf { w } ) } & { { } = \left\| { \Pi \bar { \delta } _ { \mathbf { w } } } \right\| _ { \mu } ^ { 2 } } \\ { } & { { } = ( { \Pi \bar { \delta } _ { \mathbf { w } } } ) ^ { \top } \mathbf { D } { \Pi } \bar { \delta } _ { \mathbf { w } } } \\ { } & { { } = \bar { \delta } _ { \mathbf { w } } ^ { \top } { \Pi } ^ { \top } \mathbf { D } { \Pi } \bar { \delta } _ { \mathbf { w } } } \\ { } & { { } = \bar { \delta } _ { \mathbf { w } } ^ { \top } \mathbf { D } \mathbf { X } \big ( \mathbf { X } ^ { \top } \mathbf { D } \mathbf { X } \big ) ^ { - 1 } \mathbf { X } ^ { \top } \mathbf { D } \bar { \delta } _ { \mathbf { w } } } \\ \end{aligned}\tag{from (11.15)}
$$

(11.25)

$$
\begin{aligned} { } & { { } { ~ ( \operatorname { u s i n g } ~ ( 1 1 . 1 4 ) ~ a n d ~ t h e ~ i d e n t i t y ~ } \Pi ^ { \top } \mathbf { D } \Pi = \mathbf { D } \mathbf { X } \left( \mathbf { X } ^ { \top } \mathbf { D } \mathbf { X } \right) ^ { - 1 } \mathbf { X } ^ { \top } \mathbf { D } ) } \\ { } & { { } \quad = \big ( \mathbf { X } ^ { \top } \mathbf { D } \bar { \delta } _ { \mathbf { w } } \big ) ^ { \top } \big ( \mathbf { X } ^ { \top } \mathbf { D } \mathbf { X } \big ) ^ { - 1 } \big ( \mathbf { X } ^ { \top } \mathbf { D } \bar { \delta } _ { \mathbf { w } } \big ) . } \\ \end{aligned}\tag{11.26}
$$

The gradient with respect to w is

$$
\nabla \overline { { \operatorname { P B E } } } ( \mathbf { w } ) = 2 \nabla \big [ \mathbf { X } ^ { \top } \mathbf { D } \bar { { \delta } } _ { \mathbf { w } } \big ] ^ { \top } \left( \mathbf { X } ^ { \top } \mathbf { D } \mathbf { X } \right) ^ { - 1 } \big ( \mathbf { X } ^ { \top } \mathbf { D } \bar { { \delta } } _ { \mathbf { w } } \big ) .
$$

To turn this into an SGD method, we have to sample something on every time step that has this quantity as its expected value. Let us take $\mu$ to be the distribution of states visited under the behavior policy. All three of the factors above can then be written in terms of expectations under this distribution. For example, the last factor can be written

$$
\mathbf { X } ^ { \top } \mathbf { D } \bar { \delta } _ { \mathbf { w } } = \sum _ { s } \mu ( s ) \mathbf { x } ( s ) \bar { \delta } _ { \mathbf { w } } ( s ) = \mathbb { E } [ \rho _ { t } \delta _ { t } \mathbf { x } _ { t } ] \thinspace ,
$$

which is just the expectation of the semi-gradient TD(0) update (11.2). The first factor is the transpose of the gradient of this update:

$$
\begin{aligned} { \nabla \mathbb { E } [ \rho _ { t } \delta _ { t } \mathbf { x } _ { t } ] ^ { \top } } & { { } = \mathbb { E } \big [ \rho _ { t } \nabla \delta _ { t } ^ { \top } \mathbf { x } _ { t } ^ { \top } \big ] } \\ { } & { { } = \mathbb { E } \big [ \rho _ { t } \nabla ( R _ { t + 1 } + \gamma \mathbf { w } ^ { \top } \mathbf { x } _ { t + 1 } - \mathbf { w } ^ { \top } \mathbf { x } _ { t } ) ^ { \top } \mathbf { x } _ { t } ^ { \top } \big ] } \\ { } & { { } = \mathbb { E } \big [ \rho _ { t } ( \gamma \mathbf { x } _ { t + 1 } - \mathbf { x } _ { t } ) \mathbf { x } _ { t } ^ { \top } \big ] \: . } \\ \end{aligned}\tag{using episodic δt}
$$

$$
\delta _ { t } )
$$

Finally, the middle factor is the inverse of the expected outer-product matrix of the feature vectors:

$$
\mathbf { X } ^ { \top } \mathbf { D } \mathbf { X } = \sum _ { s } \mu ( s ) \mathbf { x } _ { s } \mathbf { x } _ { s } ^ { \top } = \mathbb { E } \big [ \mathbf { x } _ { t } \mathbf { x } _ { t } ^ { \top } \big ] \: .
$$