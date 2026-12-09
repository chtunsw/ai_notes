## 9.2 The Prediction Objective (VE)

Up to now we have not specified an explicit objective for prediction. In the tabular case a continuous measure of prediction quality was not necessary because the learned value function could come to equal the true value function exactly. Moreover, the learned values at each state were decoupled—an update at one state a↵ected no other. But with genuine approximation, an update at one state a↵ects many others, and it is not possible to get the values of all states exactly correct. By assumption we have far more states than weights, so making one state’s estimate more accurate invariably means making others’ less accurate. We are obligated then to say which states we care most about. We must specify a state distribution $\begin{array} { r } { \mu ( s ) \geq 0 , \sum _ { s } \mu ( s ) = 1 } \end{array}$ , representing how much we care about the error in each state s. By the error in a state s we mean the square of the di↵erence between the approximate value $\hat { v } ( s ,   \mathbf { w } )$ and the true value $v _ { \pi } ( s )$ . Weighting this over the state space by $\mu ,$ we obtain a natural objective function, the Mean Squared Value Error, denoted VE:

$$
\overline { { \operatorname { V E } } } ( \mathbf { w } ) \doteq \sum _ { s \in \mathfrak { K } } \mu ( s ) \Big [ v _ { \pi } ( s ) - \hat { v } ( s \mathbf { , } \mathbf { w } ) \Big ] ^ { 2 } .\tag{9.1}
$$

The square root of this measure, the root VE, gives a rough measure of how much the approximate values di↵er from the true values and is often used in plots. Often $\mu ( s )$ i s chosen to be the fraction of time spent in s. Under on-policy training this is called the on-policy distribution; we focus entirely on this case in this chapter. In continuing tasks, the on-policy distribution is the stationary distribution under ⇡.

## The on-policy distribution in episodic tasks

In an episodic task, the on-policy distribution is a little di↵erent in that it depends on how the initial states of episodes are chosen. Let $h ( s )$ denote the probability that an episode begins in each state $s ,$ and let $\eta ( s )$ denote the number of time steps spent, on average, in state s in a single episode. Time is spent in a state s if episodes start in $s ,$ or if transitions are made into s from a preceding state s¯ in which time is spent:

$$
\eta ( s ) = h ( s ) + \sum _ { \bar { s } } \eta ( \bar { s } ) \sum _ { a } \pi ( a | \bar { s } ) p ( s | \bar { s } , a ) , \mathrm { f o r a l l } s \in \mathbb { S } .\tag{9.2}
$$

This system of equations can be solved for the expected number of visits $\eta ( s )$ The on-policy distribution is then the fraction of time spent in each state normalized to sum to one:

$$
\mu ( s ) = { \frac { \eta ( s ) } { \sum _ { s ^ { \prime } } \eta ( s ^ { \prime } ) } } , \quad { \mathrm { f o r ~ a l l ~ } } s \in { \mathfrak { S } } .\tag{9.3}
$$

This is the natural choice without discounting. If there is discounting $( \gamma < 1 )$ it should be treated as a form of termination, which can be done simply by including a factor of $\gamma$ in the second term of (9.2).