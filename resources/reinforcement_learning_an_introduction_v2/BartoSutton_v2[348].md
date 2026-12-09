performance with respect to the policy parameter (which is what we need to approximate for gradient ascent (13.1)) that does not involve the derivative of the state distribution. The policy gradient theorem for the episodic case establishes that

$$
\nabla J ( \mathbf { \theta } ) \propto \sum _ { s } \mu ( s ) \sum _ { a } q _ { \pi } ( s , a ) \nabla \pi ( a | s , \mathbf { \theta } ) ,\tag{13.5}
$$

where the gradients are column vectors of partial derivatives with respect to the components of $\theta ,$ and $\pi$ denotes the policy corresponding to parameter vector $\theta .$ The symbol $\propto$ here means “proportional $\mathrm { t o } ^ { \flat }$ . In the episodic case, the constant of proportionality is the average length of an episode, and in the continuing case it is 1, so that the relationship is actually an equality. The distribution $\mu$ here (as in Chapters 9 and 10) is the on-policy distribution under $\pi$ (see page 199). The policy gradient theorem is proved for the episodic case in the box on the previous page.

## 13.3 REINFORCE: Monte Carlo Policy Gradient

We are now ready to derive our first policy-gradient learning algorithm. Recall our overall strategy of stochastic gradient ascent (13.1), which requires a way to obtain samples such that the expectation of the sample gradient is proportional to the actual gradient of the performance measure as a function of the parameter. The sample gradients need only be proportional to the gradient because any constant of proportionality can be absorbed into the step size $\alpha ,$ which is otherwise arbitrary. The policy gradient theorem gives an exact expression proportional to the gradient; all that is needed is some way of sampling whose expectation equals or approximates this expression. Notice that the right-hand side of the policy gradient theorem is a sum over states weighted by how often the states occur under the target policy $\pi ;$ if $\pi$ is followed, then states will be encountered in these proportions. Thus

$$
\begin{aligned} { \nabla J ( \mathbf { \theta } ) } & { { } \propto \sum _ { s } \mu ( s ) \sum _ { a } q _ { \pi } ( s , a ) \nabla \pi ( a | s , \mathbf { \theta } ) } \\ { } & { { } = \mathbb { E } _ { \pi } \Biggl [ \sum _ { a } q _ { \pi } ( S _ { t } , a ) \nabla \pi ( a | S _ { t } , \mathbf { \theta } ) \Biggr ] \: . } \\ \end{aligned}\tag{13.6}
$$

We could stop here and instantiate our stochastic gradient-ascent algorithm (13.1) as

$$
\mathbf { \theta } _ { t + 1 } \doteq \mathbf { \theta } _ { t } + \alpha \sum _ { a } \hat { q } ( S _ { t } , a , \mathbf { w } ) \nabla \pi ( a | S _ { t } , \mathbf { \theta } ) ,\tag{13.7}
$$

where $\hat { q }$ is some learned approximation to $q _ { \pi }$ . This algorithm, which has been called an all-actions method because its update involves all of the actions, is promising and deserving of further study, but our current interest is the classical REINFORCE algorithm (Willams, 1992) whose update at time t involves just $A _ { t }$ , the one action actually taken at time t.

We continue our derivation of REINFORCE by introducing $A _ { t }$ in the same way as we introduced $S _ { t }$ in (13.6)—by replacing a sum over the random variable’s possible values