Sub<u>stitu</u>ting these expectations for the three factors in our expression for the gradient of the PBE, we get

$$
\nabla \overline { { \operatorname { P B E } } } ( \mathbf { w } ) = 2 \mathbb { E } \big [ \rho _ { t } ( \gamma \mathbf { x } _ { t + 1 } - \mathbf { x } _ { t } ) \mathbf { x } _ { t } ^ { \top } \big ] \operatorname { \mathbb { E } } \big [ \mathbf { x } _ { t } \mathbf { x } _ { t } ^ { \top } \big ] ^ { - 1 } \operatorname { \mathbb { E } } [ \rho _ { t } \delta _ { t } \mathbf { x } _ { t } ] \thinspace .\tag{11.27}
$$

It might not be obvious that we have made any progress by writing the gradient in this form. It is a product of three expressions and the first and last are not independent. They both depend on the next feature vector $\mathbf { x } _ { t + 1 }$ ; we cannot simply sample both of these expectations and then multiply the samples. This would give us a biased estimate of the gradient just as in the naive residual-gradient algorithm.

Another idea would be to estimate the three expectations separately and then combine them to produce an unbiased estimate of the gradient. This would work, but would require a lot of computational resources, particularly to store the first two expectations, which are $d \times d$ matrices, and to compute the inverse of the second. This idea can be improved. If two of the three expectations are estimated and stored, then the third could be sampled and used in conjunction with the two stored quantities. For example, you could store estimates of the second two quantities (using the increment inverse-updating techniques in Section 9.8) and then sample the first expression. Unfortunately, the overall algorithm would still be of quadratic complexity (of order $O ( d ^ { 2 } ) )$

The idea of storing some estimates separately and then combining them with samples is a good one and is also used in Gradient-TD methods. Gradient-TD methods estimate and store the product of the second two factors in (11.27). These factors are a $d \times d$ matrix and a d-vector, so their product is just a d-vector, like w itself. We denote this second learned vector as v:

$$
\mathbf { v } \approx \mathbb { E } \big [ \mathbf { x } _ { t } \mathbf { x } _ { t } ^ { \top } \big ] ^ { - 1 } \mathbb { E } [ \rho _ { t } \delta _ { t } \mathbf { x } _ { t } ] \thinspace .\tag{11.28}
$$

This form is familiar to students of linear supervised learning. It is the solution to a linear least-squares problem that tries to approximate $\rho _ { t } \delta _ { t }$ from the features. The standard SGD method for incrementally finding the vector v that minimizes the expected squared error $\left( \mathbf { v } ^ { \top } \mathbf { x } _ { t } - \rho _ { t } \delta _ { t } \right) ^ { 2 }$ is known as the Least Mean Square (LMS) rule (here augmented with an importance sampling ratio):

$$
\mathbf { v } _ { t + 1 } \doteq \mathbf { v } _ { t } + \beta \rho _ { t } \left( \delta _ { t } - \mathbf { v } _ { t } ^ { \top } \mathbf { x } _ { t } \right) \mathbf { x } _ { t } ,
$$

where $\beta > 0$ is another step-size parameter. We can use this method to e↵ectively achieve (11.28) with $O ( d )$ storage and per-step computation.

Given a stored estimate $\mathbf { v } _ { t }$ approximating (11.28), we can update our main parameter vector $\mathbf { w } _ { t }$ using SGD methods based on (11.27). The simplest such rule is

$$
\mathbf { w } _ { t + 1 } = \mathbf { w } _ { t } - \frac { 1 } { 2 } \alpha \nabla \overline { { \operatorname { P B E } } } ( \mathbf { w } _ { t } )\tag{the general SGD rule}
$$

$$
= \mathbf { w } _ { t } - \frac { 1 } { 2 } \alpha 2 \mathbb { E } \big [ \rho _ { t } ( \gamma \mathbf { x } _ { t + 1 } - \mathbf { x } _ { t } ) \mathbf { x } _ { t } ^ { \top } \big ] \mathbb { E } \big [ \mathbf { x } _ { t } \mathbf { x } _ { t } ^ { \top } \big ] ^ { - 1 } \mathbb { E } [ \rho _ { t } \delta _ { t } \mathbf { x } _ { t } ]\tag{from (11.27)}
$$

$$
= \mathbf { w } _ { t } + \alpha \mathbb { E } \big [ \rho _ { t } ( \mathbf { x } _ { t } - \gamma \mathbf { x } _ { t + 1 } ) \mathbf { x } _ { t } ^ { \top } \big ] \mathbb { E } \big [ \mathbf { x } _ { t } \mathbf { x } _ { t } ^ { \top } \big ] ^ { - 1 } \mathbb { E } [ \rho _ { t } \delta _ { t } \mathbf { x } _ { t } ]\tag{11.29}
$$

$$
\approx \mathbf { w } _ { t } + \alpha \mathbb { E } \big [ \rho _ { t } ( \mathbf { x } _ { t } - \gamma \mathbf { x } _ { t + 1 } ) \mathbf { x } _ { t } ^ { \top } \big ] \: \mathbf { v } _ { t }\tag{based on (11.28)}
$$

$$
\approx \mathbf { w } _ { t } + \alpha \rho _ { t } \left( \mathbf { x } _ { t } - \gamma \mathbf { x } _ { t + 1 } \right) \mathbf { x } _ { t } ^ { \top } \mathbf { v } _ { t } .\tag{sampling}
$$