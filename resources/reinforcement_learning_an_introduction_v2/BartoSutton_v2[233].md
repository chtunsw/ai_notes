take more complex interactions into account. Such feature vectors enable approximations as arbitrary quadratic functions of the state numbers—even though the approximation is still linear in the weights that have to be learned. Generalizing this example from two to k numbers, we can represent highly-complex interactions among a problem’s state dimensions:

Suppose each state s corresponds to k numbers, $s _ { 1 } , \: s _ { 2 } , \: . . . , \: s _ { k }$ , with each $s _ { i } \in \mathbb { R }$ For this k-dimensional state space, each order-n polynomial-basis feature $x _ { i }$ can be written as

$$
x _ { i } ( s ) = \Pi _ { j = 1 } ^ { k } s _ { j } ^ { c _ { i , j } } ,\tag{9.17}
$$

where each $c _ { i , j }$ is an integer in the set $\{ 0 , 1 , \ldots , n \}$ for an integer $n \geq 0$ These features make up the order-n polynomial basis for dimension $k ,$ which contains $( n + 1 ) ^ { k }$ di↵erent features.

Higher-order polynomial bases allow for more accurate approximations of more compli cated functions. But because the number of features in an order-n polynomial basis grows exponentially with the dimension k of the natural state space $( { \mathrm { i f ~ } } n   >   0 )$ , it is generally necessary to select a subset of them for function approximation. This can be done using prior beliefs about the nature of the function to be approximated, and some automated selection methods developed for polynomial regression can be adapted to deal with the incremental and nonstationary nature of reinforcement learning.

Exercise 9.2 Why does (9.17) define $( n + 1 ) ^ { k }$ distinct features for dimension k? ⇤ Exercise 9.3 What n and $c _ { i , j }$ produce the feature vectors $\mathbf { x } ( s ) = ( 1 , s _ { 1 } , s _ { 2 } , s _ { 1 } s _ { 2 } , s _ { 1 } ^ { 2 } , s _ { 2 } ^ { 2 } ,$ , $\begin{array} { r l } { s _ { 1 } s _ { 2 } ^ { 2 } , s _ { 1 } ^ { 2 } s _ { 2 } , s _ { 1 } ^ { 2 } s _ { 2 } ^ { 2 } ) ^ { \top } ? } \\ \end{array}$ ⇤

## 9.5.2 Fourier Basis

Another linear function approximation method is based on the time-honored Fourier series, which expresses periodic functions as weighted sums of sine and cosine basis functions (features) of di↵erent frequencies. (A function f is periodic if $f ( x ) = f ( x + \tau )$ for all x and some period ⌧ .) The Fourier series and the more general Fourier transform are widely used in applied sciences in part because if a function to be approximated is known, then the basis function weights are given by simple formulae and, further, with enough basis functions essentially any function can be approximated as accurately as desired. In reinforcement learning, where the functions to be approximated are unknown, Fourier basis functions are of interest because they are easy to use and can perform well in a range of reinforcement learning problems.

First consider the one-dimensional case. The usual Fourier series representation of a function of one dimension having period ⌧ represents the function as a linear combination of sine and cosine functions that are each periodic with periods that evenly divide ⌧ (in other words, whose frequencies are integer multiples of a fundamental frequency $1 / \tau )$ But if you are interested in approximating an aperiodic function defined over a bounded interval, then you can use these Fourier basis features with ⌧ set to the length the interval.