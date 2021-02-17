TWF tree
```
TrialWaveFunction
  |    \
Slater  Jastrow    (WFCs)
  |   \
Det_up Det_dn
  |       |  
SPOSet  SPOSet
```

A shared resource serves a collection of walker objects like Dets/SPOSets.
The detail of shared resource is only known to the class (locality) not globally.
For example,
1. Det_up owns a BLAS handle.
2. SPOSet owns a piece of device memory buffer.

So every class in the TWF tree has acquireResource/releaseResource APIs to have a shared resource acquired at the beginning of a scope and released at the end. Such scopes are defined in QMC drivers where the APIs of TWF are called in specific sequences.

The other option can be passing the shared resource via function argument. This is not adopted for the following reasons.
1. resource kinds are diverse and unknown at the driver level.
2. resource distribution is largely static.
3. Resource usage of a class is tied to the state machine of that class. The state machines has the same scoped logic as the drivers.

Within such a resource scope, where to find the resource used by the collection?
```C++
static void A::mw_evaluate(const RefVectorWithLeader<A>& a_list)
{
  a_leader = a_list.getLeader();
  a_leader.resource_cublas(a_leader.resource_memory, multi_walker_positions);
}
```
However, not all the functions cannot be made fully static especially when virutal inheritance is used.
```C++
irtual void Base::mw_evaluate(const RefVectorWithLeader<Base>& a_list);

class B: public Base
{
  void B::mw_evaluate(const RefVectorWithLeader<B>& b_list) const
  {
    assert(this == &b_getLeader(); //safety mechanism
    b_leader = b_list.getLeader();
    b_leader.resource_cublas(b_leader.resource_memory, multi_walker_positions);
  }
}
```

So the "Leader" owns the resource in a driver/resource scope. All the vtable dispatch is done via the leader.
Leader is not necessary be part of the RefVector collection.