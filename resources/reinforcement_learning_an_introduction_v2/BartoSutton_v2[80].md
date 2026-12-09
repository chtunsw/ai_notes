## 3.5 Policies and Value Functions

Almost all reinforcement learning algorithms involve estimating value functions—functions of states (or of state–action pairs) that estimate how good it is for the agent to be in a given state (or how good it is to perform a given action in a given state). The notion of “how good” here is defined in terms of future rewards that can be expected, or, to be precise, in terms of expected return. Of course the rewards the agent can expect to receive in the future depend on what actions it will take. Accordingly, value functions are defined with respect to particular ways of acting, called policies.

Formally, a policy is a mapping from states to probabilities of selecting each possible action. If the agent is following policy ⇡ at time t, then $\pi ( a | s )$ is the probability that $A_{t}=a \text { if } S_{t}=s$ . Like $p , ~ \pi$ is an ordinary function; the $^ { 4 } \left\lceil \begin{array} { l } { \mathfrak { I } \mathfrak { I } } \\ { \phantom { I } } \end{array} \right.$ in the middle of $\pi ( a | s )$ merely reminds that it defines a probability distribution over $a \in { \mathcal { A } } ( s )$ for each $s \in \mathcal { S }$ Reinforcement learning methods specify how the agent’s policy is changed as a result of its experience.

Exercise 3.11 If the current state is $S _ { t }$ , and actions are selected according to stochastic policy ⇡, then what is the expectation of $R _ { t + 1 }$ in terms of $\pi$ and the four-argument function p (3.2)? ⇤

The value function of a state s under a policy ⇡, denoted $v _ { \pi } ( s )$ , is the expected return when starting in s and following ⇡ thereafter. For MDPs, we can define $v _ { \pi }$ formally by

$$
v _ { \pi } ( s ) \doteq \mathbb { E } _ { \pi } [ G _ { t } \mid S _ { t } { = } s ] = \mathbb { E } _ { \pi } \Biggl [ \sum _ { k = 0 } ^ { \infty } \gamma ^ { k } R _ { t + k + 1 } \Bigg | S _ { t } { = } s \Biggr ] , \; \operatorname { f o r a l l } \; s \in \mathbb { S } ,\tag{3.12}
$$

where $\mathbb { E } _ { \pi } [ \cdot ]$ denotes the expected value of a random variable given that the agent follows policy ⇡, and t is any time step. Note that the value of the terminal state, if any, is always zero. We call the function $v _ { \pi }$ the state-value function for policy ⇡.

Similarly, we define the value of taking action a in state s under a policy ⇡, denoted $q _ { \pi } ( s , a )$ , as the expected return starting from s, taking the action a, and thereafter following policy ⇡:

$$
q _ { \pi } ( s , a ) \doteq \mathbb { E } _ { \pi } [ G _ { t } | S _ { t } { = } s , A _ { t } = a ] = \mathbb { E } _ { \pi } \Biggl [ \sum _ { k = 0 } ^ { \infty } \gamma ^ { k } R _ { t + k + 1 } \Bigg | S _ { t } { = } s , A _ { t } { = } a \Biggr ] \: .\tag{3.13}
$$

We call $q _ { \pi }$ the action-value function for policy $\pi .$

Exercise 3.12 Give an equation for $v _ { \pi }$ in terms of $q _ { \pi }$ and $\pi$ .

Exercise 3.13 Give an equation for $q _ { \pi }$ in terms of $v _ { \pi }$ and the four-argument $p .$ ⇤

The value functions $v _ { \pi }$ and $q _ { \pi }$ can be estimated from experience. For example, if an agent follows policy $\pi$ and maintains an average, for each state encountered, of the actual returns that have followed that state, then the average will converge to the state’s value, $v _ { \pi } ( s )$ , as the number of times that state is encountered approaches infinity. If separate averages are kept for each action taken in each state, then these averages will similarly converge to the action values, $q _ { \pi } ( s , a )$ . We call estimation methods of this kind Monte Carlo methods because they involve averaging over many random samples of actual returns.