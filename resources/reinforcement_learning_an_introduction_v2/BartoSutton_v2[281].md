For action values, the one-step algorithm is semi-gradient Expected Sarsa:

$$
\mathbf { w } _ { t + 1 } \doteq \mathbf { w } _ { t } + \alpha \delta _ { t } \nabla \hat { q } ( S _ { t } , A _ { t } , \mathbf { w } _ { t } ) , \mathrm { w i t h }\tag{11.5}
$$

$$
\delta _ { t } \doteq R _ { t + 1 } + \gamma \sum _ { a } \pi ( a | S _ { t + 1 } ) \hat { q } ( S _ { t + 1 } , a , \mathbf { w } _ { t } ) - \hat { q } ( S _ { t } , A _ { t } , \mathbf { w } _ { t } ) , { ~ o r ~ }\tag{episodic}
$$

$$
\delta _ { t } \doteq R _ { t + 1 } - \bar { R } _ { t } + \sum _ { a } \pi ( a | S _ { t + 1 } ) \hat { q } ( S _ { t + 1 } , a , \mathbf { w } _ { t } ) - \hat { q } ( S _ { t } , A _ { t } , \mathbf { w } _ { t } ) .\tag{continuing}
$$

Note that this algorithm does not use importance sampling. In the tabular case it is clear that this is appropriate because the only sample action is $A _ { t }$ , and in learning its value we do not have to consider any other actions. With function approximation it is less clear because we might want to weight di↵erent state–action pairs di↵erently once they all contribute to the same overall approximation. Proper resolution of this issue awaits a more thorough understanding of the theory of function approximation in reinforcement learning.

In the multi-step generalizations of these algorithms, both the state-value and actionvalue algorithms involve importance sampling. For example, the n-step version of semi-gradient Expected Sarsa is

$$
\mathbf { w } _ { t + n } \doteq \mathbf { w } _ { t + n - 1 } + \alpha \rho _ { t + 1 } \cdots \rho _ { t + n - 1 } \left[ G _ { t : t + n } - \hat { q } ( S _ { t } , A _ { t } , \mathbf { w } _ { t + n - 1 } ) \right] \nabla \hat { q } ( S _ { t } , A _ { t } , \mathbf { w } _ { t + n - 1 } )\tag{11.6}
$$

with

$$
G _ { t : t + n } \doteq R _ { t + 1 } + \cdots + \gamma ^ { n - 1 } R _ { t + n } + \gamma ^ { n } \hat { q } ( S _ { t + n } , A _ { t + n } , \mathbf { w } _ { t + n - 1 } ) , { ~ } { \operatorname { o r } }\tag{episodic}
$$

$$
G _ { t : t + n } \doteq R _ { t + 1 } - \bar { R } _ { t } + \cdots + R _ { t + n } - \bar { R } _ { t + n - 1 } + \hat { q } ( S _ { t + n } , A _ { t + n } , \mathbf { w } _ { t + n - 1 } ) ,\tag{continuing}
$$

where here we are being slightly informal in our treatment of the ends of episodes. In the first equation, the $\rho _ { k } \mathrm { s }$ for $k \geq T$ (where T is the last time step of the episode) should be taken to be 1, and $G _ { t : n }$ should be taken to be $G _ { t } { \mathrm { ~ i f ~ } } t + n \geq T$

Recall that we also presented in Chapter 7 an o↵-policy algorithm that does not involve importance sampling at all: the n-step tree-backup algorithm. Here is its semi-gradient version:

$$
\mathbf { w } _ { t + n } \doteq \mathbf { w } _ { t + n - 1 } + \alpha \left[ G _ { t : t + n } - \hat { q } ( S _ { t } , A _ { t } , \mathbf { w } _ { t + n - 1 } ) \right] \nabla \hat { q } ( S _ { t } , A _ { t } , \mathbf { w } _ { t + n - 1 } ) ,\tag{11.7}
$$

$$
G _ { t : t + n } \doteq \hat { q } ( S _ { t } , A _ { t } , \mathbf { w } _ { t - 1 } ) + \sum _ { k = t } ^ { t + n - 1 } \delta _ { k } \prod _ { i = t + 1 } ^ { k } \gamma \pi ( A _ { i } | S _ { i } ) ,\tag{11.8}
$$

with $\delta _ { t }$ as defined at the top of this page for Expected Sarsa. We also defined in Chapter 7 an algorithm that unifies all action-value algorithms: n-step $Q ( \sigma )$ . We leave the semi-gradient form of that algorithm, and also of the n-step state-value algorithm, as exercises for the reader.

Exercise 11.1 Convert the equation of n-step o↵-policy TD (7.9) to semi-gradient form. Give accompanying definitions of the return for both the episodic and continuing cases. ⇤

⇤Exercise 11.2 Convert the equations of n-step $Q ( \sigma )$ (7.11 and 7.17) to semi-gradient form. Give definitions that cover both the episodic and continuing cases. ⇤