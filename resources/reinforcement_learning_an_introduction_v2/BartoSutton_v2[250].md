rows). Consequently, each of the 6 feature maps is specified by just 25 adjustable weights.

The subsampling layers of a deep convolutional network reduce the spatial resolution of the feature maps. Each feature map in a subsampling layer consists of units that average over a receptive field of units in the feature maps of the preceding convolutional layer. For example, each unit in each of the 6 feature maps in the first subsampling layer of the network of Figure 9.15 averages over a $2 \times 2$ non-overlapping receptive field over one of the feature maps produced by the first convolutional layer, resulting in six 14 ⇥ 14 feature maps. Subsampling layers reduce the network’s sensitivity to the spatial locations of the features detected, that is, they help make the network’s responses spatially invariant. This is useful because a feature detected at one place in an image is likely to be useful at other places as well.

Advances in the design and training of ANNs—of which we have only mentioned a few—all contribute to reinforcement learning. Although current reinforcement learning theory is mostly limited to methods using tabular or linear function approximation methods, the impressive performances of notable reinforcement learning applications owe much of their success to nonlinear function approximation by multi-layer ANNs. We discuss several of these applications in Chapter 16.

## 9.8 Least-Squares TD

All the methods we have discussed so far in this chapter have required computation per time step proportional to the number of parameters. With more computation, however, one can do better. In this section we present a method for linear function approximation that is arguably the best that can be done for this case.

As we established in Section 9.4 TD(0) with linear function approximation converges asymptotically (for appropriately decreasing step sizes) to the TD fixed point:

$$
\mathbf { w } _ { \mathrm { T D } } = \mathbf { A } ^ { - 1 } \mathbf { b } ,
$$

where

$$
\mathbf { A } \doteq \mathbb { E } \big [ \mathbf { x } _ { t } ( \mathbf { x } _ { t } - \gamma \mathbf { x } _ { t + 1 } ) ^ { \top } \big ] \quad \mathrm { ~ a n d ~ } \quad \mathbf { b } \doteq \mathbb { E } [ R _ { t + 1 } \mathbf { x } _ { t } ]   .
$$

Why, one might ask, must we compute this solution iteratively? This is wasteful of data! Could one not do better by computing estimates of A and b, and then directly computing the TD fixed point? The Least-Squares TD algorithm, commonly known as LSTD, does exactly this. It forms the natural estimates

$$
\widehat { \mathbf { A } } _ { t } \doteq \sum _ { k = 0 } ^ { t - 1 } \mathbf { x } _ { k } ( \mathbf { x } _ { k } - \gamma \mathbf { x } _ { k + 1 } ) ^ { \top } + \varepsilon \mathbf { I } \quad { ~ \operatorname { a n d } ~ } \quad \widehat { \mathbf { b } } _ { t } \doteq \sum _ { k = 0 } ^ { t - 1 } R _ { k + 1 } \mathbf { x } _ { k } ,\tag{9.20}
$$

where I is the identity matrix, and "I, for some small $\varepsilon > 0$ , ensures that $\widehat { \mathbf { A } } _ { t }$ is always binvertible. It might seem that these estimates should both be divided by t, and indeed they should; as defined here, these are really estimates of t times A and t times b.