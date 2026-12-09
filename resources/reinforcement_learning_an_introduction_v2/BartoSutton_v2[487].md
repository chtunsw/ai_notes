Second, we can recover the idea of state as used in this book from the sequence of observations and actions. Let us use the word history, and the notation $H _ { t }$ , for an initial portion of the trajectory up to an observation: $H _ { t } \doteq A _ { 0 } , O _ { 1 } , \ldots , A _ { t - 1 } , O _ { t }$ . The history represents the most that we can know about the past without looking outside of the data stream (because the history is the whole past data stream). Of course, the history grows with t and can become large and unwieldy. The idea of state is that of some compact summary of the history that is as useful as the actual history for predicting the future. Let us be clear about exactly what this means. To be a summary of the history, the state must be a function of history, $S _ { t } = f ( H _ { t } )$ , and to be as useful for predicting the future as the whole history, it must have what is known as the Markov property. Formally, this is a property of the function $f .$ A function f has the Markov property if and only if any two histories h and $h ^ { \prime }$ that are mapped by $f$ to the same state $( f ( h )   =   f ( h ^ { \prime } ) )$ also have the same probabilities for their next observation,

$$
f ( h ) = f ( h ^ { \prime } ) \quad \Rightarrow \quad \operatorname* { P r } \{ O _ { t + 1 } { = } o | H _ { t } { = } h , A _ { t } { = } a \} = \operatorname* { P r } \{ O _ { t + 1 } { = } o | H _ { t } { = } h ^ { \prime } , A _ { t } { = } a \} ,\tag{17.5}
$$

for all $o \in \mathcal { O }$ and $a \in \mathcal { A }$ . If f is Markov, then $S _ { t } = f ( H _ { t } )$ is a state as we have used the term in this book. Let us henceforth call it a Markov state to distinguish it from states that are summaries of the history but fall short of the Markov property (which we will consider shortly).

A Markov state is a good basis for predicting the next observation (17.5) but, more importantly, it is also a good basis for predicting or controlling anything. For example, let a test be any specific sequence of alternating actions and observations that might occur in the future. For example, a three-step test is denoted $\tau = a _ { 1 } \mathit { o } _ { 1 } \mathit { a } _ { 2 } , o _ { 2 } , a _ { 3 } , o _ { 3 }$ . The probability of this test given a specific history h is defined as

$$
p ( \tau | h ) \doteq \operatorname* { P r } \{ O _ { t + 1 } { = } o _ { 1 } , O _ { t + 2 } { = } o _ { 2 } , O _ { t + 3 } { = } o _ { 3 } \mid H _ { t } { = } h , A _ { t } { = } a _ { 1 } , A _ { t + 1 } { = } a _ { 2 } , A _ { t + 2 } { = } a _ { 3 } \} .\tag{17.6}
$$

If f is Markov and h and $h ^ { \prime }$ are any two histories that map to the same state under $f ,$ then for any test $\tau$ of any length, its probabilities given the two histories must also be the same:

$$
f ( h ) = f ( h ^ { \prime } ) \Rightarrow p ( \tau | h ) = p ( \tau | h ^ { \prime } ) .\tag{17.7}
$$

In other words, a Markov state summarizes all the information in the history necessary for determining any test’s probability. In fact, it summarizes all that is necessary for making any prediction, including any GVF, and for behaving optimally (if f is Markov, then there is always a deterministic function $\pi$ such that choosing $A _ { t }   \doteq   \pi ( f ( H _ { t } ) )$ i s optimal).

The third step in extending reinforcement learning to partial observability is to deal with certain computational considerations. In particular, we want the state to be a compact summary of the history. For example, the identity function completely satisfies the conditions for a Markov $f ,$ but would nevertheless be of little use because the corresponding state $S _ { t }   =   H _ { t }$ would grow with time and become unwieldy, as mentioned earlier, but more fundamentally because it would never recur; the agent would never