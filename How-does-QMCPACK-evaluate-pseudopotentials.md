This is intended to walk the reader through the code not formula.

```
class TrialWaveFunction
{
public:
  RealType evaluateLogOnly(ParticleSet& P);
  RealType TrialWaveFunction::ratio(ParticleSet& P,int iat) {
    ValueType r(1.0);
    for(auto c: Z) { r *= c->ratio(P,iat); }
    return r;
  }
  void TrialWaveFunction::evaluateRatios(VirtualParticleSet& VP, std::vector<RealType>& ratios);
private:
  std::vector<WaveFunctionComponent*> Z;
} WF;
```
For a wavefunction with single Slater deteriminants and one, two and three body Jastrow factors.
Typically `Z[0]` is `SlaterDet` which holds two `DiracDeterminant` objects `Dets[0/1]` for the up-spin and down-spin.
Each `DiracDeterminant` has a `SPOSet* phi` which is base class pointer and the derived class can be `LCAOSet` or `BsplineSet`. `Z[1,2,3]` are Jastrow factors. Note that the `SlaterDet` and Jastrow factors can be in any order.

When the VMC driver calls `WF.ratio(P, iat)`, the `ratio()` goes through all the components in vector `Z`.
In `Z[0]->ratio()`, depending on the spin of electron `iat`, it goes to `Det[0]->ratio()` or `Det[1]->ratio()` which first calls `phi->evaluate(P, iat, value_vector)` to evaluate the values of all the single particle orbitals at position `P.activePos` (proposed position) and second do a dot product with the iat-th row of the transposed inverse Slater matrix. After that, `Z[1-3]->ratio()` are evaluated.

`QMCHamiltonian` class is very similar to `TrialWaveFunction`, although `Z` holds components contributing to the local energy including kinetic energy, Coulomb interactions as well as non-local pseudo potentials `NonLocalECPotential`.
```
class QMCHamiltonian
{
public:
  RealType evaluate(ParticleSet& P) {
    RealType LocalEnergy(0);
    for(auto c: Z) { LocalEnergy += c->evaluate(P); }
    return LocalEnergy;
  }
  std::vector<QMCHamiltonianBase*> Z;
} H;
```

When VMC driver evaluates local energy, it goes through `Z[]->evaluate()`. Let us have a close look at `NonLocalECPotential::evaluate()` is a quite a complicated function.
```
NonLocalECPotential::evaluate() {
  for(int jel = 0; jel < nelec; jel++)
    for(int iat = 0; iat < natom; iat++)
      if(jel electron is within the pseudo potential region of iat)
        PP[iat]->evaluateOne();
}
```
Then `PP[iat]` is a `NonLocalECPComponent` class object. The evalauteOne function contains two implementations
```
NonLocalECPComponent::evaluateOne(ParticleSet& P, int iat, TrialWaveFunction& WF, int jel, RealType r,...)
{
  if(VP)
  { // batched evaluation using VirtualParticleSet
    VectorPos_t VPos(nknot);
    VPos[] = ...
    VP->makeMoves(Vpos, jel);
    WF.evaluateRatios(*VP, psiratios);
  }
  else
  {
    // without batching, current miniQMC mimics this
    for (int j = 0; j < nknot; j++) {
      Pos_t Pos;
      P.makeMoveOnSphere(jel, Pos);
      psiratios[j] = WF.ratio(P, jel);
      P.rejectMove(jel);
    }
  }
  // projector evaluation based on psiratios.
}  
```
A more efficiently way is using `VirtualParticleSet` which is derived from `ParticleSet`.
The electron `ParticleSet` holds electron coordinates `R` and electron-electron distance and electron-ion distance `DistTables[0/1]`. `VirtualParticleSet` holds the `nknot` quadrature point (QP) cooridnates in `R` and QP-electron distance and QP-ion distance `DistTables[0/1]`. For this reason, many functions using `ParticleSet` can work directly with `VirtualParticleSet`. Particularly in hyrbid orbital representation, `evaluateRatios` handles the all the positions together and evaluations of AO radio functions only need to be done once. This cannot be implemented cleanly when looping over QPs. In the QMCPACK CUDA code, all the electron-ion pairs are batched as well as QPs, this scheme needs quite a lot of scratch memory (`N_elec*N_QP*N_elec-ion-pairs`) per walker for storing orbital values. By blocking N_elec-ion-pairs, the scratch memory reduces but this scheme still needs significant rearrange of calls in `NonLocalECPotential` and `NonLocalECPComponent`, this may not be a good scheme to move on.