### Timing of DMC legacy CUDA driver with dmc-a32-e384-gpu-w56 running on Summit, 56 walkers per GPU.
```
  DMCcuda                                   6.2804     0.3358              1       6.280354462
    DMCcuda::Branch                         0.1751     0.1751             25       0.007002299
    DMCcuda::Drift_Diffuse                  4.9510     2.1270             25       0.198041360
      WaveFunction::SlaterDet_VGL           1.4216     1.4216          28800       0.000049361
      WaveFunction::SlaterDet_accept        0.2762     0.2762           9600       0.000028766
      WaveFunction::jastrow_V               0.5673     0.5673          38400       0.000014773
      WaveFunction::jastrow_VGL             0.0009     0.0009           9600       0.000000097
      WaveFunction::jastrow_derivs          0.5580     0.5580          28800       0.000019376
    DMCcuda::Hamiltonian                    0.6136     0.0001             25       0.024542427
      Hamiltonian::ElecElec                 0.1417     0.1417             25       0.005666318
      Hamiltonian::IonIon                   0.0000     0.0000             25       0.000000818
      Hamiltonian::Kinetic                  0.0015     0.0015             25       0.000059324
      Hamiltonian::LocalECP                 0.0757     0.0757             25       0.003028199
      Hamiltonian::NonLocalECP              0.3946     0.0941             25       0.015784679
        WaveFunction::SlaterDet_NLratio     0.2534     0.2534             50       0.005068591
        WaveFunction::jastrow_VGL           0.0157     0.0157             50       0.000313796
        WaveFunction::jastrow_accept        0.0314     0.0314             50       0.000627142
    DMCcuda::resize                         0.0029     0.0029             25       0.000117462
    WaveFunction::SlaterDet_VGL             0.0207     0.0207             50       0.000414914
    WaveFunction::SlaterDet_accept          0.0054     0.0054             25       0.000214380
    WaveFunction::SlaterDet_recompute       0.0316     0.0316              1       0.031569478
    WaveFunction::jastrow_NLratio           0.0000     0.0000              1       0.000000209
    WaveFunction::jastrow_V                 0.1297     0.1297             75       0.001729709
    WaveFunction::jastrow_VGL               0.0000     0.0000             25       0.000000124
    WaveFunction::jastrow_accept            0.0000     0.0000              1       0.000000311
    WaveFunction::jastrow_derivs            0.0146     0.0146             50       0.000291362
```
### Timing of DMC unified driver with dmc-a32-e384-cpu-XL-batch-w56 running on Summit, 7 batches and 8 walkers per batch.
```
    DMCBatched::RunSteps                        18.7519     0.2868             25       0.750077640
      DMCBatched::Hamiltonian                   10.8243     0.0002             25       0.432971240
        Hamiltonian::ElecElec                    0.2055     0.2055             25       0.008218260
        Hamiltonian::IonIon                      0.0001     0.0001             25       0.000002132
        Hamiltonian::Kinetic                     0.0001     0.0001             25       0.000005911
        Hamiltonian::LocalECP                    0.0400     0.0400             25       0.001600872
        Hamiltonian::NonLocalECP                10.5784     0.0769             25       0.423137931
          ParticleSet::update                    1.9177     1.9177          34999       0.000054793
          WaveFunction::J1OrbitalSoA_NLratio     0.0716     0.0716          34999       0.000002045
          WaveFunction::J2OrbitalSoA_NLratio     1.0805     1.0805          34999       0.000030873
          WaveFunction::SlaterDet_NLratio        7.4317     0.0128          34999       0.000212341
            DiracDeterminantBase::spoval         7.4189     7.4189          34999       0.000211976
      DMCBatched::MovePbyP                       7.4942     0.0734             25       0.299766485
        ParticleSet::computeNewPosDT             0.3596     0.3596           9600       0.000037462
        ParticleSet::donePbyP                    2.3471     2.3471            200       0.011735551
        ParticleSet::setActive                   0.3623     0.3623           9600       0.000037744
        WaveFunction::J1OrbitalSoA_VGL           0.0571     0.0571          19200       0.000002976
        WaveFunction::J1OrbitalSoA_accept        0.0113     0.0113           9800       0.000001151
        WaveFunction::J2OrbitalSoA_VGL           0.5086     0.5086          19200       0.000026490
        WaveFunction::J2OrbitalSoA_accept        0.6719     0.6719           9800       0.000068564
        WaveFunction::SlaterDet_VGL              1.9953     0.0434          19200       0.000103922
          DiracDeterminantBase::ratio            0.3203     0.3203         153600       0.000002085
          DiracDeterminantBase::spovgl           1.6316     1.6316           9600       0.000169960
        WaveFunction::SlaterDet_accept           1.1074     0.0326           9800       0.000113000
          DiracDeterminantBase::update           1.0748     1.0748          77105       0.000013939
```
### bottleneck 1
Hamiltonian which spent most of its time in NonLocalECP spoval. Currently there is only quadrature point virtual move batching but no walker batching. This is the reason for 34999 call counts, the time is basically spent in GPU runtime/driver overhead.
Fixes: Need to implementing NLPP with batching namely propagating the batched interfaces down to  NonLocalECPComponent and then connect the batched interfaces of TWF. The call counts should be by 1 to 2 order of magnitude. The time should drop from 7.4189 to below 1 sec.

### bottleneck 2
ParticleSet::donePbyP the structure factor calculation is slow. Probably this has already been solved by introducing MASSV. We need to make it working with XL compiler. We can probably save 2 seconds.

### bottleneck 3
In this small problem size, distance table computation can probably reduced by 3x even without offload. So we may gain 1-2 seconds.

After solving 1-3, we should be able to run at least 2x faster than the current code and further higher throughput by increasing walker counts. In this kind of small problems, I expect to have >50 walkers per GPU.

## Changes needed for all problem sizes.
### NLPP walker batching is needed for all problem sizes even 512 atom.
When solving 512 atom there is only 1 walker per batch. To add more walker batching, NLPP(Hamiltonian) evaluation needs to be taken out from the movePbyP crowd scope and does walker batching at the population level.
This requires quite a few steps.
1. Split the updateBuffer to evaluateGL and copyToBuffer. updateBuffer handling some last bit computation and buffer handling. The role must be separated.
2. Move copyFromBuffer and copyToBuffer outside the crowd scope but population scope. At the meantime, move H.evaluate to the population scope.
This should give sufficient computation when doing walker batching in NLPP.

### Distance table computation needs to be offloaded to GPU.
At PPPG boundary condition, the distance table computation is quite heavy in 128 and 256 atom cell.
