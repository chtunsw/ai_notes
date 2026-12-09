steps. First we take a closer look at the exact performance gradient:

$$
\begin{aligned} { \frac { \partial \mathbb { E } [ R _ { t } ] } { \partial H _ { t } ( a ) } } & { { } = \frac { \partial } { \partial H _ { t } ( a ) } \left[ \sum _ { x } \pi _ { t } ( x ) q _ { * } ( x ) \right] } \\ { } & { { } = \sum _ { x } q _ { * } ( x ) \frac { \partial \pi _ { t } ( x ) } { \partial H _ { t } ( a ) } } \\ { } & { { } = \sum _ { x } \big ( q _ { * } ( x ) - B _ { t } \big ) \frac { \partial \pi _ { t } ( x ) } { \partial H _ { t } ( a ) } , } \\ \end{aligned}
$$

where $B _ { t } ,$ called the baseline , can be any scalar that does not depend on x. We can include a baseline here without changing the equality because the gradient sums to zero over all the actions, $\begin{array} { r } { \sum _ { x } \frac { \partial \pi _ { t } ( x ) } { \partial H _ { t } ( a ) } = 0 \mathrm { ~ a s ~ } H _ { t } ( a ) } \end{array}$ is changed, some actions probabilities go up and some go down, but the sum of the changes must be zero because the sum of the probabilities is always one.

Next we multiply each term of the sum by $\pi _ { t } ( x ) / \pi _ { t } ( x )$ :

$$
\frac { \partial \mathbb { E } [ R _ { t } ] } { \partial H _ { t } ( a ) } = \sum _ { x } \pi _ { t } ( x ) \big ( q _ { * } ( x ) - B _ { t } \big ) \frac { \partial \pi _ { t } ( x ) } { \partial H _ { t } ( a ) } / \pi _ { t } ( x ) .
$$

The equation is now in the form of an expectation, summing over all possible values x of the random variable $A _ { t } ,$ then multiplying by the probability of taking those values. Thus:

$$
\begin{aligned} { } & { { } = \mathbb { E } \bigg [ \big ( q _ { * } ( A _ { t } ) - B _ { t } \big ) \frac { \partial \pi _ { t } ( A _ { t } ) } { \partial H _ { t } ( a ) } / \pi _ { t } ( A _ { t } ) \bigg ] } \\ { } & { { } = \mathbb { E } \bigg [ \big ( R _ { t } - \bar { R } _ { t } \big ) \frac { \partial \pi _ { t } ( A _ { t } ) } { \partial H _ { t } ( a ) } / \pi _ { t } ( A _ { t } ) \bigg ] \: , } \\ \end{aligned}
$$

where here we have chosen the baseline $B _ { t } = \bar { R } _ { t }$ and substituted $R _ { t }$ for $q _ { * } ( A _ { t } )$ , which is permitted because $\mathbb { E } [ R _ { t } | A _ { t } ] \: = \: q _ { * } ( A _ { t } )$ Shortly we will establish that $\begin{array} { r } { \frac { \partial \pi _ { t } ( x ) } { \partial H _ { t } ( a ) }   =   \pi _ { t } ( x ) \big ( \mathbb { 1 } _ { a = x }   -   \pi _ { t } ( a ) \big ) } \end{array}$ where $\mathbb { 1 } _ { a = x }$ is defined to be 1 if $a = x$ else 0. Assuming that for now, we have

$$
\begin{aligned} { } & { { } = \mathbb { E } \big [ \big ( R _ { t } - \bar { R } _ { t } \big ) \pi _ { t } ( A _ { t } ) \big ( \mathbb { 1 } _ { a = A _ { t } } - \pi _ { t } ( a ) \big ) / \pi _ { t } ( A _ { t } ) \big ] } \\ { } & { { } = \mathbb { E } \big [ \big ( R _ { t } - \bar { R } _ { t } \big ) \big ( \mathbb { 1 } _ { a = A _ { t } } - \pi _ { t } ( a ) \big ) \big ] \: . } \\ \end{aligned}
$$

Recall that our plan has been to write the performance gradient as an expectation of something that we can sample on each step, as we have just done, and then update on each step proportional to the sample. Substituting a sample of the expectation above for the performance gradient in (2.13) yields:

$$
H _ { t + 1 } ( a ) = H _ { t } ( a ) + \alpha \big ( R _ { t } - \bar { R } _ { t } \big ) \big ( \mathbb { 1 } _ { a = A _ { t } } - \pi _ { t } ( a ) \big ) , \qquad \mathrm { f o r ~ a l l ~ } a ,
$$

which you may recognize as being equivalent to our original algorithm (2.12).