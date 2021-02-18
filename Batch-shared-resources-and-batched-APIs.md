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
A resource may be defined anywhere in the tree but there are multiple levels of type erasure used in the tree. The detail of resource is only known to the actual derived class not globally. For instance there are many derived classes of WaveFunctionComponent with unknown (to the TWF) resource needs. Currently there is no mechanism to build this set of resources except by instantiating the complete TWF tree. A shared resource simply serves a collection of walker objects instead of just one. (Question: twf_resource_ == nullptr for all but leaders and Gold TWF?)

For example,
1. Det_up clones share a BLAS handle. Det_up clones share a BLAS handle. 
2. SPOSet shares a piece of device memory buffer for output orbital values when multiple walkers are computed together.

As first step to managing these shared resources we push them up into a ResourceCollection unique_ptr which is only non null for the "leader" twf. This means for now the requirements of this ongoing refactoring can be collected just one hierarchy level above the WFC consumers. These resources are given to the lead TWF in each crowd at the beginning of a computation scope and taken back at the end. 

Then every class in the TWF tree has acquireResource/releaseResource APIs allowing the shared resources from this ResourceCollection to be acquired at the beginning of a scope and released at the end. Such scopes are defined in QMC drivers where the APIs of TWF are called in specific sequences. (Example would be helpful)

Right now this is a useful step because it makes a first capture from WFC of resources and there storage in a composed object.
It is clearer than adding this as another special quality of index 0 in addition to vtable resolution.
1. resource distribution is static in driver scopes like PbyP. So once per crowd current scope we need to give a leader the resources and take them back. The only change to the other APIs is to change RefVectors to RefVectorsWithLeader which is a brain dead change.

This statement:
The other option can be passing the shared resource via function argument. This is not adopted for the following reasons.

And these two I'm not sure about.
1. resource kinds are diverse and unknown at the driver level.
I don't think this matters the Driver can easily own a vector of resource collections size num_crowds for each compute type.
I think the issue with the API is this weird cursor stuff.

3. Resource usage of a class is tied to the state machine of that class.
In terms of initialization we have that once the Gold TWF exists.
The state machines have the same scoped logic as the drivers.
I guess this relates to the whole issue with the cursor and insuring you get the correct resource for the correct wfcs?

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
    // Don't understand this.
    b_leader.resource_cublas(b_leader.resource_memory, multi_walker_positions);
    // I thought this would look like WFCResourceConsumer in the test.
    // then
    some_batch_cublas_call(this_wfcs_resource.get_cublas_handle(),extractDataPtrsFromBs(b_list),b_list.size(),this_wfcs_resource.get_memory_resource());
  }
}
```

So the "Leader" owns the resource in a given driver/resource scope. All the vtable dispatch is done via the leader consistently with resources.

Leader is not necessary be part of the RefVector collection. So the leader could just be So no more treating element 0 in the collection special and the collection can serve 0-N elements. 


# Resource creation, copy and consumption
The gold copy of TWF creates all the resources of the tree when it is being built outside QMC driver. When crowds are created in a driver, the resource tree is copied per crowd to serve the collection of walker objects in each crowd. In each resource scope in the driver, RefVectorWithLeader is built by designating a leader and taking a collection of walker objects from a crowd, the crowd owned shared resource is given to the leader.