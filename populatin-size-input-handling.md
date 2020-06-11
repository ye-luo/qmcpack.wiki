relation map of all the sizes.

total_walkers (total_walkers_input)
    ||  num_ranks (fix)
local_walkers (walkers_per_rank_input)
    ||  num_crowds (input, num_threads)
crowd_size

1. Reduce the relation map by first handling num_crowds.
num_crowds = input if provided, otherwise num_threads.

2. decide total_walkers and local_walkers
(a) total_walkers_input and walkers_per_rank_input are both provided.
  abort if total_walkers_input != walkers_per_rank_input * num_ranks
(b) total_walkers_input is provided but not walkers_per_rank_input
  local_walkers = walkers_per_rank_input, total_walkers = walkers_per_rank_input * num_ranks
(c) neither total_walkers_input nor walkers_per_rank_input is provided.
  local_walkers = num_crowds, total_walkers = local_walkers * num_ranks

3. compute crowd_size for every crowd.
local_walkers >= 1. Crowd_size can be 0 in some crowds. Crowds_size differ by 1 at maximum among crowds.

  