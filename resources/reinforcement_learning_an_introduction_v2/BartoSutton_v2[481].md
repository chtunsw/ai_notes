## Chapter 17

## Frontiers

In this final chapter we touch on some topics that are beyond the scope of this book but that we see as particularly important for the future of reinforcement learning. Many of these topics bring us beyond what is reliably known, and some bring us beyond the MDP framework.

## 17.1 General Value Functions and Auxiliary Tasks

Over the course of this book, our notion of value function has become quite general. With o↵-policy learning we allowed a value function to be conditional on an arbitrary target policy. Then in Section 12.8 we generalized discounting to a termination function $\gamma : \mathcal { S } \mapsto [ 0 , 1 ]$ , so that a di↵erent discount rate could be applied at each time step in determining the return (12.17). This allowed us to express predictions about how much reward we will get over an arbitrary, state-dependent horizon. The next, and perhaps final, step is to generalize beyond rewards to permit predictions about arbitrary signals. Rather than predicting the sum of future rewards, we might predict the sum of the future values of a sound or color sensation, or of an internal, highly processed signal such as another prediction. Whatever signal is added up in this way in a value-function-like prediction, we call it the cumulant of that prediction. We formalize it in a cumulant signal $C _ { t } \in \mathbb { R }$ . Using this, a general value function, or GVF, is written

$$
v _ { \pi , \gamma , C } ( s ) = \mathbb { E } \Biggl [ \sum _ { k = t } ^ { \infty } \left( \prod _ { i = t + 1 } ^ { k } \gamma ( S _ { i } ) \right) C _ { k + 1 } \Bigg | S _ { t } \mathop { = } s , A _ { t : \infty } \mathop { \sim } \pi \Biggr ] \: .\tag{17.1}
$$

As with conventional value functions (such as $v _ { \pi }$ or $q _ { * } )$ this is an ideal function that we seek to approximate with a parameterized form, which we might continue to denote $\hat { v } ( s ,   \mathbf { w } )$ , although of course there would have to be a di↵erent w for each prediction, that is, for each choice of $\pi ,   \gamma ,$ and C. Because a GVF has no necessary connection to reward, it is perhaps a misnomer to call it a value function. One could simply call it a prediction or, to make it more distinctive, a forecast (Ring, in preparation). Whatever it is called, it