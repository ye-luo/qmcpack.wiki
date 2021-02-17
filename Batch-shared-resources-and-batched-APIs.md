# TrialWaveFunction (TWF) tree
```
TrialWaveFunction
  |    \
Slater  Jastrow    (WFCs)
  |   \
Det_up Det_dn
  |       |  
SPOSet  SPOSet
```
A resource may show up anywhere in the tree. So the TWF resource tree is tied to the TWF tree.

A shared resource serves a collection of walker objects.
The detail of shared resource is only known to the class (locality) not globally.
For example,
1. Det_up clones share a BLAS handle. Det_up clones share a BLAS handle. 
2. SPOSet shares a piece of device memory buffer for output orbital values when multiple walkers are computed together.

So every class in the TWF tree has acquireResource/releaseResource APIs to have a shared resource acquired at the beginning of a scope and released at the end. Such scopes are defined in QMC drivers where the APIs of TWF are called in specific sequences.

The other option can be passing the shared resource via function argument. This is not adopted for the following reasons.
1. resource kinds are diverse and unknown at the driver level.
2. resource distribution is static in driver scopes like PbyP.
3. Resource usage of a class is tied to the state machine of that class. The state machines has the same scoped logic as the drivers.

# Batched APIs
In a resource scope, where to find the resource to use in the batched APIs?
```C++
static void A::mw_evaluate(const RefVectorWithLeader<A>& a_list)
{
  auto& a_leader = a_list.getLeader();
  a_leader.resource_cublas(a_leader.resource_memory, multi_walker_positions);
}
```

However, not all the functions can be made fully static especially when virtual inheritance is used.
```C++
Virtual void Base::mw_evaluate(const RefVectorWithLeader<Base>& a_list);

class B: public Base
{
  void B::mw_evaluate(const RefVectorWithLeader<B>& b_list) const override
  // make all the object member read only, write can only be done through the leader.
  {
    assert(this == &b_getLeader(); //safety mechanism making sure read access to object member is the same as leader
    auto& b_leader = b_list.getLeader();
    b_leader.resource_cublas(b_leader.resource_memory, multi_walker_positions);
  }
}
```

So the "Leader" owns the resource in a given driver/resource scope. All the vtable dispatch is done via the leader consistently with resources.

Leader is not necessary be part of the RefVector collection. So no more treating element 0 in the collection special and the collection can serve 0-N elements.

# Resource creation, copy and consumption
The gold copy of TWF creates all the resources of the tree when it is being built outside QMC driver. When crowds are created in a driver, the resource tree is copied per crowd to serve the collection of walker objects in each crowd. In each resource scope in the driver, RefVectorWithLeader is built by designating a leader and taking a collection of walker objects from a crowd, the crowd owned shared resource is given to the leader.