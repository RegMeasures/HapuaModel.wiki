## Overview
The 1D river hydrodynamics component of HapuaModel simulates fluvial flow and sediment transport from the river, through the lagoon, and out of the outlet channel. Hapua are non-estuarine and (generally) do not experience tidal flow reversals in the outlet channel. Hapua do however have tidally varying outflow due to the backwater effect of the tides causing water storage in the lagoon. In order to simulate this tidally varying outflow it is necessary to consider unsteady hydraulics.

## Model framework
The 1D model uses rectangular cross-sections to represent the lower part of the river, online part of the lagoon and outlet channel.

Each cross-section has properties:
* Bed elevation
* Width

Roughness, in the form of a Manning's 'n' coefficient, is set globally for the whole model.

## Hydrodynamics
### Steady solution (for initial conditions)

### Unsteady hydrodynamics
The model solves the conservation form of the full 1D St-Venant equations.

![\frac{\partial A}{\partial t}+\frac{\partial \left ( vA \right )}{\partial x}=0](https://latex.codecogs.com/gif.latex?\frac{\partial&space;A}{\partial&space;t}&plus;\frac{\partial&space;\left&space;(&space;vA&space;\right&space;)}{\partial&space;x}=0)

![\underbrace{\frac{\partial Q}{\partial t}}_{\text{a}} + \underbrace{\frac{\partial }{\partial x}\left ( v^{2}A \right )}_{\text{b}} + \underbrace{gA\frac{\partial h}{\partial x}}_{\text{c}} - \underbrace{gAS_{0}}_{\text{d}} + \underbrace{gAS_f}_{\text{e}} = 0](https://latex.codecogs.com/gif.latex?\underbrace{\frac{\partial&space;Q}{\partial&space;t}}_{\text{a}}&space;&plus;&space;\underbrace{\frac{\partial&space;}{\partial&space;x}\left&space;(&space;v^{2}A&space;\right&space;)}_{\text{b}}&space;&plus;&space;\underbrace{gA\frac{\partial&space;h}{\partial&space;x}}_{\text{c}}&space;-&space;\underbrace{gAS_{0}}_{\text{d}}&space;&plus;&space;\underbrace{gAS_f}_{\text{e}}&space;=&space;0)

Where the first equation is the *Continuity equation* and the second is the *Momentum equation*. The five terms making up the second equation are referred to as (a) the local acceleration term, (b) the convective acceleration term, (c) the pressure term, (d) the gravity term and (e) the friction term.

*S<sub>f</sub>* is the friction slope, calculated from Manning roughness using a wide channel assumption:

![S_f=\frac{v^2n^2}{h^{\frac{4}{3}}}](https://latex.codecogs.com/gif.latex?S_f=\frac{v^2n^2}{h^{\frac{4}{3}}})

### Numerical solution
The model uses an implicit Preissmann (4-point box) scheme to discretise the St-Venant equations. Each variable, and its derivatives with respect to time and space are defined as a weighted average of its discretised values time and space. If we use the subscript i to denote cross-section number (i.e. spatial discretisation) and superscript k to denote timestep number (temporal discretisation) then the value of function f at cross-section i and timestep k is: ![f_{i}^{k}](https://latex.codecogs.com/png.latex?\large&space;f_{i}^{k}). A spatial weighting factor, &theta; is introduced to aid model stability where 0.5 < *&theta;* < 1.0. Typically, for a balance of stability and accuracy, 0.6 < *&theta;* < 0.8.

[[images/PreissmannSchemeFig.png]]

![\frac{\partial f}{\partial t}=\frac{\left (f_{i+1}^{k+1} + f_{i}^{k+1} \right )-\left (f_{i+1}^{k} + f_{i}^{k} \right )}{2\Delta t}](https://latex.codecogs.com/gif.latex?\frac{\partial&space;f}{\partial&space;t}=\frac{\left&space;(f_{i&plus;1}^{k&plus;1}&space;&plus;&space;f_{i}^{k&plus;1}&space;\right&space;)-\left&space;(f_{i&plus;1}^{k}&space;&plus;&space;f_{i}^{k}&space;\right&space;)}{2\Delta&space;t})

![\frac{\partial f}{\partial x}=\frac{\theta \left (f_{i+1}^{k+1} - f_{i}^{k+1} \right )+\left ( 1-\theta \right )\left (f_{i+1}^{k} - f_{i}^{k} \right )}{\Delta x}](https://latex.codecogs.com/png.latex?\large&space;\frac{\partial&space;f}{\partial&space;x}=\frac{\theta&space;\left&space;(f_{i&plus;1}^{k&plus;1}&space;-&space;f_{i}^{k&plus;1}&space;\right&space;)&plus;\left&space;(&space;1-\theta&space;\right&space;)\left&space;(f_{i&plus;1}^{k}&space;-&space;f_{i}^{k}&space;\right&space;)}{\Delta&space;x})

![f=\frac{\theta \left (f_{i+1}^{k+1} + f_{i}^{k+1} \right )+\left ( 1-\theta \right )\left (f_{i+1}^{k} + f_{i}^{k} \right )}{2}](https://latex.codecogs.com/png.latex?\large&space;f=\frac{\theta&space;\left&space;(f_{i&plus;1}^{k&plus;1}&space;&plus;&space;f_{i}^{k&plus;1}&space;\right&space;)&plus;\left&space;(&space;1-\theta&space;\right&space;)\left&space;(f_{i&plus;1}^{k}&space;&plus;&space;f_{i}^{k}&space;\right&space;)}{2})

## Morphodynamics
### Bedload transport
The model uses the Bagnold (1980) streampower approach to calculating bedload transport, assuming a uniform, single size sediment. 

![i_b = \left ( i_b \right )_* \left (\frac{\omega-\omega_0}{\left (\omega-\omega_0  \right )_*}  \right )^{3/2} \left (\frac{h}{h_*}  \right )^{-2/3} \left (\frac{D}{D_*}  \right )^{-1/2}](https://latex.codecogs.com/gif.latex?i_b&space;=&space;\left&space;(&space;i_b&space;\right&space;)_*&space;\left&space;(\frac{\omega-\omega_0}{\left&space;(\omega-\omega_0&space;\right&space;)_*}&space;\right&space;)^{3/2}&space;\left&space;(\frac{h}{h_*}&space;\right&space;)^{-2/3}&space;\left&space;(\frac{D}{D_*}&space;\right&space;)^{-1/2})

Where:
- *i<sub>b</sub>* is transport rate of bedload (immersed weight per unit width, kg m<sup>-1</sup> s<sup>-1</sup>)
- *&omega;* is streampower per unit bed area: *&omega; = &rho; S V h*
- *&omega;<sub>0</sub>* is the nominal threshold value of *&omega;* at which bed movement starts: *&omega;<sub>0</sub>* &approx; 5.75 ( *&gamma; D &theta;<sub>0</sub>* )<sup>3/2</sup> (*g* / *&rho;* )<sup>1/2</sup> log( 12*h*/*D* )
- *h* is water depth
- *D* is the modal bed material grain size (assuming unimodal sediment)
- *&rho;* is water density
- *&theta;<sub>0</sub>* is the critical shields stress, assumed to have a constant value of 0.04
and starred values refer to reference values from experimental data. Bagnold (1980) supplies values based on experimental data:
- (*i<sub>b</sub>*)<sub>&ast;</sub> = 0.1 kg m<sup>-1</sup> s<sup>-1</sup>
- (*&omega;* - *&omega;<sub>0</sub>*)<sub>&ast;</sub> = 0.5 kg m<sup>-1</sup> s<sup>-1</sup>
- *h<sub>&ast;</sub>* = 0.1 m
- *D<sub>&ast;</sub>* = 0.0011 m

To convert *i<sub>b</sub> B* into total volumetric transport rate at each cross section, *Q<sub>s</sub>* (bulk volume of bed material, including voids).

*Q<sub>s</sub>* = *i<sub>b</sub> B* / (*&rho;<sub>s</sub>* (1 - *&alpha;*))
*&rho;<sub>s</sub>* = sediment density

Where:
- *&alpha;* = void ratio

### Morphological updating

The rate of deposition/erosion at each cross-section is calculated using the Exner approach based on the difference in transport rate from upstream of the cross-section to downstream of the cross-section, i.e.

![\frac{{dV_s}_{i}}{dt} = {Q_s}_{i-\frac{1}{2}} - {Q_s}_{i+\frac{1}{2}}](https://latex.codecogs.com/gif.latex?\frac{{dV_s}_{i}}{dt}&space;=&space;{Q_s}_{i-\frac{1}{2}}&space;-&space;{Q_s}_{i&plus;\frac{1}{2}}) 

In order to calculate erosion and deposition at each cross-section using the Exner approach we first need to know the bedload transport rate at the reaches in between each cross-section. A partial upwinding approach is applied to calculate bedload transport in each reach by introducing a spatial weighting coefficient, *&psi;*, set in the range 0 < *&psi;* < 0.5. This has been selected as as central approach (*&psi;* = 0.5) results in oscillatory bed elevation (and width) instabilities.

![{Q_s}_{i+\frac{1}{2}}=\left ( 1-\psi \right ){Q_s}_i+\psi {Q_s}_{i+1}](https://latex.codecogs.com/gif.latex?{Q_s}_{i&plus;\frac{1}{2}}=\left&space;(&space;1-\psi&space;\right&space;){Q_s}_i&plus;\psi&space;{Q_s}_{i&plus;1})

To enable the calculation of erosion/deposition at the downstream cross-section an additional 'dummy' cross-section has been introduce at the downstream end of the model. This cross-section has the same width as the downstream end of the outlet channel and it's bed level is set to the minimum of either the bed level of the downstream end of the outlet channel, or a specified bed level '*MaxOutletElev*' (see input file specifications). This dummy cross-section is included in the hydraulics calculations.

## References
Bagnold R.A. (1980) An empirical correlation of bedload transport rates in flumes and natural rivers. Proc R Soc Lond A Math Phys Sci 372(October):453–473. http://www.jstor.org/stable/2397042
