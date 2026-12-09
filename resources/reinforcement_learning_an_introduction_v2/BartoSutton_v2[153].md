usual four. How much better can you do with the extra actions? Can you do even better by including a ninth action that causes no movement at all other than that caused by the wind? ⇤

Exercise 6.10: Stochastic Wind (programming) Re-solve the windy gridworld task with King’s moves, assuming that the e↵ect of the wind, if there is any, is stochastic, sometimes varying by 1 from the mean values given for each column. That is, a third of the time you move exactly according to these values, as in the previous exercise, but also a third of the time you move one cell above that, and another third of the time you move one cell below that. For example, if you are one cell to the right of the goal and you move left, then one-third of the time you move one cell above the goal, one-third of the time you move two cells above the goal, and one-third of the time you move to the goal. ⇤

## 6.5 Q-learning: O↵-policy TD Control

One of the early breakthroughs in reinforcement learning was the development of an o↵-policy TD control algorithm known as Q-learning (Watkins, 1989), defined by

$$
Q ( S _ { t } , A _ { t } ) \leftarrow Q ( S _ { t } , A _ { t } ) + \alpha \Big [ R _ { t + 1 } + \gamma \operatorname* { m a x } _ { a } Q ( S _ { t + 1 } , a ) - Q ( S _ { t } , A _ { t } ) \Big ] .\tag{6.8}
$$

In this case, the learned action-value function, $Q ,$ directly approximates $q _ { * }$ , the optimal action-value function, independent of the policy being followed. This dramatically simplifies the analysis of the algorithm and enabled early convergence proofs. The policy still has an e↵ect in that it determines which state–action pairs are visited and updated. However, all that is required for correct convergence is that all pairs continue to be updated. As we observed in Chapter 5, this is a minimal requirement in the sense that any method guaranteed to find optimal behavior in the general case must require it. Under this assumption and a variant of the usual stochastic approximation conditions on the sequence of step-size parameters, $Q$ has been shown to converge with probability 1 to $q _ { * }$ . The Q-learning algorithm is shown below in procedural form.

## Q-learning (o↵-policy TD control) for estimating ⇡ ⇡ ⇡⇤

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
Algorithm parameters: step size $\alpha \in ( 0 , 1 ]$ small $\varepsilon &gt; 0$
Initialize $Q ( s , a )$ for all $s \in \mathbb { S } ^ { + } , a \in \mathcal { A } ( s )$ arbitrarily except that $Q ( t e r m i n a l , \cdot ) = 0$
Loop for each episode:
Initialize S
Loop for each step of episode:
Choose A from S using policy derived from $Q   (e.g.,   \varepsilon -greedy)$
Take action A, observe $R ,   S ^ { \prime }$
$\begin{array} { l } { Q ( S , A ) \leftarrow Q ( S , A ) + \alpha \big [ R + \gamma \operatorname* { m a x } _ { a } Q ( S ^ { \prime } , a ) - Q ( S , A ) \big ] } \\ \end{array}$
$S \leftarrow S ^ { \prime }$
until S is terminal
</div>