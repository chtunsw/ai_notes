## Summary of Notation

Capital letters are used for random variables, whereas lower case letters are used for the values of random variables and for scalar functions. Quantities that are required to be real-valued vectors are written in bold and in lower case (even if random variables). Matrices are bold capitals.

$\doteq$ equality relationship that is true by definition

$\approx$ approximately equal

$\propto$ proportional to

$\operatorname* { P r } \{ X   =   x \}$ probability that a random variable X takes on the value x

$X \sim p$ random variable X selected from distribution $p ( x ) \doteq \operatorname* { P r } \{ X   =   x \}$

$\mathbb { E } [ X ]$ expectation of a random variable X, i.e., $\textstyle \mathbb { E } [ X ] \doteq \sum _ { x } p ( x ) x$

$\operatorname { a r g m a x } _ { a } f ( a )$ a value of a at which $f ( a )$ takes its maximal value

$\ln x$ natural logarithm of x

$e ^ { x }$ the base of the natural logarithm, $e \approx 2 . 7 1 8 2 8 .$ , carried to power $x ;   e ^ { \ln x } = x$

$\mathbb { R }$ set of real numbers

$f : { \mathcal { X } } \to { \mathcal { Y } }$ function f from elements of set X to elements of set Y

$\leftarrow$ assignment

$( a , b ]$ the real interval between a and b including b but not including a

$\varepsilon$ probability of taking a random action in an "-greedy policy

$\alpha , \beta$ step-size parameters

$\gamma$ discount-rate parameter

$\lambda$ decay-rate parameter for eligibility traces

$\mathbb { I } _ { p r e d i c a t e }$ indicator function $( \mathbb { 1 } _ { \mathit { p r e d i c a t e } } \doteq 1$ if the predicate is true, else 0)

In a multi-arm bandit problem:

$k$ number of actions (arms)

$t$ discrete time step or play number

$q _ { * } ( a )$ true value (expected reward) of action a

$Q _ { t } ( a )$ estimate at time t of $q _ { * } ( a )$

$N _ { t } ( a )$ number of times action a has been selected up prior to time t

$H _ { t } ( a )$ learned preference for selecting action a at time t

$\pi _ { t } ( a )$ probability of selecting action a at time t

$\bar { R } _ { t }$ estimate at time t of the expected reward given $\pi _ { t }$