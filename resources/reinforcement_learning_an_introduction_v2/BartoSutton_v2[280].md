tabular and approximate. The extension of these techniques to function approximation are quickly dealt with in the first section of this chapter.

Something more is needed for the second part of the challenge of o↵-policy learning with function approximation because the distribution of updates in the o↵-policy case is not according to the on-policy distribution. The on-policy distribution is important to the stability of semi-gradient methods. Two general approaches have been explored to deal with this. One is to use importance sampling methods again, this time to warp the update distribution back to the on-policy distribution, so that semi-gradient methods are guaranteed to converge (in the linear case). The other is to develop true gradient methods that do not rely on any special distribution for stability. We present methods based on both approaches. This is a cutting-edge research area, and it is not clear which of these approaches is most e↵ective in practice.

## 11.1 Semi-gradient Methods

We begin by describing how the methods developed in earlier chapters for the o↵- policy case extend readily to function approximation as semi-gradient methods. These methods address the first part of the challenge of o↵-policy learning (changing the update targets) but not the second part (changing the update distribution). Accordingly, these methods may diverge in some cases, and in that sense are not sound, but still they are often successfully used. Remember that these methods are guaranteed stable and asymptotically unbiased for the tabular case, which corresponds to a special case of function approximation. So it may still be possible to combine them with feature selection methods in such a way that the combined system could be assured stable. In any event, these methods are simple and thus a good place to start.

In Chapter 7 we described a variety of tabular o↵-policy algorithms. To convert them to semi-gradient form, we simply replace the update to an array (V or Q) to an update to a weight vector (w), using the approximate value function (vˆ or qˆ) and its gradient. Many of these algorithms use the per-step importance sampling ratio:

$$
\rho _ { t } \doteq \rho _ { t : t } = \frac { \pi ( A _ { t } | S _ { t } ) } { b ( A _ { t } | S _ { t } ) } .\tag{11.1}
$$

For example, the one-step, state-value algorithm is semi-gradient o↵-policy TD(0), which is just like the corresponding on-policy algorithm (page 203) except for the addition of ⇢t:

$$
\mathbf { w } _ { t + 1 } \doteq \mathbf { w } _ { t } + \alpha \rho _ { t } \delta _ { t } \nabla \hat { v } ( S _ { t } \mathbf { , } \mathbf { w } _ { t } ) ,\tag{11.2}
$$

where $\delta _ { t }$ is defined appropriately depending on whether the problem is episodic and discounted, or continuing and undiscounted using average reward:

$$
\delta _ { t } \doteq R _ { t + 1 } + \gamma \hat { v } ( S _ { t + 1 } { , } \mathbf { w } _ { t } ) - \hat { v } ( S _ { t } { , } \mathbf { w } _ { t } ) { , ~ o r ~ }\tag{11.3}
$$

$$
\delta _ { t } \doteq R _ { t + 1 } - \bar { R } _ { t } + \hat { v } ( S _ { t + 1 } { , } \mathbf { w } _ { t } ) - \hat { v } ( S _ { t } { , } \mathbf { w } _ { t } ) .\tag{11.4}
$$