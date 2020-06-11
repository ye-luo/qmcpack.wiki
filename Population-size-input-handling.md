#### Rules
Interpret every provided input parameter exactly.
Input value has higher priority than default or derived value.
Input variable should be ready-only once been loaded.

#### Relation map of all the sizes
```
total_walkers (total_walkers_input)
    ||  num_ranks (fixed)
local_walkers (walkers_per_rank_input)
    ||  num_crowds (input, num_threads)
crowd_size
```
##### Step 1. Reduce the relation map by first handling num_crowds
  num_crowds = input if provided, otherwise num_threads.

##### Step 2. Decide total_walkers and local_walkers
(a) total_walkers_input and walkers_per_rank_input are both provided.

    abort if total_walkers_input != walkers_per_rank_input * num_ranks
    local_walkers = walkers_per_rank_input, total_walkers = total_walkers_input

(b) walkers_per_rank_input is provided but total_walkers_input is not

    local_walkers = walkers_per_rank_input, total_walkers = walkers_per_rank_input * num_ranks

(c) total_walkers_input is provided but walkers_per_rank_input is not

    local_walkers = total_walkers_input / num_ranks, total_walkers = total_walkers_input * num_ranks
    local_walkers differ by 1 at maximum among ranks.

(d) neither total_walkers_input nor walkers_per_rank_input is provided.

    local_walkers = num_crowds, total_walkers = local_walkers * num_ranks

##### Step 3. Compute crowd_size for every crowd
local_walkers >= 1. Crowd_size can be 0 in some crowds. Crowds_size differ by 1 at maximum among crowds.

#### Extra thoughts
We may provide crowd_size_input parameter in the future. It should represent walkers per threads and walker per GPU. But I would still refer not to provide it. Because for CPU we mostly want 1, for GPU we desire a large number. Having this parameter in the input results in non-portable input file. If we really need to add it, the steps 2 and 3 need 8 cases to cover.