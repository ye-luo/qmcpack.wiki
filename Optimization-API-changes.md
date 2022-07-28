Using WFC as an example, SPO and functors are similar
```
IsOptimizing # this component is actively being optimized.
Optimizable  # this component supports Opt.

void checkInVariables(opt_variables_type& active)
void checkOutVariables(const opt_variables_type& active)
void resetParameters(const opt_variables_type& active)
```
Proposed changes.
```
void checkInVariables(opt_variables_type& active) const ! this does query only
void checkOutVariables(const opt_variables_type& active, component_list)
  # use component_list to select a subset
  # set up indices into active. This affects the behavior of evaluateDerivatives.
void resetParameters(const opt_variables_type& active, component_list)
  # use component_list to select a subset
  # it should be called outside TWF tree
```
Move them to a separate class.

How to handle RHF?
1. once resetParameters is called outside there won't be an issue of calling resetParameters twice.
2. MSD RHF?