rewards and the average reward:

$$
G _ { t } ~ \doteq ~ R _ { t + 1 } - r ( \pi ) ~ + ~ R _ { t + 2 } - r ( \pi ) ~ + ~ R _ { t + 3 } - r ( \pi ) ~ + ~ \cdots .\tag{10.9}
$$

This is known as the di↵erential return, and the corresponding value functions are known as di↵erential value functions. They are defined in the same way and we will use the same notation for them as we have all along: $v _ { \pi } ( s )   \doteq   \mathbb { E } _ { \pi } [ G _ { t } | S _ { t } = s ]$ and $q _ { \pi } ( s , a )   \doteq$ $\mathbb { E } _ { \pi } [ G _ { t } | S _ { t } = s , A _ { t } = a ]$ (similarly for $v _ { * }$ and $q _ { * } )$ . Di↵erential value functions also have Bellman equations, just slightly di↵erent from those we have seen earlier. We simply remove all $\gamma \mathrm { s }$ and replace all rewards by the di↵erence between the reward and the true average reward:

$$
v _ { \pi } ( s ) = \sum _ { a } \pi ( a | s ) \sum _ { r , s ^ { \prime } } p ( s ^ { \prime } , r \lfloor s , a ) \Big [ r - r ( \pi ) + v _ { \pi } ( s ^ { \prime } ) \Big ] ,
$$

$$
q _ { \pi } ( s , a ) = \sum _ { r , s ^ { \prime } } p ( s ^ { \prime } , r \lfloor s , a ) \Big [ r - r ( \pi ) + \sum _ { a ^ { \prime } } \pi ( a ^ { \prime } | s ^ { \prime } ) q _ { \pi } ( s ^ { \prime } , a ^ { \prime } ) \Big ] ,
$$

$$
v _ { * } ( s ) = \operatorname* { m a x } _ { a } \sum _ { r , s ^ { \prime } } p ( s ^ { \prime } , r \lfloor s , a ) \Big [ r - \operatorname* { m a x } _ { \pi } r ( \pi ) + v _ { * } ( s ^ { \prime } ) \Big ] , \mathrm { ~ a n d ~ }
$$

$$
q _ { * } ( s , a ) = \sum _ { r , s ^ { \prime } } p ( s ^ { \prime } , r \lfloor s , a ) \Big [ r - \operatorname* { m a x } _ { \pi } r ( \pi ) + \operatorname* { m a x } _ { a ^ { \prime } } q _ { * } ( s ^ { \prime } , a ^ { \prime } ) \Big ]
$$

(cf. (3.14), Exercise 3.17, (3.19), and (3.20)).

There is also a di↵erential form of the two TD errors:

$$
\delta _ { t } \doteq R _ { t + 1 } { - } \bar { R } _ { t + 1 } + \hat { v } ( S _ { t + 1 } { , } \mathbf { w } _ { t } ) - \hat { v } ( S _ { t } { , } \mathbf { w } _ { t } ) ,\tag{10.10}
$$

and

$$
\delta _ { t } \doteq R _ { t + 1 } { - } \bar { R } _ { t + 1 } + \hat { q } ( S _ { t + 1 } , A _ { t + 1 } , \mathbf { w } _ { t } ) - \hat { q } ( S _ { t } , A _ { t } , \mathbf { w } _ { t } ) ,\tag{10.11}
$$

where $\bar { R } _ { t }$ is an estimate at time t of the average reward $r ( \pi )$ . With these alternate definitions, most of our algorithms and many theoretical results carry through to the average-reward setting without change.

For example, the average reward version of semi-gradient Sarsa is defined just as in (10.2) except with the di↵erential version of the TD error. That is, by

$$
\mathbf { w } _ { t + 1 } \doteq \mathbf { w } _ { t } + \alpha \delta _ { t } \nabla \hat { q } ( S _ { t } , A _ { t } , \mathbf { w } _ { t } ) ,\tag{10.12}
$$

with $\delta _ { t }$ given by (10.11). The pseudocode for the complete algorithm is given in the box on the next page.

Exercise $I \theta . \zeta$ Give pseudocode for a di↵erential version of semi-gradient Q-learning. ⇤ Exercise 10.5 What equations are needed (beyond 10.10) to specify the di↵erential version of TD(0)? ⇤