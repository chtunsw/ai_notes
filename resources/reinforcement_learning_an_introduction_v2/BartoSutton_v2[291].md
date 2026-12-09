defined by

$$
( B _ { \pi } v ) ( s ) \doteq \sum _ { a } \pi ( a | s ) \sum _ { s ^ { \prime } , r } p ( s ^ { \prime } , r \lfloor s , a ) \left[ r + \gamma v ( s ^ { \prime } ) \right] ,\tag{11.20}
$$

for all $s \in \mathbb { S }$ and $v : \mathcal { S } \rightarrow \mathbb { R }$ . The Bellman error vector for v can be written $\bar { \delta } _ { \mathbf { w } } = B _ { \pi } v _ { \mathbf { w } }   -   v _ { \mathbf { w } }$ If the Bellman operator is applied to a value function in the representable subspace, then, in general, it will produce a new value function that is outside the subspace, as suggested in the figure. In dynamic programming (without function approximation), this operator is applied repeatedly to the points outside the representable space, as suggested by the gray arrows in the top of Figure 11.3. Eventually that process converges to the true value function $v _ { \pi }$ , the only fixed point for the Bellman operator, the only value function for which

$$
v _ { \pi } = B _ { \pi } v _ { \pi } ,\tag{11.21}
$$

which is just another way of writing the Bellman equation for $\pi$ (11.13).

With function approximation, however, the intermediate value functions lying outside the subspace cannot be represented. The gray arrows in the upper part of Figure 11.3 cannot be followed because after the first update (dark line) the value function must be projected back into something representable. The next iteration then begins within the subspace; the value function is again taken outside of the subspace by the Bellman operator and then mapped back by the projection operator, as suggested by the lower gray arrow and line. Following these arrows is a DP-like process with approximation.

In this case we are interested in the projection of the Bellman error vector back into the representable space. This is the projected Bellman error vector $\Pi \bar { \delta } _ { v _ { \mathbf { w } } }$ , shown in Figure 11.3 as PBE. The size of this vector, in the norm, is another measure of error in the approximate value function. For any appro<u>xima</u>te value function $v ,$ we define the Mean Square Projected Bellman Error, denoted PBE, as

$$
\overline { { \mathrm { P B E } } } ( \mathbf { w } ) = \left\| \Pi \bar { \delta } _ { \mathbf { w } } \right\| _ { \mu } ^ { 2 } .\tag{11.22}
$$

With linear function approximat<u>ion t</u>here always exists an approximate value function (within the subspace) with zero PBE; this is the TD fixed point, <sup>w</sup>TD, introduced in Section 9.4. As we have seen, this point is not always stable under semi-gradient TD methods and o↵-policy training. As shown in the figure, this value function is generally di↵erent from those minimizing VE or BE. Methods that are guaranteed to converge to it are discussed in Sections 11.7 and 11.8.

## 11.5 Gradient Descent in the Bellman Error

Armed with a better understanding of value function approximation and its various objectives, we return now to the challenge of stability in o↵-policy learning. We would like to apply the approach of stochastic gradient descent (SGD, Section 9.3), in which updates are made that in expectation are equal to the negative gradient of an objective