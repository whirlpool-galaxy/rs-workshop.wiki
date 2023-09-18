This algorithm must be deterministic.

1. For each timeslot
    1. Create bucket for every workshop in that timeslot and initialise it with participants according to their priority. Keep workshop duplication in mind.
    2. Create for each workshop a bucket of possible rooms at this timeslot.
    3. Preliminary assign rooms with the shortest distance $d = \left| \text{number of participants with highest priority} - \text{room capacity} \right|$.
    4. Check for room duplication.
    5. Resolve room duplication.
    6. Assign Rooms.
    7. Rebalance Buckets.

### Bucket Rebalancing

- Participants that were rebalanced bevor (aka don't get their highest priority) are less likely to be rebalanced again.
- Rebalancing is only necessary if there is a room with too many participants.

1. For each room *A* with too many participants.
    1. Find room *B* with lowest utilisation.
    2. Move Participants from room *A* to room *B* if their next highest priority is workshop in *B*.
    3. If *A* has still to many members append to worklist.

### Resolve Room Duplication

1. Remove Rooms with no conflict from available rooms.
2. If no room is left manual room assignment is required.
3. Try rooms with increasing distance.