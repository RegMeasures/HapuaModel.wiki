## Overview
The 1D river hydrodynamics component of HāpuaMod simulates fluvial flow and sediment transport from the river, through the lagoon, and out of the outlet channel. Hāpua are non-estuarine and (generally) do not experience tidal flow reversals in the outlet channel. Hāpua do however have tidally varying outflow due to the backwater effect of the tides causing water storage in the lagoon. In order to simulate this tidally varying outflow it is necessary to consider unsteady hydraulics.

## Model framework
The 1D model uses rectangular cross-sections to represent the lower part of the river, online part of the lagoon and outlet channel. After completing each morphological timestep and updating the model morphology, and prior to conducting the river hydrodynamics calculations, HāpuaMod assembles the cross-sections from the data stored in the shore normal transects (see [model overview](https://github.com/RegMeasures/HapuaModel/wiki/Overview#schematisation) for details of transects/model schematisation and timestepping). 

From upstream to downstream the assembled cross-sections for the river hydrodynamics calculations consist of:
1. the river cross-sections upstream of the lagoon
2. lagoon cross-sections from transects in the online part of the lagoon
3. upstream end cross-section of the outlet channel
4. online outlet channel cross-sections where the outlet channel crosses transect lines
5. downstream end cross-section of the outlet channel
6. a dummy cross-section at the downstream boundary.

Each (rectangular) cross-section has properties:
* Bed elevation, *z*
* Cross-section width, *B* 
* Distance to next cross-section, *&Delta;x*
* Offline lagoon area, *L<sub>A</sub>*: The surface area of 'offline' water connected to each cross-section. This is used to represent the ends of the lagoon which do not have water flowing through them but store and release water as the lagoon water level changes.
* Barrier length, *&Delta;x<sub>L</sub>*: The length of barrier connected to each cross-section through which barrier seepage can occur. This is zero for cross-sections upstream of the lagoon. In the lagoon this is generally equal to *&Delta;x*, except for cross-sections linking to offline parts of the lagoon which may have significantly larger *&Delta;x<sub>L</sub>* representing barrier length over the offline sections of lagoon.

## Hydrodynamics

### Barrier seepage
Seepage rate through the gravelly beach barrier is assumed to be proportional to the water level difference between the lagoon and the sea. This simple relationship was used in a water balance model of the Rakaia Hāpua and was found to calibrate well against repeated flow gaugings conducted over a tidal cycle in April 2012 (Appendix 1, Hicks 2012).

*q<sub>s</sub>* = *P*(*h* + *z* - *&eta;*)

Where:
* *q<sub>s</sub>* = barrier seepage per unit length of barrier
* *P* = barrier permeability coefficient
* *h* =  cross-section water depth
* *z* = cross-section bed level
* *&eta;* = sea level

### Unsteady hydrodynamics
The model solves the conservation form of the full 1D St-Venant equations.

![\frac{\partial A}{\partial t}+\frac{\partial \left ( V A \right )}{\partial x}=0](https://latex.codecogs.com/gif.latex?\frac{\partial&space;A}{\partial&space;t}&plus;\frac{\partial&space;\left(VA\right)}{\partial&space;x}=0)

![\underbrace{\frac{\partial Q}{\partial t}}_{\text{a}}+\underbrace{\frac{\partial }{\partial x}\left (\beta V^{2}A\right )}_{\text{b}}+\underbrace{gA\frac{\partial h}{\partial x}}_{\text{c}}-\underbrace{gAS_{0}}_{\text{d}}+\underbrace{gAS_f}_{\text{e}}=0](https://latex.codecogs.com/gif.latex?\underbrace{\frac{\partial&space;Q}{\partial&space;t}}_{\text{a}}&plus;\underbrace{\frac{\partial&space;}{\partial&space;x}\left&space;(\beta&space;V^{2}A\right&space;)}_{\text{b}}&plus;\underbrace{gA\frac{\partial&space;h}{\partial&space;x}}_{\text{c}}-\underbrace{gAS_{0}}_{\text{d}}&plus;\underbrace{gAS_f}_{\text{e}}=0)

Where:
* *A* = cross=section area
* *t* = time
* *V* = cross-section averaged velocity
* *x* = distance downstream
* *Q* = flow rate
* *h* = water depth in cross-section
* *&beta;* = Boussinesq coefficient (momentum correction coefficient), accounting for the momentum effect of the non-uniform velocity distribution (i.e. the difference between the mean of the velocity squared, and the square of the mean velocity).
* *g* = gravity
* *S<sub>0</sub>* = bed slope
* *S<sub>f</sub>* = friction slope

The first equation is the *Continuity equation* and the second is the *Momentum equation*. The five terms making up the second equation are referred to as (a) the local acceleration term, (b) the convective acceleration term, (c) the pressure term, (d) the gravity term and (e) the friction term. 

*&beta;* is a user specified coefficient in the [`NumericalParameters` section of the model configuration file](Model-configuration#numericalparameters) with default value 1.05. By optionally setting *&beta;* = 0 the convective acceleration term is relaxed, resulting in the diffusive wave approximation to the St Venant equations. This reduces accuracy but increases stability.

The friction slope, *S<sub>f</sub>* is calculated using the Manning equation with a wide channel assumption:

![S_f=\frac{V^2n_t^2}{h^{\frac{4}{3}}}](https://latex.codecogs.com/gif.latex?S_f=\frac{V^2n_t^2}{h^{\frac{4}{3}}})

Where:
* *n<sub>t</sub>* = total roughness

Barrier seepage is included as an additional term in the continuity equation, i.e.

![\frac{\partial A}{\partial t}+\frac{\partial \left (VA\right )}{\partial x}+q_s\frac{\Delta x_L}{\Delta x}=0](https://latex.codecogs.com/gif.latex?\frac{\partial&space;A}{\partial&space;t}&plus;\frac{\partial&space;\left&space;(VA\right&space;)}{\partial&space;x}&plus;q_s\frac{\Delta&space;x_L}{\Delta&space;x}=0)

Note that barrier seepage must be scaled by ![\frac{\Delta x_L}{\Delta x](https://latex.codecogs.com/gif.latex?\frac{\Delta&space;x_L}{\Delta&space;x}) to account for the length of barrier connected to each cross-section.

We also include offline lagoon storage by tweaking the first term of the continuity equation to account for water stored in offline/disconnected parts of the lagoon:

![\frac{\partial \left (hB_e\right )}{\partial t}+\frac{\partial \left (VA\right )}{\partial x}+q_s\frac{\Delta x_L}{\Delta x}=0](https://latex.codecogs.com/gif.latex?\frac{\partial&space;\left&space;(hB_e\right&space;)}{\partial&space;t}&plus;\frac{\partial&space;\left&space;(VA\right&space;)}{\partial&space;x}&plus;q_s\frac{\Delta&space;x_L}{\Delta&space;x}=0)

Where:

* *B<sub>e</sub>* = Effective width for water storage, i.e.

![B_e = B + L_A/\Delta x](https://latex.codecogs.com/gif.image?\dpi{110}&space;B_e&space;=&space;B&space;&plus;&space;L_A/\Delta&space;x)

### Numerical solution
The model uses an implicit Preissmann (4-point box) scheme to discretise the St-Venant equations. Each variable, and its derivatives with respect to time and space are defined as a weighted average of its discretised values time and space. If we use the subscript i to denote cross-section number (i.e. spatial discretisation) and superscript k to denote timestep number (temporal discretisation) then the value of function f at cross-section i and timestep k is: ![f_{i}^{k}](https://latex.codecogs.com/png.latex?\large&space;f_{i}^{k}). A temporal weighting factor, &theta; is introduced to aid model stability where 0.5 < *&theta;* < 1.0. Typically, for a balance of stability and accuracy, 0.6 < *&theta;* < 0.8.

[[images/PreissmannSchemeFig.png]]

![\frac{\partial f}{\partial t}=\frac{\left (f_{i+1}^{k+1} + f_{i}^{k+1} \right )-\left (f_{i+1}^{k} + f_{i}^{k} \right )}{2\Delta t}](https://latex.codecogs.com/gif.latex?\frac{\partial&space;f}{\partial&space;t}=\frac{\left&space;(f_{i&plus;1}^{k&plus;1}&space;&plus;&space;f_{i}^{k&plus;1}&space;\right&space;)-\left&space;(f_{i&plus;1}^{k}&space;&plus;&space;f_{i}^{k}&space;\right&space;)}{2\Delta&space;t})

![\frac{\partial f}{\partial x}=\frac{\theta \left (f_{i+1}^{k+1} - f_{i}^{k+1} \right )+\left ( 1-\theta \right )\left (f_{i+1}^{k} - f_{i}^{k} \right )}{\Delta x}](https://latex.codecogs.com/png.latex?\large&space;\frac{\partial&space;f}{\partial&space;x}=\frac{\theta&space;\left&space;(f_{i&plus;1}^{k&plus;1}&space;-&space;f_{i}^{k&plus;1}&space;\right&space;)&plus;\left&space;(&space;1-\theta&space;\right&space;)\left&space;(f_{i&plus;1}^{k}&space;-&space;f_{i}^{k}&space;\right&space;)}{\Delta&space;x})

![f=\frac{\theta \left (f_{i+1}^{k+1} + f_{i}^{k+1} \right )+\left ( 1-\theta \right )\left (f_{i+1}^{k} + f_{i}^{k} \right )}{2}](https://latex.codecogs.com/png.latex?\large&space;f=\frac{\theta&space;\left&space;(f_{i&plus;1}^{k&plus;1}&space;&plus;&space;f_{i}^{k&plus;1}&space;\right&space;)&plus;\left&space;(&space;1-\theta&space;\right&space;)\left&space;(f_{i&plus;1}^{k}&space;&plus;&space;f_{i}^{k}&space;\right&space;)}{2})

## Morphodynamics
### Shear stress
For the purposes of calculating bedload transport HāpuaMod partitions the total roughness used in the hydraulics calculation into grain roughness and form roughness. A separate manning roughness coefficient for grain roughness is specified in the [`PhysicalParameters` section of the configuration file](Model-configuration#physicalparameters) (`GrainRoughness`). Grain roughness should generally be less than total roughness (`RoughnessManning`), but this is not enforced.

Shear stress for bedload transport is calculated at each cross-section using the friction slope:

![S_{fg}=\frac{V^2n_g^2}{h^{\frac{4}{3}}}](https://latex.codecogs.com/gif.latex?S_{fg}=\frac{V^2n_g^2}{h^{\frac{4}{3}}})

Where:
* *S<sub>fg</sub>* = Friction slope due to grain roughness
* *V* = cross-section averaged velocity
* *n<sub>g</sub>* = Manning 'n' coefficient for grain roughness
    
Friction slope is then used to calculate shear stress, *&tau;*, and dimensionless shear stress (or Shields stress), *&theta;*.

*&tau;* = *&rho; g h S<sub>fg</sub>*

![\theta = \frac{\tau}{\left (\rho_s - \rho  \right )gD}](https://latex.codecogs.com/gif.latex?\theta&space;=&space;\frac{\tau}{\left&space;(\rho_s&space;-&space;\rho&space;\right&space;)gD})

Where:
* *&rho;* = water density
* *D* = sediment grain size

### Bedload transport
The model uses a generalised Meyer-Peter and Muller (1948) style bedload transport formula assuming a uniform, single size sediment. 

![Q_s = a B D \sqrt{\left (RhoS/Rho - 1  \right ) g D} \cdot \max \left (\theta - \theta_c, 0  \right )^b](https://latex.codecogs.com/gif.latex?Q_s=aBD\sqrt{\left(RhoS/Rho-1\right)gD}\cdot\max\left(\theta-\theta_c,0\right)^b)

Where:
* *Q<sub>s</sub>* = volumetric bedload transport rate
* *B* = channel width
* *&rho;<sub>s</sub>* = sediment density
* *&theta;<sub>0</sub>* = critical shields stress
* *a* and *b* are a user definable coefficient (`MPM_coef`) and exponent (`MPM_exp`). The defaults for these parameters are 3.97 and 1.5 respectively, based on Wong and Parker (2006).

The volumetric transport rate is adjusted to be in terms of bulk sediment volume, including voids:

![Q_{s,bulk}=\frac{Q_s}{1-\alpha}](https://latex.codecogs.com/gif.latex?Q_{s,bulk}=\frac{Q_s}{1-\alpha})

Where:
- *&alpha;* = substrate void ratio

Defaults for the coefficient (3.97), exponent (1.5) and critical dimensionless shear stress (0.0495) have been taken from Wong and Parker's reanalysis of the original Meyer-Peter and Muller data (Wong and Parker 2006).

### Morphological updating

The rate of deposition/erosion at each cross-section is calculated using the Exner approach based on the difference in transport rate from upstream of the cross-section to downstream of the cross-section, i.e.

![\frac{{dV_s}_{i}}{dt} = {Q_s}_{i-\frac{1}{2}} - {Q_s}_{i+\frac{1}{2}}](https://latex.codecogs.com/gif.latex?\frac{{dV_s}_{i}}{dt}&space;=&space;{Q_s}_{i-\frac{1}{2}}&space;-&space;{Q_s}_{i&plus;\frac{1}{2}}) 

In order to calculate erosion and deposition at each cross-section using the Exner approach we first need to know the bedload transport rate at the reaches in between each cross-section. A partial upwinding approach is applied to calculate bedload transport in each reach by introducing a spatial weighting coefficient, *&psi;*, set in the range 0 < *&psi;* < 0.5. This has been selected as as central approach (*&psi;* = 0.5) results in oscillatory bed elevation (and width) instabilities.

![{Q_s}_{i+\frac{1}{2}}=\left ( 1-\psi \right ){Q_s}_i+\psi {Q_s}_{i+1}](https://latex.codecogs.com/gif.latex?{Q_s}_{i&plus;\frac{1}{2}}=\left&space;(&space;1-\psi&space;\right&space;){Q_s}_i&plus;\psi&space;{Q_s}_{i&plus;1})

To enable the calculation of erosion/deposition at the downstream cross-section an additional 'dummy' cross-section has been introduce at the downstream end of the model. This cross-section has the same width as the downstream end of the outlet channel and it's bed level is set to the minimum of either the bed level of the downstream end of the outlet channel, or a specified bed level '*MaxOutletElev*' (see input file specifications). This dummy cross-section is included in the hydraulics calculations.

## References
Hicks D.M. (2012) Supplementary evidence at the request of the commissioners in the matter of an application to ammend the National Water Conservation (Rakaia River) Order 1988. (May):17.

Meyer-Peter E., Müller R. (1948) Formulas for bed-load transport. In: Proceedings of the 2nd Meeting of the International Association for Hydraulic Structures Research.p 39–64.

Wong M., Parker G. (2006) Reanalysis and Correction of Bed-Load Relation of Meyer-Peter and Müller Using Their Own Database. J Hydraul Eng 132(11):1159–1168.
