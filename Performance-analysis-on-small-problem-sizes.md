### Timing of DMC unified driver with dmc-a32-e384-cpu-XL-batch-w56.
```
    DMCBatched::RunSteps                        18.7519     0.2868             25       0.750077640
      DMCBatched::Buffer                         0.1059     0.0021             50       0.002118520
        WaveFunction::J1OrbitalSoA_buffer        0.0003     0.0003            225       0.000001531
        WaveFunction::J2OrbitalSoA_buffer        0.0006     0.0006            225       0.000002851
        WaveFunction::SlaterDet_buffer           0.1029     0.0338            225       0.000457150
          DiracDeterminantBase::buffer           0.0691     0.0691            800       0.000086315
      DMCBatched::Collectables                   0.0000     0.0000             25       0.000000686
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
      ParticleSet::computeNewPosDT               0.0004     0.0004             93       0.000004679
      ParticleSet::setActive                     0.0005     0.0005             93       0.000005547
      WaveFunction::J1OrbitalSoA_VGL             0.0001     0.0001             93       0.000001082
      WaveFunction::J1OrbitalSoA_accept          0.0000     0.0000            186       0.000000091
      WaveFunction::J1OrbitalSoA_buffer          0.0001     0.0001             25       0.000005572
      WaveFunction::J2OrbitalSoA_VGL             0.0007     0.0007             93       0.000007492
      WaveFunction::J2OrbitalSoA_accept          0.0009     0.0009            186       0.000004625
      WaveFunction::J2OrbitalSoA_buffer          0.0003     0.0003             25       0.000010941
      WaveFunction::SlaterDet_VGL                0.0064     0.0002             93       0.000068360
        DiracDeterminantBase::ratio              0.0018     0.0018             93       0.000019748
        DiracDeterminantBase::spovgl             0.0044     0.0044             93       0.000046926
      WaveFunction::SlaterDet_accept             0.0155     0.0001            186       0.000083486
        DiracDeterminantBase::update             0.0154     0.0154            279       0.000055180
      WaveFunction::SlaterDet_buffer             0.0159     0.0158             25       0.000634035
        DiracDeterminantBase::buffer             0.0000     0.0000            186       0.000000105
```
### bottleneck 1
Hamiltonian which spent most of its time in NonLocalECP spoval. Currently there is only quadrature point virtual move batching but no walker batching.
Fixes: Need to implementing NLPP with batching namely propagate the batched interfaces down to  NonLocalECPComponent and then connect the batched interfaces of TWF.
### bottleneck 2
ParticleSet::donePbyP the structure factor calculation is slow. Probably this has already been solved by introducing MASSV. We need to make it working with XL compiler.

## Changes needed for all problem sizes.
### NLPP walker batching is needed for all problem sizes even 512 atom.
When solving 512 atom there is only 1 walker per batch. To add more walker batching, NLPP(Hamiltonian) evaluation needs to be taken out from the movePbyP crowd scope and does walker batching at the population level.
This requires quite a few steps.
1. Split the updateBuffer to evaluateGL and copyToBuffer. updateBuffer handling some last bit computation and buffer handling. The role must be separated.
2. Move copyFromBuffer and copyToBuffer outside the crowd scope but population scope. At the meantime, move H.evaluate to the population scope.
This should give sufficient computation when doing walker batching in NLPP.

### Distance table computation needs to be offloaded to GPU.
At PPPG boundary condition, the distance table computation is quite heavy in 128 and 256 atom cell.
