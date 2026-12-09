## 2.8 Gradient Bandit Algorithms

So far in this chapter we have considered methods that estimate action values and use those estimates to select actions. This is often a good approach, but it is not the only one possible. In this section we consider learning a numerical preference for each action a, which we denote $H _ { t } ( a )$ . The larger the preference, the more often that action is taken, but the preference has no interpretation in terms of reward. Only the relative preference of one action over another is important; if we add 1000 to all the action preferences there is no e↵ect on the action probabilities, which are determined according to a soft-max distribution (i.e., Gibbs or Boltzmann distribution) as follows:

$$
\operatorname* { P r } \{ A _ { t } \mathop { = } a \} \doteq \frac { e ^ { H _ { t } ( a ) } } { \sum _ { b = 1 } ^ { k } e ^ { H _ { t } ( b ) } } \doteq \pi _ { t } ( a ) ,\tag{2.11}
$$

where here we have also introduced a useful new notation, $\pi _ { t } ( a )$ , for the probability of taking action a at time t. Initially all action preferences are the same $( \mathrm { e . g . , } H _ { 1 } ( a ) = 0$ for all a) so that all actions have an equal probability of being selected.

Exercise 2.9 Show that in the case of two actions, the soft-max distribution is the same as that given by the logistic, or sigmoid, function often used in statistics and artificial neural networks. ⇤

There is a natural learning algorithm for this setting based on the idea of stochastic gradient ascent. On each step, after selecting action $A _ { t }$ and receiving the reward $R _ { t }$ , the action preferences are updated by:

$$
\begin{aligned} { H _ { t + 1 } ( A _ { t } ) } & { { } \doteq H _ { t } ( A _ { t } ) + \alpha \big ( R _ { t } - \bar { R } _ { t } \big ) \big ( 1 - \pi _ { t } ( A _ { t } ) \big ) , \quad } & { } & { { } \operatorname { a n d } } \\ { H _ { t + 1 } ( a ) } & { { } \doteq H _ { t } ( a ) - \alpha \big ( R _ { t } - \bar { R } _ { t } \big ) \pi _ { t } ( a ) , \quad } & { } & { { } \operatorname { f o r ~ a l l } a \neq A _ { t } , } \\ \end{aligned}\tag{2.12}
$$

where $\alpha > 0$ is a step-size parameter, and $\bar { R } _ { t } \in \mathbb { R }$ is the average of all the rewards up through and including time t, which can be computed incrementally as described in Section 2.4 (or Section 2.5 if the problem is nonstationary). The $\bar { R } _ { t }$ term serves as a baseline with which the reward is compared. If the reward is higher than the baseline, then the probability of taking $A _ { t }$ in the future is increased, and if the reward is below baseline, then probability is decreased. The non-selected actions move in the opposite direction.

Figure 2.5 shows results with the gradient bandit algorithm on a variant of the 10- armed testbed in which the true expected rewards were selected according to a normal distribution with a mean of +4 instead of zero (and with unit variance as before). This shifting up of all the rewards has absolutely no e↵ect on the gradient bandit algorithm because of the reward baseline term, which instantaneously adapts to the new level. But if the baseline were omitted (that is, if $\bar { R } _ { t }$ was taken to be constant zero in (2.12)), then performance would be significantly degraded, as shown in the figure.