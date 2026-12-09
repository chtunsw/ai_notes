the update is

$$
Q _ { 1 } ( S _ { t } , A _ { t } ) \leftarrow Q _ { 1 } ( S _ { t } , A _ { t } ) + \alpha \Bigl [ R _ { t + 1 } + \gamma Q _ { 2 } \bigl ( S _ { t + 1 } , \mathop { \operatorname { a r g } \operatorname* { m a x } } _ { a } Q _ { 1 } ( S _ { t + 1 } , a ) \bigl ) - Q _ { 1 } ( S _ { t } , A _ { t } ) \Bigl ] .\tag{6.10}
$$

If the coin comes up tails, then the same update is done with $Q _ { 1 }$ and $Q _ { 2 }$ switched, so that $Q _ { 2 }$ is updated. The two approximate value functions are treated completely symmetrically. The behavior policy can use both action-value estimates. For example, an "-greedy policy for Double Q-learning could be based on the average (or sum) of the two action-value estimates. A complete algorithm for Double Q-learning is given in the box below. This is the algorithm used to produce the results in Figure 6.5. In that example, double learning seems to eliminate the harm caused by maximization bias. Of course there are also double versions of Sarsa and Expected Sarsa.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
Double Q-learning, for estimating $( 0 ) \overrightarrow { \Delta } = ( 0 , \overrightarrow { \Delta } ) \overrightarrow { \sim } ( 0 , \overrightarrow { \Delta } )$
Algorithm parameters: step size $\alpha \in ( 0 , 1 ]$ , small $\varepsilon &gt; 0$
Initialize $Q _ { 1 } ( s , a )$ and $Q _ { 2 } ( s , a )$ for all $s \in \mathbb { S } ^ { + } , a \in \mathcal { A } ( s )$ such that Q(terminal, ·) = 0
Loop for each episode:
Initialize S
Loop for each step of episode:
Choose A from S using the policy "-greedy in $Q _ { 1 } + Q _ { 2 }$
Take action A, observe $R ,   S ^ { \prime }$
With 0.5 probabilility:
$Q _ { 1 } ( S , A ) \leftarrow Q _ { 1 } ( S , A ) + \alpha \Big ( R + \gamma Q _ { 2 } \big ( S ^ { \prime } , \operatorname { a r g } \operatorname* { m a x } _ { a } Q _ { 1 } ( S ^ { \prime } , a ) \big ) - Q _ { 1 } ( S , A ) \Big )$
else:
$Q _ { 2 } ( S , A ) \leftarrow Q _ { 2 } ( S , A ) + \alpha \Big ( R + \gamma Q _ { 1 } \big ( S ^ { \prime } , \operatorname { a r g } \operatorname* { m a x } _ { a } Q _ { 2 } ( S ^ { \prime } , a ) \big ) - Q _ { 2 } ( S , A ) \Big )$
$S \leftarrow S ^ { \prime }$
until S is terminal
</div>

⇤Exercise 6.13 What are the update equations for Double Expected Sarsa with an "-greedy target policy? ⇤

## 6.8 Games, Afterstates, and Other Special Cases

In this book we try to present a uniform approach to a wide class of tasks, but of course there are always exceptional tasks that are better treated in a specialized way. For example, our general approach involves learning an action-value function, but in Chapter 1 we presented a TD method for learning to play tic-tac-toe that learned something much more like a state-value function. If we look closely at that example, it becomes apparent that the function learned there is neither an action-value function nor a state-value function in the usual sense. A conventional state-value function evaluates states in which the agent has the option of selecting an action, but the state-value function used in