$s \in \mathcal { S }$ , illustrating policy improvement. Although in this case the new policy $\pi ^ { \prime }$ happens to be optimal, in general only an improvement is guaranteed.

## 4.3 Policy Iteration

Once a policy, ⇡, has been improved using $v _ { \pi }$ to yield a better policy, $\pi ^ { \prime } ,$ , we can then compute $v _ { \pi ^ { \prime } }$ and improve it again to yield an even better $\pi ^ { \prime \prime }$ . We can thus obtain a sequence of monotonically improving policies and value functions:

$$
\pi _ { 0 } \stackrel { \operatorname { E } } { \longrightarrow } v _ { \pi _ { 0 } } \stackrel { \operatorname { I } } { \longrightarrow } \pi _ { 1 } \stackrel { \operatorname { E } } { \longrightarrow } v _ { \pi _ { 1 } } \stackrel { \operatorname { I } } { \longrightarrow } \pi _ { 2 } \stackrel { \operatorname { E } } { \longrightarrow } \cdots \stackrel { \operatorname { I } } { \longrightarrow } \pi _ { * } \stackrel { \operatorname { E } } { \longrightarrow } v _ { * } ,
$$

where $\xrightarrow { \quad \mathrm { E } \quad }$ denotes a policy evaluation and $\xrightarrow { \quad \mathtt { I } \quad }$ denotes a policy improvement. Each policy is guaranteed to be a strict improvement over the previous one (unless it is already optimal). Because a finite MDP has only a finite number of policies, this process must converge to an optimal policy and optimal value function in a finite number of iterations.

This way of finding an optimal policy is called policy iteration. A complete algorithm is given in the box below. Note that each policy evaluation, itself an iterative computation, is started with the value function for the previous policy. This typically results in a great increase in the speed of convergence of policy evaluation (presumably because the value function changes little from one policy to the next).

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
Policy Iteration (using iterative policy evaluation) for estimating ⇡ ⇡ ⇡⇤
1. Initialization
$V ( s ) \in \mathbb { R }$ and $\pi ( s ) \in { \mathcal { A } } ( s )$ arbitrarily for all $s \in \mathcal { S }$
2. Policy Evaluation
Loop:
$\Delta \gets 0$
Loop for each $s \in \mathcal { S } \colon$
$v \gets V ( s )$
$\begin{array} { r } { V ( s ) \gets \sum _ { s ^ { \prime } , r } p ( s ^ { \prime } , r \lfloor s , \pi ( s ) ) \big [ r + \gamma V ( s ^ { \prime } ) \big ] } \end{array}$
$\Delta \leftarrow \operatorname* { m a x } ( \Delta , | v - V ( s ) | )$
until $\Delta &lt; \theta$ (a small positive number determining the accuracy of estimation)
3. Policy Improvement
policy-stable true
For each $s \in \mathbb { S } \colon$
old-action ⇡(s)
$\pi ( s ) \leftarrow \operatorname { a r g } \operatorname { m a x } _ { a } \hat { \sum } _ { s ^ { \prime } , r } p ( s ^ { \prime } , r \lfloor s , a ) \big [ r + \gamma V ( s ^ { \prime } ) \big ]$
If old-action $\neq \pi ( s )$ , then policy-stable f alse
If policy-stable, then stop and return $V \approx v _ { * }$ and $\pi \approx \pi _ { * } ;$ else go to 2
</div>