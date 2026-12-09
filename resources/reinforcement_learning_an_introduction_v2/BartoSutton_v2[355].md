## 13.6 Policy Gradient for Continuing Problems

As discussed in Section 10.3, for continuing problems without episode boundaries we need to define performance in terms of the average rate of reward per time step:

$$
\begin{aligned} { J ( \mathbf { \theta } ) \doteq r ( \pi ) } & { { } \doteq \operatorname* { l i m } _ { h \to \infty } \frac { 1 } { h } \sum _ { t = 1 } ^ { h } \mathbb { E } [ R _ { t } | S _ { 0 } , A _ { 0 : t - 1 } \mathop { { \sim } } \pi ] } \\ { } & { { } = \operatorname* { l i m } _ { t \to \infty } \mathbb { E } [ R _ { t } | S _ { 0 } , A _ { 0 : t - 1 } \mathop { { \sim } } \pi ] } \\ { } & { { } = \sum _ { s } \mu ( s ) \sum _ { a } \pi ( a | s ) \sum _ { s ^ { \prime } , r } p ( s ^ { \prime } , r \lfloor s , a ) r , } \\ \end{aligned}\tag{13.15}
$$

where $\mu$ is the steady-state distribution under ⇡, $\mu ( s )   \doteq   \operatorname* { l i m } _ { t \to \infty } \operatorname* { P r } \{ S _ { t }   =   s | A _ { 0 : t }   \sim   \pi \}$ which is assumed to exist and to be independent of $S _ { 0 }$ (an ergodicity assumption). Remember that this is the special distribution under which, if you select actions according to $\pi ,$ you remain in the same distribution:

$$
\sum _ { s } \mu ( s ) \sum _ { a } \pi ( a | s , \pmb { \theta } ) p ( s ^ { \prime } | s , a ) = \mu ( s ^ { \prime } ) , \mathrm { ~ f o r ~ a l l ~ } s ^ { \prime } \in \mathfrak { S } .\tag{13.16}
$$

Complete pseudocode for the actor–critic algorithm in the continuing case (backward view) is given in the box below.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
Actor–Critic with Eligibility Traces (continuing), for estimating ⇡✓ ⇡ ⇡⇤
Input: a di↵erentiable policy parameterization $\pi ( a | s , \pmb { \theta } )$
Input: a di↵erentiable state-value function parameterization $\hat { v } ( s , \mathbf { w } )$
Algorithm parameters: $\lambda ^ { \mathbf { w } } \in [ 0 , 1 ] ,   \lambda ^ { \pmb { \theta } } \in [ 0 , 1 ] ,   \alpha ^ { \mathbf { w } } &gt; 0 ,   \alpha ^ { \pmb { \theta } } &gt; 0 ,   \alpha ^ { \bar { R } } &gt; 0$
Initialize $\bar { R } \in \mathbb { R }   ( \mathrm { e . g . ,   t o 0 ) }$
Initialize state-value weights $\mathbf { w } \in \mathbb { R } ^ { d }$ and policy parameter $$\pmb { \theta } \in \mathbb { R } ^ { d ^ { \prime } }$ (e.g., to $\mathbf { 0 } )$$
Initialize $S \in { \mathfrak { S } } { \mathrm { ~ ( e . g . ,   t o ~ } } s _ { 0 } { \mathrm { ) } }$
$\mathbf { z } ^ { \mathbf { w } } \leftarrow \mathbf { 0 }$ (d-component eligibility trace vector)
$\mathbf { z } ^ { \theta } \gets \mathbf { 0 }$ (d0-component eligibility trace vector)
Loop forever (for each time step):
$A \sim \pi ( \cdot | S , \pmb { \theta } )$
Take action A, observe $S ^ { \prime } , R$
$\delta \gets R - \bar { R } + \hat { v } ( S ^ { \prime } \mathbf { , } \mathbf { w } ) - \hat { v } ( S \mathbf { , } \mathbf { w } )$
$\bar { R } \gets \bar { R } + \alpha ^ { \bar { R } } \delta$
$\mathbf { z ^ { w } } \gets \lambda ^ { \mathbf { w } } \mathbf { z ^ { w } } + \nabla \hat { v } \big ( S \mathbf { , } \mathbf { w } \big )$
$\mathbf { z } ^ { \pmb { \theta } } \leftarrow \lambda ^ { \pmb { \theta } } \mathbf { z } ^ { \pmb { \theta } } + \nabla \ln \pi ( A | S , \pmb { \theta } )$
$\mathbf { w } \leftarrow \mathbf { w } + \alpha ^ { \mathbf { w } }   \delta \mathbf { z } ^ { \mathbf { w } }$
$\pmb { \theta } \leftarrow \pmb { \theta } + \alpha ^ { \pmb { \theta } } \delta \mathbf { z } ^ { \pmb { \theta } }$
S S0
</div>