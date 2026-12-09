However, most of these methods make strong assumptions about stationarity and prior knowledge that are either violated or impossible to verify in applications and in the full reinforcement learning problem that we consider in subsequent chapters. The guarantees of optimality or bounded loss for these methods are of little comfort when the assumptions of their theory do not apply.

In this book we do not worry about balancing exploration and exploitation in a sophisticated way; we worry only about balancing them at all. In this chapter we present several simple balancing methods for the k-armed bandit problem and show that they work much better than methods that always exploit. The need to balance exploration and exploitation is a distinctive challenge that arises in reinforcement learning; the simplicity of our version of the k-armed bandit problem enables us to show this in a particularly clear form.

## 2.2 Action-value Methods

We begin by looking more closely at methods for estimating the values of actions and for using the estimates to make action selection decisions, which we collectively call action-value methods. Recall that the true value of an action is the mean reward when that action is selected. One natural way to estimate this is by averaging the rewards actually received:

$$
Q _ { t } ( a ) \doteq \frac { \mathrm { s u m ~ o f ~ r e w a r d s ~ w h e n ~ } a \mathrm { ~ t a k e n ~ p r i o r ~ t o ~ } t } { \mathrm { n u m b e r ~ o f ~ t i m e s ~ } a \mathrm { ~ t a k e n ~ p r i o r ~ t o ~ } t } = \frac { \sum _ { i = 1 } ^ { t - 1 } R _ { i } \cdot \mathbb { 1 } _ { A _ { i } = a } } { \sum _ { i = 1 } ^ { t - 1 } \mathbb { 1 } _ { A _ { i } = a } } ,\tag{2.1}
$$

where $\mathbb { I } _ { p r e d i c a t e }$ denotes the random variable that is 1 if predicate is true and 0 if it is not. If the denominator is zero, then we instead define $Q _ { t } ( a )$ as some default value, such as 0. As the denominator goes to infinity, by the law of large numbers, $Q _ { t } ( a )$ converges to $q _ { * } ( a )$ . We call this the sample-average method for estimating action values because each estimate is an average of the sample of relevant rewards. Of course this is just one way to estimate action values, and not necessarily the best one. Nevertheless, for now let us stay with this simple estimation method and turn to the question of how the estimates might be used to select actions.

The simplest action selection rule is to select one of the actions with the highest estimated value, that is, one of the greedy actions as defined in the previous section. If there is more than one greedy action, then a selection is made among them in some arbitrary way, perhaps randomly. We write this greedy action selection method as

$$
A _ { t } \doteq \operatornamewithlimits { a r g \operatorname* { m a x } } _ { a } Q _ { t } ( a ) ,\tag{2.2}
$$

where argmax denotes the action a for which the expression that follows is maximized $c _ { a }$ (again, with ties broken arbitrarily). Greedy action selection always exploits current knowledge to maximize immediate reward; it spends no time at all sampling apparently inferior actions to see if they might really be better. A simple alternative is to behave greedily most of the time, but every once in a while, say with small probability ", instead