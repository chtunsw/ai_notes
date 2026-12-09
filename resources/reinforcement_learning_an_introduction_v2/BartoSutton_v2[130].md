expectation of the square of the random variable is infinite. Thus, we need only show that the expected square of the importance-sampling-scaled return is infinite:

$$
\mathbb { E } _ { b } \Bigg [ \Bigg ( \prod _ { t = 0 } ^ { T - 1 } \frac { \pi ( A _ { t } | S _ { t } ) } { b ( A _ { t } | S _ { t } ) } G _ { 0 } \Bigg ) ^ { 2 } \Bigg ] \; .
$$

To compute this expectation, we break it down into cases based on episode length and termination. First note that, for any episode ending with the right action, the importance sampling ratio is zero, because the target policy would never take this action; these episodes thus contribute nothing to the expectation (the quantity in parenthesis will be zero) and can be ignored. We need only consider episodes that involve some number (possibly zero) of left actions that transition back to the nonterminal state, followed by a left action transitioning to termination. All of these episodes have a return of 1, so the $G _ { 0 }$ factor can be ignored. To get the expected square we need only consider each length of episode, multiplying the probability of the episode’s occurrence by the square of its importance-sampling ratio, and add these up:

$$
\begin{aligned}= & \frac{1}{2} \cdot 0.1\left(\frac{1}{0.5}\right)^{2} \\& + \frac{1}{2} \cdot 0.9 \cdot \frac{1}{2} \cdot 0.1\left(\frac{1}{0.5} \frac{1}{0.5}\right)^{2} \\& + \frac{1}{2} \cdot 0.9 \cdot \frac{1}{2} \cdot 0.9 \cdot \frac{1}{2} \cdot 0.1\left(\frac{1}{0.5} \frac{1}{0.5} \frac{1}{0.5}\right)^{2} \\& + \cdots \\= & 0.1 \sum_{k=0}^{\infty} 0.9^{k} \cdot 2^{k} \cdot 2 = 0.2 \sum_{k=0}^{\infty} 1.8^{k} = \infty.\end{aligned}
$$

(the length 1 episode)

(the length 2 episode)

(the length 3 episode)

Exercise 5.6 What is the equation analogous to (5.6) for action values $Q ( s , a )$ instead of state values $V ( s )$ , again given returns generated using b? ⇤

Exercise 5.7 In learning curves such as those shown in Figure 5.3 error generally decreases with training, as indeed happened for the ordinary importance-sampling method. But for the weighted importance-sampling method error first increased and then decreased. Why do you think this happened? ⇤

Exercise 5.8 The results with Example 5.5 and shown in Figure 5.4 used a first-visit MC method. Suppose that instead an every-visit MC method was used on the same problem. Would the variance of the estimator still be infinite? Why or why not? ⇤