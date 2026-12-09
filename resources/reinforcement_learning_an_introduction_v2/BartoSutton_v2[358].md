To complete the example we need only give a form for these approximators. For this we divide the policy’s parameter vector into two parts, $\pmb { \theta } = [ \pmb { \theta } _ { \mu } , \pmb { \theta } _ { \sigma } ] ^ { \top }$ , one part to be used for the approximation of the mean and one part for the approximation of the standard deviation. The mean can be approximated as a linear function. The standard deviation must always be positive and is better approximated as the exponential of a linear function. Thus

$$
\mu ( s , \mathbf { \theta } ) \doteq \mathbf { \theta _ { \mu } } ^ { \top } \mathbf { x } _ { \mu } ( s ) \quad \mathrm { ~ a n d ~ } \quad \sigma ( s , \mathbf { \theta } ) \doteq \exp \Bigl ( \mathbf { \theta _ { \sigma } } ^ { \top } \mathbf { x } _ { \sigma } ( s ) \Bigr )   ,\tag{13.20}
$$

where $\mathbf { x } _ { \mu } ( s )$ and $\mathbf { x } _ { \sigma } ( s )$ are state feature vectors perhaps constructed by one of the methods described in Chapter 9. With these definitions, all the algorithms described in the rest of this chapter can be applied to learn to select real-valued actions.

Exercise $I \mathcal { B } . \not { I }$ Show that for the gaussian policy parameterization (13.19) the eligibility vector has the following two parts:

$$
\nabla \operatorname { l n } \pi ( a | s , \pmb { \theta } _ { \mu } ) = \frac { \nabla \pi ( a | s , \pmb { \theta } _ { \mu } ) } { \pi ( a | s , \pmb { \theta } ) } = \frac { 1 } { \sigma ( s , \pmb { \theta } ) ^ { 2 } } \big ( a - \mu ( s , \pmb { \theta } ) \big ) \mathbf { x } _ { \mu } ( s ) , \mathrm { a n d }
$$

$$
\nabla \operatorname { l n } \pi ( a | s , \mathbf { \theta } _ { \sigma } ) = \frac { \nabla \pi ( a | s , \mathbf { \theta } _ { \sigma } ) } { \pi ( a | s , \mathbf { \theta } ) } = \left( \frac { \big ( a - \mu ( s , \mathbf { \theta } ) \big ) ^ { 2 } } { \sigma ( s , \mathbf { \theta } ) ^ { 2 } } - 1 \right) \mathbf { x } _ { \sigma } ( s ) .
$$

Exercise 13.5 A Bernoulli-logistic unit is a stochastic neuron-like unit used in some ANNs (Section 9.6). Its input at time t is a feature vector $\mathbf { x } ( S _ { t } )$ ; its output, $A _ { t } ,$ is a random variable having two values, 0 and 1, with $\operatorname* { P r } \{ A _ { t } = 1 \} = P _ { t }$ and $\operatorname* { P r } \{ A _ { t } = 0 \} = 1 - P _ { t }$ (the Bernoulli distribution). Let $h ( s , 0 , \pmb { \theta } )$ and $h ( s , 1 , \pmb { \theta } )$ be the preferences in state s for the unit’s two actions given policy parameter ✓. Assume that the di↵erence between the action preferences is given by a weighted sum of the unit’s input vector, that is, assume that $h ( s , 1 , \pmb { \theta } ) - h ( s , 0 , \pmb { \theta } ) = \pmb { \theta } ^ { \top } \mathbf { x } ( s )$ , where ✓ is the unit’s weight vector.

(a) Show that if the exponential soft-max distribution (13.2) is used to convert action preferences to policies, then $P _ { t } = \pi ( 1 | S _ { t } , \mathbf { \theta } _ { t } ) = 1 / ( 1 + \widetilde { \operatorname { e x p } } ( - \mathbf { \theta } _ { t } ^ { \top } \mathbf { x } ( S _ { t } ) ) )$ (the logistic function).

(b) What is the Monte-Carlo REINFORCE update of $\theta _ { t }$ to $\theta _ { t + 1 }$ upon receipt of return $G _ { t } ?$

(c) Express the eligibility r ln $\pi ( a | s , \pmb { \theta } )$ for a Bernoulli-logistic unit, in terms of $a ,   \mathbf { x } ( s )$ and $\pi ( a | s , \pmb { \theta } )$ by calculating the gradient.

Hint: separately for each action compute the derivative of the logarithm first with respect to $P _ { t } = \pi ( a | s , \pmb { \theta } _ { t } )$ , combine the two results into one expression that depends on a and $P _ { t } .$ and then use the chain rule, noting that the derivative of the logistic function $f ( x )$ i s $f(x)(1 - f(x))$ . ⇤