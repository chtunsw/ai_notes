Figure 13.2 compares the behavior of REINFORCE with and without a baseline on the short-corridor gridword (Example 13.1). Here the approximate state-value function used in the baseline is $\hat { v } ( s ,   \mathbf { w } ) = w$ . That is, w is a single component, w.

## 13.5 Actor–Critic Methods

Although the REINFORCE-with-baseline method learns both a policy and a state-value function, we do not consider it to be an actor–critic method because its state-value function is used only as a baseline, not as a critic. That is, it is not used for bootstrapping (updating the value estimate for a state from the estimated values of subsequent states), but only as a baseline for the state whose estimate is being updated. This is a useful distinction, for only through bootstrapping do we introduce bias and an asymptotic dependence on the quality of the function approximation. As we have seen, the bias introduced through bootstrapping and reliance on the state representation is often beneficial because it reduces variance and accelerates learning. REINFORCE with baseline is unbiased and will converge asymptotically to a local minimum, but like all Monte Carlo methods it tends to learn slowly (produce estimates of high variance) and to be inconvenient to implement online or for continuing problems. As we have seen earlier in this book, with temporal-di↵erence methods we can eliminate these inconveniences, and through multi-step methods we can flexibly choose the degree of bootstrapping. In order to gain these advantages in the case of policy gradient methods we use actor–critic methods with a bootstrapping critic.

First consider one-step actor–critic methods, the analog of the TD methods introduced in Chapter 6 such as TD(0), Sarsa(0), and Q-learning. The main appeal of one-step methods is that they are fully online and incremental, yet avoid the complexities of eligibility traces. They are a special case of the eligibility trace methods, and not as general, but easier to understand. One-step actor–critic methods replace the full return of REINFORCE (13.11) with the one-step return (and use a learned state-value function as the baseline) as follows:

$$
\mathbf { \theta } _ { t + 1 } \doteq \mathbf { \theta } _ { t } + \alpha \Big ( G _ { t : t + 1 } - \hat { v } ( S _ { t } \mathbf { , } \mathbf { w } ) \Big ) \frac { \nabla \pi ( A _ { t } | S _ { t } , \mathbf { \theta } _ { t } ) } { \pi ( A _ { t } | S _ { t } , \mathbf { \theta } _ { t } ) }\tag{13.12}
$$

$$
= \mathbf { \theta } _ { t } + \alpha \Big ( R _ { t + 1 } + \gamma \hat { v } ( S _ { t + 1 } \mathbf { , } \mathbf { w } ) - \hat { v } ( S _ { t } \mathbf { , } \mathbf { w } ) \Big ) \frac { \nabla \pi ( A _ { t } | S _ { t } , \mathbf { \theta } _ { t } ) } { \pi ( A _ { t } | S _ { t } , \mathbf { \theta } _ { t } ) }\tag{13.13}
$$

$$
= \mathbf { \theta } _ { t } + \alpha \mathbf { \delta } _ { t } \frac { \nabla \pi ( A _ { t } | S _ { t } , \mathbf { \theta } _ { t } ) } { \pi ( A _ { t } | S _ { t } , \mathbf { \theta } _ { t } ) } .\tag{13.14}
$$

The natural state-value-function learning method to pair with this is semi-gradient TD(0). Pseudocode for the complete algorithm is given in the box at the top of the next page. Note that it is now a fully online, incremental algorithm, with states, actions, and rewards processed as they occur and then never revisited.