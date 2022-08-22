```
  <qmc method="linear" move="pbyp" checkpoint="-1" gpu="yes">
    <optimize MinMethod="OneShiftOnly" loop="3">
      <parameter name="shift_i"    >    0.0001     </parameter>
      <vmc>  
        <parameter name="walkers_per_rank"    >    16              </parameter>
        <parameter name="blocks"              >    100            </parameter>
        <parameter name="steps"               >    80             </parameter>
        <parameter name="subSteps"            >    2               </parameter>
        <parameter name="timestep"            >    0.5             </parameter>
        <parameter name="warmupSteps"         >    50             </parameter>
        <parameter name="useDrift"            >    no              </parameter>
        <estimator name="LocalEnergy" hdf5="no"/>
        <parameter name="nonlocalpp"          >    no              </parameter>
      </vmc>
      <cost>
         <parameter name="energy">                   0.95 </parameter>
         <parameter name="unreweightedvariance">     0.00 </parameter>
         <parameter name="reweightedvariance">       0.05 </parameter>
      </cost>
    </optimize>
  </qmc>
```
Q1. should `<vmc>` and `<cost>` be inside optimize or not?
If inside, they are specifically used by an optimizer.
If outside, they are independent component of WFOpt driver, parallel to `<optimize>
Q2. there is only one element `<optimize>` inside . If only one element is allowed, why should we have it as a element.


hybrid
```
  <qmc method="linear" move="pbyp" checkpoint="-1" gpu="yes">
    <optimize MinMethod="hybrid" loop="2">
      <optimize MinMethod="OneShiftOnly" loop="3">
        <vmc>  
          <parameter name="walkers_per_rank"    >    16              </parameter>
        </vmc>
        <cost>
           <parameter name="energy">                   0.95 </parameter>
        </cost>
      </optimize>
      <optimize MinMethod="decent" loop="4">
        <vmc>  
          <parameter name="walkers_per_rank"    >    16              </parameter>
        </vmc>
        <cost>
           <parameter name="energy">                   0.95 </parameter>
        </cost>
      </optimize>
    </optimize>
  </qmc>
```