Differences between the nominal and actual beam orientations can be introduced during the manufacturing process of an ADCP. Can these differences introduce significant errors in the data?

In some instruments this difference is corrected for onboard during data acquisition if the user programs the ADCP to log velocities in instrument-, ship- or Earth-coordinates upon deployment. However, if the data is output in beam coordinates, an error ![](https://latex.codecogs.com/svg.latex?\fn_cm&space;\delta\theta&space;\equiv&space;\theta&space;-&space;\theta_0) in the nominal inclination ![](https://latex.codecogs.com/svg.latex?\fn_cm&space;\theta_0&space;=&space;25^\degree) of the transducers will propagate to the horizontal (eastward/northward) velocities as

![](https://latex.codecogs.com/svg.latex?\fn_cm&space;\delta&space;u&space;\sim&space;\frac{1}{2\sin\delta\theta}&space;=&space;\frac{1}{2\sin\theta_0}&space;-&space;\Bigg(\frac{\cos\theta_0}{2\sin^2\theta_0}\Bigg)\delta\theta&space;&plus;&space;\Bigg(\frac{1}{2\sin\theta_0}&space;&plus;&space;\frac{\cos^2\theta_0}{\sin^3\theta_0}\Bigg)\delta\theta^2&space;&plus;&space;\cdots,)

and to the vertical velocity (calculated from beams 1-4) as

![](https://latex.codecogs.com/svg.latex?\fn_cm&space;\delta&space;w&space;\sim&space;\frac{1}{2\cos\delta\theta}&space;=&space;\frac{1}{2\cos\theta_0}&space;&plus;&space;\Bigg(\frac{\sin\theta_0}{2\cos^2\theta_0}\Bigg)\delta\theta&space;&plus;&space;\Bigg(\frac{1}{2\cos\theta_0}&space;&plus;&space;\frac{\sin^2\theta_0}{\cos^3\theta_0}\Bigg)\delta\theta^2&space;&plus;&space;\cdots.)

For example, an inclination error of ![](https://latex.codecogs.com/svg.latex?\fn_cm&space;1^\degree) introduces an error of 3.4% in ![](https://latex.codecogs.com/svg.latex?\fn_cm&space;u) and ![](https://latex.codecogs.com/svg.latex?\fn_cm&space;v) and an error of 0.8% in ![](https://latex.codecogs.com/svg.latex?\fn_cm&space;w).

The actual installed inclination of the beams is usually measured in the fabrication process, and a corrected version of the beam-to-instrument transformation matrix may be saved to the ADCP's firmware. __If the values in the instrument's matrix do not match the nominal ones, the _instrument's matrix_ should be used when converting velocities in beam to instrument coordinates__ instead of the matrix with zero inclination error.

As an example, the beam-to-instrument transformation matrix of some Nortek Signature1000 data is

```
>> ff.Config.Burst_Beam2xyz

ans =

    1.1831         0   -1.1831         0 ----> vx velocity
         0   -1.1831         0    1.1831 ----> vy velocity
    0.5518         0    0.5518         0 ----> vz velocity (from beams 1 and 3)
         0    0.5518         0    0.5518 ----> vz velocity (from beams 2 and 4)
```

At the numerical precision reported here, the ```0.5518``` entries are only 0.018% different from the nominal ones (![](https://latex.codecogs.com/svg.latex?\fn_cm&space;1/(2\sin&space;25^{\degree})&space;=&space;0.5517)), which would only introduce a negligible (often smaller than the velocity data resolution) error of about 0.1 mm/s.