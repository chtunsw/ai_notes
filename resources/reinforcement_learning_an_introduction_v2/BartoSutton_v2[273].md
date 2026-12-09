## Di↵erential semi-gradient Sarsa for estimating $0 . 0 6 \approx 0 . 0 6$

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
Input: a di↵erentiable action-value function parameterization $\hat { q } : \mathcal { S } \times \mathcal { A } \times \mathbb { R } ^ { d } \rightarrow$ R
Algorithm parameters: step sizes $\alpha , \beta &gt; 0$
Initialize value-function weights $\mathbf { w } \in \mathbb { R } ^ { d }$ arbitrarily (e.g., w = 0)
Initialize average reward estimate $\bar { R } \in \mathbb { R }$ arbitrarily (e.g., $\bar { R } = 0 )$
Initialize state $S ,$ and action A
Loop for each step:
Take action $A ,$ observe $R , S ^ { \prime }$
Choose $A ^ { \prime }$ as a function of $\hat { q } ( S ^ { \prime } , \cdot , \mathbf { w } ) ( \mathrm { e . g . , } \varepsilon \mathrm { - g r e e d y } )$
$\delta \leftarrow \underline { { R } } - \bar { R } + \hat { q } ( S ^ { \prime } , A ^ { \prime } , \mathbf { w } ) - \hat { q } ( S , A , \mathbf { w } )$
$\bar { R } \leftarrow \bar { R } + \beta \delta$
$\mathbf { w } \gets \mathbf { w } + \alpha \delta \nabla \hat { q } ( S , A , \mathbf { w } )$
$S \leftarrow S ^ { \prime }$
$A \leftarrow A ^ { \prime }$
</div>

Exercise 10.6 Consider a Markov reward process consisting of a ring of three states A, B, and C, with state transitions going deterministically around the ring. A reward of +1 is received upon arrival in A and otherwise the reward is 0. What are the di↵erential values of the three states? ⇤

Example 10.2: An Access-Control Queuing Task This is a decision task involving access control to a set of 10 servers. Customers of four di↵erent priorities arrive at a single queue. If given access to a server, the customers pay a reward of 1, 2, 4, or 8 to the server, depending on their priority, with higher priority customers paying more. In each time step, the customer at the head of the queue is either accepted (assigned to one of the servers) or rejected (removed from the queue, with a reward of zero). In either case, on the next time step the next customer in the queue is considered. The queue never empties, and the priorities of the customers in the queue are equally randomly distributed. Of course a customer cannot be served if there is no free server; the customer is always rejected in this case. Each busy server becomes free with probability $p = 0 . 0 6$ on each time step. Although we have just described them for definiteness, let us assume the statistics of arrivals and departures are unknown. The task is to decide on each step whether to accept or reject the next customer, on the basis of his priority and the number of free servers, so as to maximize long-term reward without discounting.

In this example we consider a tabular solution to this problem. Although there is no generalization between states, we can still consider it in the general function approximation setting as this setting generalizes the tabular setting. Thus we have a di↵erential actionvalue estimate for each pair of state (number of free servers and priority of the customer at the head of the queue) and action (accept or reject). Figure 10.5 shows the solution found by di↵erential semi-gradient Sarsa with parameters $\alpha = 0 . 0 1 ,   \beta = 0 . 0 1$ , and $\varepsilon = 0 . 1$ The initial action values and $\bar { R }$ were zero.