but here it just reminds us that p specifies a probability distribution for each choice of s and a, that is, that

$$
\sum _ { s ^ { \prime } \in \mathfrak { S } } \sum _ { r \in \mathcal { R } } p ( s ^ { \prime } , r \lfloor s , a ) = 1 , { \mathrm { ~ f o r ~ a l l ~ } } s \in \mathfrak { S } , a \in \mathcal { A } ( s ) .\tag{3.3}
$$

In a Markov decision process, the probabilities given by p completely characterize the environment’s dynamics. That is, the probability of each possible value for $S _ { t }$ and $R _ { t }$ depends only on the immediately preceding state and action, $S _ { t - 1 }$ and $A _ { t - 1 }$ , and, given them, not at all on earlier states and actions. This is best viewed a restriction not on the decision process, but on the state. The state must include information about all aspects of the past agent–environment interaction that make a di↵erence for the future. If it does, then the state is said to have the Markov property. We will assume the Markov property throughout this book, though starting in Part II we will consider approximation methods that do not rely on it, and in Chapter 17 we consider how a Markov state can be learned and constructed from non-Markov observations.

From the four-argument dynamics function, p, one can compute anything else one might want to know about the environment, such as the state-transition probabilities (which we denote, with a slight abuse of notation, as a three-argument function $p : \mathfrak { S }   \times   \mathfrak { S }   \times   \mathcal { A } \to [ 0 , 1 ] )$

$$
p ( s ^ { \prime } \lfloor s , a ) \doteq \operatorname* { P r } \{ S _ { t } { = } s ^ { \prime } \mid S _ { t - 1 } { = } s , A _ { t - 1 } { = } a \} = \sum _ { r \in \mathfrak { R } } p ( s ^ { \prime } , r \lfloor s , a ) .\tag{3.4}
$$

We can also compute the expected rewards for state–action pairs as a two-argument function $r : \mathcal { S } \times \mathcal { A } \rightarrow \mathbb { R }$ :

$$
r ( s , a ) ~ \doteq ~ \mathbb { E } [ R _ { t } \mid S _ { t - 1 } { = } s , A _ { t - 1 } { = } a ] ~ = ~ \sum _ { r \in \mathcal { R } } r \sum _ { s ^ { \prime } \in \mathtt { S } } p ( s ^ { \prime } , r \lfloor s , a ) ,\tag{3.5}
$$

and the expected rewards for state–action–next-state triples as a three-argument function $r : \mathfrak { F } \times \mathcal { A } \times \mathfrak { F } \to \mathbb { R }$ ,

$$
r ( s , a , s ^ { \prime } ) ~ \dot { = } ~ \mathbb { E } [ R _ { t } ~ | ~ S _ { t - 1 } { = } s , A _ { t - 1 } { = } a , S _ { t } = s ^ { \prime } ] ~ = ~ \sum _ { r \in \mathcal { R } } r \frac { p ( s ^ { \prime } , r \thinspace \vert \thinspace s , a ) } { p ( s ^ { \prime } \thinspace \vert \thinspace s , a ) } .\tag{3.6}
$$

In this book, we usually use the four-argument p function (3.2), but each of these other notations are also occasionally convenient.

The MDP framework is abstract and flexible and can be applied to many di↵erent problems in many di↵erent ways. For example, the time steps need not refer to fixed intervals of real time; they can refer to arbitrary successive stages of decision making and acting. The actions can be low-level controls, such as the voltages applied to the motors of a robot arm, or high-level decisions, such as whether or not to have lunch or to go to graduate school. Similarly, the states can take a wide variety of forms. They can be completely determined by low-level sensations, such as direct sensor readings, or they can be more high-level and abstract, such as symbolic descriptions of objects in a room. Some of what makes up a state could be based on memory of past sensations or