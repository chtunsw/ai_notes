function. These methods always go downhill (in expectation) in the objective and because of this are typically stable with excellent convergence properties. Among the algorithms investigated so far in this book, only the Monte Carlo methods are true SGD methods. These methods converge robustly under both on-policy and o↵-policy training as well as for general nonlinear (di↵erentiable) function approximators, though they are often slower than semi-gradient methods with bootstrapping, which are not SGD methods. Semi-gradient methods may diverge under o↵-policy training, as we have seen earlier in this chapter, and under contrived cases of nonlinear function approximation (Tsitsiklis and Van Roy, 1997). With a true SGD method such divergence would not be possible.

The appeal of SGD is so strong that great e↵ort has gone into finding a practical way of harnessing it for reinforcement learning. The starting place of all such e↵orts is the choice of an error or objective function to optimize. In this and the next section we explore the origins and limits of the most popular proposed objective function, that based on the Bellman error introduced in the previous section. Although this has been a popular and influential approach, the conclusion that we reach here is that it is a misstep and yields no good learning algorithms. On the other hand, this approach fails in an interesting way that o↵ers insight into what might constitute a good approach.

To begin, let us consider not the Bellman error, but something more immediate and naive. Temporal di↵erence learning is driven by the TD error. Why not take the minimization of the expected square of the TD error as the objective? In the general function-approximation case, the one-step TD error with discounting is

$$
\delta _ { t } = R _ { t + 1 } + \gamma \hat { v } ( S _ { t + 1 } \mathbf { , } \mathbf { w } _ { t } ) - \hat { v } ( S _ { t } \mathbf { , } \mathbf { w } _ { t } ) .
$$

A possible objective function then is what one might call the Mean Squared TD Error :

$$
\begin{aligned} \overline{ TDE }(\mathbf{w}) &= \sum_{s \in \mathfrak{S}} \mu(s) \mathbb{E} \big[ \delta_t^2 \big| S_t \mathop{=} s, A_t \mathop{\sim} \pi \big] \\&= \sum_{s \in \mathfrak{S}} \mu(s) \mathbb{E} \big[ \rho_t \delta_t^2 \big| S_t \mathop{=} s, A_t \mathop{\sim} b \big] \\&= \mathbb{E}_b \big[ \rho_t \delta_t^2 \big] \:. \quad ( if   \mu)\\ \end{aligned}
$$

The last equation is of the form needed for SGD; it gives the objective as an expectation that can be sampled from experience (remember the experience is due to the behavior policy b). Thus, following the standard SGD approach, one can derive the per-step update based on a sample of this expected value:

$$
\begin{aligned} { \mathbf { w } _ { t + 1 } } & { { } = \mathbf { w } _ { t } - \frac { 1 } { 2 } \alpha \nabla ( \rho _ { t } \delta _ { t } ^ { 2 } ) } \\ { } & { { } = \mathbf { w } _ { t } - \alpha \rho _ { t } \delta _ { t } \nabla \delta _ { t } } \\ { } & { { } = \mathbf { w } _ { t } + \alpha \rho _ { t } \delta _ { t } \big ( \nabla \hat { v } ( S _ { t } \mathbf { , } \mathbf { w } _ { t } ) - \gamma \nabla \hat { v } ( S _ { t + 1 } \mathbf { , } \mathbf { w } _ { t } ) \big ) , } \\ \end{aligned}\tag{11.23}
$$

which you will recognize as the same as the semi-gradient TD algorithm (11.2) except for the additional final term. This term completes the gradient and makes this a true SGD algorithm with excellent convergence guarantees. Let us call this algorithm the naive