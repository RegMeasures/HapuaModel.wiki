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

# Morphodynamics
## Sediment transport

## Morphological updating