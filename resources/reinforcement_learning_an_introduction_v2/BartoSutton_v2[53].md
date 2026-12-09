and constant per-time-step computation.

To simplify notation we concentrate on a single action. Let $R _ { i }$ now denote the reward received after the ith selection of this action, and let $Q _ { n }$ denote the estimate of its action value after it has been selected $n - 1$ times, which we can now write simply as

$$
Q _ { n } \doteq \frac { R _ { 1 } + R _ { 2 } + \cdots + R _ { n - 1 } } { n - 1 } .
$$

The obvious implementation would be to maintain a record of all the rewards and then perform this computation whenever the estimated value was needed. However, if this is done, then the memory and computational requirements would grow over time as more rewards are seen. Each additional reward would require additional memory to store it and additional computation to compute the sum in the numerator.

As you might suspect, this is not really necessary. It is easy to devise incremental formulas for updating averages with small, constant computation required to process each new reward. Given $Q _ { n }$ and the nth reward, $R _ { n }$ , the new average of all n rewards can be computed by

$$
\begin{array} { r c l } { Q _ { n + 1 } } & { = } & { \displaystyle \frac { 1 } { n } \sum _ { i = 1 } ^ { n } R _ { i } } \\ { } & { = } & { \displaystyle \frac { 1 } { n } \left( R _ { n } + \sum _ { i = 1 } ^ { n - 1 } R _ { i } \right) } \\ { } & { = } & { \displaystyle \frac { 1 } { n } \left( R _ { n } + ( n - 1 ) \frac { 1 } { n - 1 } \sum _ { i = 1 } ^ { n - 1 } R _ { i } \right) } \\ { } & { = } & { \displaystyle \frac { 1 } { n } \Big ( R _ { n } + ( n - 1 ) Q _ { n } \Big ) } \\ { } & { = } & { \displaystyle \frac { 1 } { n } \Big ( R _ { n } + n Q _ { n } - Q _ { n } \Big ) } \\ { } & { = } & { \displaystyle Q _ { n } + \frac { 1 } { n } \Big [ R _ { n } - Q _ { n } \Big ] , } \\ \end{array}\tag{2.3}
$$

which holds even for $n = 1$ , obtaining $Q _ { 2 } = R _ { 1 }$ for arbitrary $Q _ { 1 }$ . This implementation requires memory only for $Q _ { n }$ and $n ,$ and only the small computation (2.3) for each new reward.

This update rule (2.3) is of a form that occurs frequently throughout this book. The general form is

$$
\mathit { N e w E s t i m a t e } \gets \mathit { O l d E s t i m a t e } + \mathit { S t e p S i z e }   \left[ \mathit { T a r g e t - O l d E s t i m a t e } \right] .\tag{2.4}
$$

The expression $\left[ T _ { } { a r g e t }   -   O l d E _ { } { s t i m a t e } \right]$ is an error in the estimate. It is reduced by taking a step toward the “Target.” The target is presumed to indicate a desirable direction in which to move, though it may be noisy. In the case above, for example, the target is the nth reward.

Note that the step-size parameter (StepSize) used in the incremental method (2.3) changes from time step to time step. In processing the nth reward for action $a ,$ the