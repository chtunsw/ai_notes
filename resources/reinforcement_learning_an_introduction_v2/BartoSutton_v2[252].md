<div class="docvortex-algorithm" style="white-space: pre-wrap; font-family:monospace;">
LSTD for estimating $0 = 0 . 0 5 \times 0 . 0 5 = 0 . 0 5 \times 0 . 0 5$ version)
Input: feature representation $\mathbf { x } : \mathcal { S } ^ { + } \rightarrow \mathbb { R } ^ { d }$ such that $\mathbf { x } ( t e r m i n a l ) = \mathbf { 0 }$
Algorithm parameter: small $\varepsilon &gt; 0$
$\widehat { \mathbf { A } ^ { - 1 } } \leftarrow \varepsilon ^ { - 1 } \mathbf { I }$ $\mathrm { ~ A ~ } d \times d$ matrix
$\mathbf { \hat { b } } \leftarrow \mathbf { 0 }$ A d-dimensional vector
bLoop for each episode:
Initialize $S ; \mathbf { x } \leftarrow \mathbf { x } ( S )$
Loop for each step of episode:
Choose and take action $A \sim \pi ( \cdot | S )$ observe $R , S ^ { \prime } ;   \mathbf { x } ^ { \prime } \leftarrow \mathbf { x } ( S ^ { \prime } )$
$\mathbf { v } \leftarrow \widehat { \mathbf { A } ^ { - 1 } } _ { \cdot } ^ { \top } ( \mathbf { x } - \gamma \mathbf { x } ^ { \prime } )$
$\widehat { \mathbf { A } ^ { - 1 } } \leftarrow \widehat { \mathbf { A } ^ { - 1 } } - \big ( \widehat { \mathbf { A } ^ { - 1 } } \mathbf { x } \big ) \mathbf { v } ^ { \top } / \big ( 1 + \mathbf { v } ^ { \top } \mathbf { x } \big )$
$\widehat { \mathbf { b } } \gets \widehat { \mathbf { b } } + R \mathbf { x }$
$\mathbf { w } \gets \widehat { \mathbf { A } ^ { - 1 } } \widehat { \mathbf { b } }$
$S \leftarrow S ^ { \prime } ;   \mathbf { x } \leftarrow \mathbf { x } ^ { \prime }$
until $S ^ { \prime }$ is terminal
</div>

## 9.9 Memory-based Function Approximation

So far we have discussed the parametric approach to approximating value functions. In this approach, a learning algorithm adjusts the parameters of a functional form intended to approximate the value function over a problem’s entire state space. Each update, $s \mapsto g ,$ is a training example used by the learning algorithm to change the parameters with the aim of reducing the approximation error. After the update, the training example can be discarded (although it might be saved to be used again). When an approximate value of a state (which we will call the query state) is needed, the function is simply evaluated at that state using the latest parameters produced by the learning algorithm.

Memory-based function approximation methods are very di↵erent. They simply save training examples in memory as they arrive (or at least save a subset of the examples) without updating any parameters. Then, whenever a query state’s value estimate is needed, a set of examples is retrieved from memory and used to compute a value estimate for the query state. This approach is sometimes called lazy learning because processing training examples is postponed until the system is queried to provide an output.

Memory-based function approximation methods are prime examples of nonparametric methods. Unlike parametric methods, the approximating function’s form is not limited to a fixed parameterized class of functions, such as linear functions or polynomials, but is instead determined by the training examples themselves, together with some means for combining them to output estimated values for query states. As more training examples accumulate in memory, one expects nonparametric methods to produce increasingly accurate approximations of any target function.