following the existing policy, ⇡. The value of this way of behaving is

$$
\begin{array} { l l l } { q _ { \pi } ( s , a ) } & { \doteq } & { \mathbb { E } [ R _ { t + 1 } + \gamma v _ { \pi } ( S _ { t + 1 } ) | S _ { t } { = } s , A _ { t } { = } a ] } \\ { } & { = } & { \displaystyle \sum _ { s ^ { \prime } , r } p ( s ^ { \prime } , r \lfloor s , a ) \Big [ r + \gamma v _ { \pi } ( s ^ { \prime } ) \Big ] . } \\ \end{array}\tag{4.6}
$$

The key criterion is whether this is greater than or less than $v _ { \pi } ( s )$ . If it is greater—that is, if it is better to select a once in s and thereafter follow ⇡ than it would be to follow $\pi$ all the time—then one would expect it to be better still to select a every time s is encountered, and that the new policy would in fact be a better one overall.

That this is true is a special case of a general result called the policy improvement theorem. Let ⇡ and $\pi ^ { \prime }$ be any pair of deterministic policies such that, for all $s \in \mathbb { S }$

$$
q _ { \pi } ( s , \pi ^ { \prime } ( s ) ) \geq v _ { \pi } ( s ) .\tag{4.7}
$$

Then the policy $\pi ^ { \prime }$ must be as good as, or better than, ⇡. That is, it must obtain greater or equal expected return from all states $s \in \mathbb { S }$ :

$$
v _ { \pi ^ { \prime } } ( s ) \geq v _ { \pi } ( s ) .\tag{4.8}
$$

Moreover, if there is strict inequality of (4.7) at any state, then there must be strict inequality of (4.8) at that state. This result applies in particular to the two policies that we considered in the previous paragraph, an original deterministic policy, ⇡, and a changed policy, $\pi ^ { \prime }$ , that is identical to ⇡ except that $\pi ^ { \prime } ( s ) = a \neq \pi ( s )$ . Obviously, (4.7) holds at all states other than s. Thus, if $q _ { \pi } ( s , a )   >   v _ { \pi } ( s )$ , then the changed policy is indeed better than $\pi .$

The idea behind the proof of the policy improvement theorem is easy to understand. Starting from (4.7), we keep expanding the $q _ { \pi }$ side with (4.6) and reapplying (4.7) until we get $v _ { \pi ^ { \prime } } ( s )$

$$
\begin{aligned} { v _ { \pi } ( s ) } & { { } \leq q _ { \pi } ( s , \pi ^ { \prime } ( s ) ) } \\ { } & { { } = \mathbb { E } [ R _ { t + 1 } + \gamma v _ { \pi } ( S _ { t + 1 } ) \mid S _ { t } { = } s , A _ { t } { = } \pi ^ { \prime } ( s ) ] } \\ { } & { { } = \mathbb { E } _ { \pi ^ { \prime } } [ R _ { t + 1 } + \gamma v _ { \pi } ( S _ { t + 1 } ) \mid S _ { t } { = } s ] } \\ { } & { { } \leq \mathbb { E } _ { \pi ^ { \prime } } [ R _ { t + 1 } + \gamma q _ { \pi } ( S _ { t + 1 } , \pi ^ { \prime } ( S _ { t + 1 } ) ) \mid S _ { t } { = } s ] } \\ { } & { { } = \mathbb { E } _ { \pi ^ { \prime } } [ R _ { t + 1 } + \gamma \mathbb { E } _ { \pi ^ { \prime } } [ R _ { t + 2 } + \gamma v _ { \pi } ( S _ { t + 2 } ) | S _ { t + 1 } , A _ { t + 1 } { = } \pi ^ { \prime } ( S _ { t + 1 } ) ] \mid S _ { t } { = } s ] } \\ { } & { { } = \mathbb { E } _ { \pi ^ { \prime } } [ R _ { t + 1 } + \gamma R _ { t + 2 } + \gamma ^ { 2 } v _ { \pi } ( S _ { t + 2 } ) \mid S _ { t } { = } s ] } \\ { } & { { } \leq \mathbb { E } _ { \pi ^ { \prime } } [ R _ { t + 1 } + \gamma R _ { t + 2 } + \gamma ^ { 2 } R _ { t + 3 } + \gamma ^ { 3 } v _ { \pi } ( S _ { t + 3 } ) \mid S _ { t } { = } s ] } \\ { } & { { } \vdots } \\ { } & { { } \leq \mathbb { E } _ { \pi ^ { \prime } } [ R _ { t + 1 } + \gamma R _ { t + 2 } + \gamma ^ { 2 } R _ { t + 3 } + \gamma ^ { 3 } R _ { t + 4 } + \cdots \mid S _ { t } { = } s ] } \\ { } & { { } = v _ { \pi ^ { \prime } } ( s ) . } \\ \end{aligned}\tag{by (4.6)}
$$

(by (4.7))

So far we have seen how, given a policy and its value function, we can easily evaluate a change in the policy at a single state to a particular action. It is a natural extension