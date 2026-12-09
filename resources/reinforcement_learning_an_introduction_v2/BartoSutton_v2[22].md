| A | $\mathbf { A } \doteq \mathbb { E } \Big [ \mathbf { x } _ { t } \big ( \mathbf { x } _ { t } - \gamma \mathbf { x } _ { t + 1 } \big ) ^ { \top } \Big ]$ $d \times d$ matrix |
| --- | --- |
| b | d-dimensional vector $\mathbf { b } \doteq \mathbb { E } [ R _ { t + 1 } \mathbf { x } _ { t } ]$ |
| WTD | $\mathbf { w } _ { \mathrm { T D } } \doteq \mathbf { A } ^ { - 1 } \mathbf { b }$ (a d-vector, Section 9.4) TD fixed point |
| I | identity matrix |
| P | $\| \mathfrak { S } \| \times \| \mathfrak { S } \|$ matrix of state-transition probabilities under π |
| D | $\| \mathfrak { S } \| \times \| \mathfrak { S } \|$ diagonal matrix with on its diagonal $\mu$ |
| x | $\| \mathbb { S } \| \times d$ $\mathbf { x } ( s )$ as its rows matrix with the |
| $\bar { \delta } _ { \mathbf { w } } ( s )$ | Bellman error (expected TD error) for at state s (Section 11.4) $v _ { \mathbf { w } }$ |
| $\overline { { \delta } } _ { \mathbf { w } }$ , BE | $\bar { \delta } _ { \mathbf { w } } ( s )$ Bellman error vector, with components |
| VE(w) | $\overline { { \operatorname { V E } } } ( \mathbf { w } ) \doteq \left\\\| v _ { \mathbf { w } } - v _ { \pi } \right\\\| _ { \mu } ^ { 2 }$ (Section 9.2) mean square value error |
| BE(w) | $\overline { { \operatorname { B E } } } ( \mathbf { w } ) \doteq \left\\\| \bar { \delta } _ { \mathbf { w } } \right\\\| _ { \mu } ^ { 2 }$ mean square Bellman error |
| PBE(w) | $\overrightarrow { \operatorname { P B E } } ( \mathbf { w } ) \doteq \left\\\| \Pi \bar { \delta } _ { \mathbf { w } } \right\\\| _ { \mu } ^ { 2 }$ mean square projected Bellman error |
| TDE(w) | $\overline { { \operatorname { T D E } } } ( \mathbf { w } ) \doteq \mathbb { E } _ { b } \big [ \rho _ { t } \dot { \delta } _ { t } ^ { 2 } \big ]$ (Section 11.5) mean square temporal-difference error |
| RE(w) | mean square return error (Section 11.6) |