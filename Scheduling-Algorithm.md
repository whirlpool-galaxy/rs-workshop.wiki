## Room Scheduling
1. Group participants by their most prioritised workshop $w$.
2. Get number of participants in each group $d_w$
3. Calculate $s_{rw} = |c_r-d_w|$, with $c_r$ being the capacity of a room $r$, for each possible workshop-room combination in a timeslot.
4. For each timeslot optimise $\min s = \sum_{rw}b_{rw} s_{rw}$ with $b_{rw} \in \mathbb{B}$. If $b_{rw}$ is $1$ workshop $w$ is assigned room $r$. The following constraints must be true: 
$\forall r \sum_{w}b_{rw} \leq 1$
and $\forall w \sum_{r}b_{rw} = 1$.

## Participant Scheduling
1. Get capacities for each workshop-timeslot-combination.
2. For each participant:
    1. Optimize $\max s = \sum_{wt}b_{wt}p_w$ with priority $p_w$ for workshop $w$ and $b_{wt} \in \mathbb{B}$ where $t$ is the timeslot of $w$. If $b_{wt}$ is true, the participant is assigned $w$ in slot $t$. The following constraints must be true: $b_{wt}$ must be $0$ if the $w_t$ has a capacity of $0$, $\forall w \sum_t b_{wt} \leq 1$ and $\forall t \sum_w = 1$.
    2. Update capacities of workshop-timeslot-combinations.