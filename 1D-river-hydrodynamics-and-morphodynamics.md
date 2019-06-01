# Overview
The 1D river hydrodynamics component of HapuaModel simulates fluvial flow and sediment transport from the river, through the lagoon, and out of the outlet channel. Hapua are non-estuarine and (generally) do not experience tidal flow reversals in the outlet channel. Hapua do however have tidally varying outflow due to the backwater effect of the tides causing water storage in the lagoon. In order to simulate this tidally varying outflow it is necessary to consider unsteady hydraulics.

# Model framework
The 1D model uses rectangular cross-sections to represent the lower part of the river, online part of the lagoon and outlet channel.

Each cross-section has properties:
* Bed elevation
* Width

Roughness, in the form of a Manning's 'n' coefficient, is set globally for the whole model.

# Hydrodynamics
## Steady solution (for initial conditions)

## Unsteady hydrodynamics
The model solves the conservation form of the full 1D St-Venant equations.

![\frac{\partial A}{\partial t}+\frac{\partial \left ( vA \right )}{\partial x}=0](https://latex.codecogs.com/gif.latex?\frac{\partial&space;A}{\partial&space;t}&plus;\frac{\partial&space;\left&space;(&space;vA&space;\right&space;)}{\partial&space;x}=0)

![\frac{\partial Q}{\partial t}+\frac{\partial }{\partial x}\left ( v^{2}A \right )+gA\left ( S_{0}-S_{f} \right )=0](https://latex.codecogs.com/gif.latex?\frac{\partial&space;Q}{\partial&space;t}&plus;\frac{\partial&space;}{\partial&space;x}\left&space;(&space;v^{2}A&space;\right&space;)&plus;gA\left&space;(&space;S_{0}-S_{f}&space;\right&space;)=0)

## Numerical solution
The model uses an implicit Preissmann Box scheme to discretise the St-Venant equations. Each variable, and its derivatives with respect to time and space are defined as a weighted average of its discretised values time and space. If we use the subscript i to denote cross-section number (i.e. spatial discretisation) and superscript k to denote timestep number (temporal discretisation) then the value of function f at cross-section i and timestep k is: ![f_{i}^{k}](https://latex.codecogs.com/png.latex?\large&space;f_{i}^{k}). A spatial weighting factor, &theta; is introduced to aid model stability where 0.5 < &theta; < 1.0. Typically, for a balance of stability and accuracy, 0.6 < &theta; < 0.8.

[[images/PreissmannSchemeFig.png]]

![\frac{\partial f}{\partial t}=\frac{\left (f_{i+1}^{k+1} + f_{i}^{k+1} \right )-\left (f_{i+1}^{k} + f_{i}^{k} \right )}{2\Delta t}](https://latex.codecogs.com/gif.latex?\frac{\partial&space;f}{\partial&space;t}=\frac{\left&space;(f_{i&plus;1}^{k&plus;1}&space;&plus;&space;f_{i}^{k&plus;1}&space;\right&space;)-\left&space;(f_{i&plus;1}^{k}&space;&plus;&space;f_{i}^{k}&space;\right&space;)}{2\Delta&space;t})

![\frac{\partial f}{\partial x}=\frac{\theta \left (f_{i+1}^{k+1} - f_{i}^{k+1} \right )+\left ( 1-\theta \right )\left (f_{i+1}^{k} - f_{i}^{k} \right )}{\Delta x}](https://latex.codecogs.com/png.latex?\large&space;\frac{\partial&space;f}{\partial&space;x}=\frac{\theta&space;\left&space;(f_{i&plus;1}^{k&plus;1}&space;-&space;f_{i}^{k&plus;1}&space;\right&space;)&plus;\left&space;(&space;1-\theta&space;\right&space;)\left&space;(f_{i&plus;1}^{k}&space;-&space;f_{i}^{k}&space;\right&space;)}{\Delta&space;x})

![f=\frac{\theta \left (f_{i+1}^{k+1} + f_{i}^{k+1} \right )+\left ( 1-\theta \right )\left (f_{i+1}^{k} + f_{i}^{k} \right )}{2}](https://latex.codecogs.com/png.latex?\large&space;f=\frac{\theta&space;\left&space;(f_{i&plus;1}^{k&plus;1}&space;&plus;&space;f_{i}^{k&plus;1}&space;\right&space;)&plus;\left&space;(&space;1-\theta&space;\right&space;)\left&space;(f_{i&plus;1}^{k}&space;&plus;&space;f_{i}^{k}&space;\right&space;)}{2})

# Morphodynamics
## Sediment transport

## Morphological updating