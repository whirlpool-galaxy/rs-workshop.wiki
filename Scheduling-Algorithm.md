## Participant-and-Room Scheduling
1. Initialise workshop room assignment with smallest valid room. 
2. For each participant from random participants queue.
    1. Optimize $\max s = \sum_{wt}b_{wt}p_w$ with priority $p_w$ for workshop $w$ and $b_{wt} \in \mathbb{B}$ where $t$ is the timeslot of $w$. If $b_{wt}$ is true, the participant is assigned $w$ in slot $t$. The following constraints must be true: $b_{wt}$ must be $0$ if the $w_t$ has a capacity of $0$ and cannot be increased any more, $\forall w \sum_t b_{wt} \leq 1$ and $\forall t \sum_w b_{wt} = 1$.
    2. Try to assign participants, if a room has no capacity try to reallocate room. If reallocation not possible set $b_{wt} = 0$ and go to *i*.