temporary. If the task changes, creating a renewed need for exploration, this method cannot help. Indeed, any method that focuses on the initial conditions in any special way is unlikely to help with the general nonstationary case. The beginning of time occurs only once, and thus we should not focus on it too much. This criticism applies as well to the sample-average methods, which also treat the beginning of time as a special event, averaging all subsequent rewards with equal weights. Nevertheless, all of these methods are very simple, and one of them—or some simple combination of them—is often adequate in practice. In the rest of this book we make frequent use of several of these simple exploration techniques.

Exercise 2.6: Mysterious Spikes The results shown in Figure 2.3 should be quite reliable because they are averages over 2000 individual, randomly chosen 10-armed bandit tasks. Why, then, are there oscillations and spikes in the early part of the curve for the optimistic method? In other words, what might make this method perform particularly better or worse, on average, on particular early steps? ⇤

Exercise 2.7: Unbiased Constant-Step-Size Trick In most of this chapter we have used sample averages to estimate action values because sample averages do not produce the initial bias that constant step sizes do (see the analysis leading to (2.6)). However, sample averages are not a completely satisfactory solution because they may perform poorly on nonstationary problems. Is it possible to avoid the bias of constant step sizes while retaining their advantages on nonstationary problems? One way is to use a step size of

$$
\beta _ { n } \doteq \alpha / \bar { o } _ { n } ,\tag{2.8}
$$

to process the nth reward for a particular action, where $\alpha > 0$ is a conventional constant step size, and ${ \bar { o } } _ { n }$ is a trace of one that starts at 0:

$$
\bar { o } _ { n } \doteq \bar { o } _ { n - 1 } + \alpha ( 1 - \bar { o } _ { n - 1 } ) , { ~ \operatorname { f o r } ~ } n \geq 0 , { ~ \operatorname { w i t h } ~ } \bar { o } _ { 0 } \doteq 0 .\tag{2.9}
$$

Carry out an analysis like that in (2.6) to show that $Q _ { n }$ is an exponential recency-weighted average without initial bias. ⇤

## 2.7 Upper-Confidence-Bound Action Selection

Exploration is needed because there is always uncertainty about the accuracy of the action-value estimates. The greedy actions are those that look best at present, but some of the other actions may actually be better. "-greedy action selection forces the non-greedy actions to be tried, but indiscriminately, with no preference for those that are nearly greedy or particularly uncertain. It would be better to select among the non-greedy actions according to their potential for actually being optimal, taking into account both how close their estimates are to being maximal and the uncertainties in those estimates. One e↵ective way of doing this is to select actions according to

$$
A _ { t } \doteq \mathop { \operatorname { a r g } \operatorname* { m a x } } _ { a } \left[ Q _ { t } ( a ) + c \sqrt { \frac { \operatorname { l n } t } { N _ { t } ( a ) } } \; \right] ,\tag{2.10}
$$