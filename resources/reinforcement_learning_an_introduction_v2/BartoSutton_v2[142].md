where $G _ { t }$ is the actual return following time t, and ↵ is a constant step-size parameter $( \mathrm { c . f . } ,$ Equation 2.4). Let us call this method constant-↵ $M C .$ Whereas Monte Carlo methods must wait until the end of the episode to determine the increment to $V ( S _ { t } )$ (only then is $G _ { t }$ known), TD methods need to wait only until the next time step. At time $t + 1$ they immediately form a target and make a useful update using the observed reward $R _ { t + 1 }$ and the estimate $V ( S _ { t + 1 } )$ . The simplest TD method makes the update

$$
V ( S _ { t } ) \leftarrow V ( S _ { t } ) + \alpha \Big [ R _ { t + 1 } + \gamma V ( S _ { t + 1 } ) - V ( S _ { t } ) \Big ]\tag{6.2}
$$

immediately on transition to $S _ { t + 1 }$ and receiving $R _ { t + 1 }$ . In e↵ect, the target for the Monte Carlo update is $G _ { t }$ , whereas the target for the TD update is $R _ { t + 1 } + \gamma V ( S _ { t + 1 } )$ . This TD method is called $T D ( \boldsymbol { \theta } )$ , or one-step TD, because it is a special case of the $\mathrm { T D } ( \lambda )$ and n-step TD methods developed in Chapter 12 and Chapter 7. The box below specifies TD(0) completely in procedural form.

<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
Tabular TD(0) for estimating $\textcircled { 6 } \textcircled { 7 }$
Input: the policy ⇡ to be evaluated
Algorithm parameter: step size $\alpha \in ( 0 , 1 ]$
Initialize $V ( s )$ , for all $s \in \mathbb { S } ^ { + }$ , arbitrarily except that V (terminal) = 0
Loop for each episode:
Initialize S
Loop for each step of episode:
$A \leftarrow$ action given by ⇡ for S
Take action A, observe $R ,   S ^ { \prime }$
$V ( S ) \leftarrow V ( S ) + \alpha \big [ R + \gamma V ( S ^ { \prime } ) - V ( S ) \big ]$
$S \leftarrow S ^ { \prime }$
until S is terminal
</div>

Because TD(0) bases its update in part on an existing estimate, we say that it is a bootstrapping method, like DP. We know from Chapter 3 that

$$
\begin{aligned} { v _ { \pi } ( s ) } & { { } \doteq \mathbb { E } _ { \pi } [ G _ { t } | S _ { t } { = } s ] } \\ { } & { { } = \mathbb { E } _ { \pi } [ R _ { t + 1 } + \gamma G _ { t + 1 } | S _ { t } { = } s ] } \\ { } & { { } = \mathbb { E } _ { \pi } [ R _ { t + 1 } + \gamma v _ { \pi } ( S _ { t + 1 } ) | S _ { t } { = } s ] \thinspace . } \\ \end{aligned}\tag{6.3}
$$

(from (3.9))

(6.4)

Roughly speaking, Monte Carlo methods use an estimate of (6.3) as a target, whereas DP methods use an estimate of (6.4) as a target. The Monte Carlo target is an estimate because the expected value in (6.3) is not known; a sample return is used in place of the real expected return. The $\mathrm { D P }$ target is an estimate not because of the expected values, which are assumed to be completely provided by a model of the environment, but because $v _ { \pi } ( S _ { t + 1 } )$ is not known and the current estimate, $V ( S _ { t + 1 } )$ , is used instead. The TD target is an estimate for both reasons: it samples the expected values in (6.4) and it uses the current estimate V instead of the true $v _ { \pi }$ . Thus, TD methods combine the sampling of