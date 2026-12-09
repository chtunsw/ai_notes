n iterations (Steps 1–3) of the Q-planning algorithm. In the pseudocode algorithm for Dyna-Q in the box below, $M o d e l ( s , a )$ denotes the contents of the (predicted next state and reward) for state–action pair $( s , a )$ . Direct reinforcement learning, model-learning, and planning are implemented by steps (d), (e), and (f), respectively. If (e) and (f) were omitted, the remaining algorithm would be one-step tabular Q-learning.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
Tabular Dyna-Q
Initialize $Q ( s , a )$ and $M o d e l ( s , a )$ for all $s \in \mathcal { S }$ and $a \in { \mathcal { A } } ( s )$
Loop forever:
(a) S current (nonterminal) state
(b) $A \leftarrow \varepsilon \text {-} \operatorname { g r e e d y } ( S , Q )$
$R ,$ and state, $S ^ { \prime }$
$\begin{array} { l } { Q ( S , A ) \leftarrow Q ( S , A ) + \alpha \big [ R + \gamma \operatorname* { m a x } _ { a } Q ( S ^ { \prime } , a ) - Q ( S , A ) \big ] } \\ \end{array}$
$M o d e l ( S , A ) \leftarrow R , S ^ { \prime }$ (assuming deterministic environment)
(f) Loop repeat n times:
S random previously observed state
A random action previously taken in $S$
$R , S ^ { \prime } \leftarrow M o d e l ( S , A )$
$Q ( S , A ) \leftarrow \widehat { Q ( S , A ) + \alpha \big [ R + \gamma \operatorname* { m a x } _ { a } Q ( S ^ { \prime } , a ) - Q ( S , A ) \big ] }$
</div>

Example 8.1: Dyna Maze Consider the simple maze shown inset in Figure 8.2. In each of the 47 states there are four actions, up, down, right, and left, which take the agent deterministically to the corresponding neighboring states, except when movement is blocked by an obstacle or the edge of the maze, in which case the agent remains where it is. Reward is zero on all transitions, except those into the goal state, on which it is +1. After reaching the goal state (G), the agent returns to the start state (S) to begin a new episode. This is a discounted, episodic task with $\gamma = 0 . 9 5$

The main part of Figure 8.2 shows average learning curves from an experiment in which Dyna-Q agents were applied to the maze task. The initial action values were zero, the step-size parameter was $\alpha = 0 . 1$ , and the exploration parameter was $\varepsilon = 0 . 1$ . When selecting greedily among actions, ties were broken randomly. The agents varied in the number of planning steps, $n ,$ they performed per real step. For each $n ,$ the curves show the number of steps taken by the agent to reach the goal in each episode, averaged over 30 repetitions of the experiment. In each repetition, the initial seed for the random number generator was held constant across algorithms. Because of this, the first episode was exactly the same (about 1700 steps) for all values of $n ,$ and its data are not shown in the figure. After the first episode, performance improved for all values of $n ,$ but much more rapidly for larger values. Recall that the $n = 0$ agent is a nonplanning agent, using only direct reinforcement learning (one-step tabular Q-learning). This was by far the slowest agent on this problem, despite the fact that the parameter values (↵ and ") were optimized for it. The nonplanning agent took about 25 episodes to reach ("-)optimal performance, whereas the $n = 5$ agent took about five episodes, and the $n = 5 0$ agent took only three episodes.