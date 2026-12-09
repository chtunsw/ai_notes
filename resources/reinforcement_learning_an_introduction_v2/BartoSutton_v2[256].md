## 9.11 Looking Deeper at On-policy Learning: Interest and Emphasis

The algorithms we have considered so far in this chapter have treated all the states encountered equally, as if they were all equally important. In some cases, however, we are more interested in some states than others. In discounted episodic problems, for example, we may be more interested in accurately valuing early states in the episode than in later states where discounting may have made the rewards much less important to the value of the start state. Or, if an action-value function is being learned, it may be less important to accurately value poor actions whose value is much less than the greedy action. Function approximation resources are always limited, and if they were used in a more targeted way, then performance could be improved.

One reason we have treated all states encountered equally is that then we are updating according to the on-policy distribution, for which stronger theoretical results are available for semi-gradient methods. Recall that the on-policy distribution was defined as the distribution of states encountered in an MDP while following the target policy. Now we will generalize this concept significantly. Rather than having one on-policy distribution for the MDP, we will have many. All of them will have in common that they are a distribution of states encountered in trajectories while following the target policy, but they will vary in how the trajectories are, in a sense, initiated.

We now introduce some new concepts. First we introduce a non-negative scalar measure, a random variable $I _ { t }$ called interest, indicating the degree to which we are interested in accurately valuing the state (or state–action pair) at time t. If we don’t care at all about the state, then the interest should be zero; if we fully care, it might be one, though it is formally allowed to take any non-negative value. The interest can be set in any causal way; for example, it may depend on the trajectory up to time t or the learned parameters at time t. The distribution $\mu$ in the VE (9.1) is then defined as the distribution of states encountered while following the target policy, weighted by the interest. Second, we introduce another non-negative scalar random variable, the emphasis $M _ { t }$ . This scalar multiplies the learning update and thus emphasizes or de-emphasizes the learning done at time t. The general n-step learning rule, replacing (9.15), is

$$
\mathbf { w } _ { t + n } \doteq \mathbf { w } _ { t + n - 1 } + \alpha \mathit { M } _ { t } \left[ G _ { t : t + n } - \hat { v } ( S _ { t } \mathbf { , } \mathbf { w } _ { t + n - 1 } ) \right] \nabla \hat { v } ( S _ { t } \mathbf { , } \mathbf { w } _ { t + n - 1 } ) , \quad 0 \leq t < T ,\tag{9.25}
$$

with the n-step return given by (9.16) and the emphasis determined recursively from the interest by:

$$
M _ { t } = I _ { t } + \gamma ^ { n } M _ { t - n } , \quad 0 \leq t < T ,\tag{9.26}
$$

with $M _ { t } \doteq 0$ , for all $t < 0$ . These equations are taken to include the Monte Carlo case, for which $G _ { t : t + n } = G _ { t }$ , all the updates are made at end of the episode, $n = T - t .$ , and $M _ { t } = I _ { t }$

Example 9.4 illustrates how interest and emphasis can result in more accurate value estimates.