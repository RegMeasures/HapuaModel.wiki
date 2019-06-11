## Intro
HapuaMod is model of hāpua hydrodynamics and morphodynamics. 

## Model components
HapuaMod is a pseudo 2D model consisting of three interlinked 1D models:

### 1D Fluvial hydrodynamics and morphodynamics model
The fluvial model component simulates flow and bedload transport in the lower part of the river upstream of the lagoon, through the online part of the lagoon and through the outlet channel to the sea. The fluvial model is discretised into rectangular cross-sections, each of which is defined by a bed level and width. Additionally the 'offline' parts of the lagoon are included as additional area for water storage attached to the first and last cross-sections of the 'online' part of the lagoon. At each hydraulic time-step the model depth and velocity at each cross-section is calculated using the full 'unsteady' St-Venant equations of open channel flow. River inflow and sea/tide level provide the hydraulic boundary conditions for the model. Bed roughness is specified using a globally constant Manning's 'n' value. In order to maintain a stable solution the hydraulic time-step needs to short (seconds) but a longer morphological time-step is used for all other calculations to reduce model run-time.

Bedload transport is calculated at each model cross-section based on flow depth and velocity using the Bagnold (1980) streampower approach. The rate of deposition/erosion at each cross-section is calculated by the difference in transport rate between adjacent sections. Equilibrium transport is assumed at the upstream cross-section (i.e. no deposition/erosion). Bedload transported through the downstream cross-section is assumed to be deposited onto the shoreline either side of the downstream end of the outlet channel.

Deposition in a cross-section is always accounted for by raising the cross-section bed level. The way erosion is accounted for depends on the cross-section. Within the river upstream of the lagoon, erosion is assumed to reduce the bed level. In the lagoon and outlet channel erosion is either applied to the channel bed (i.e. lowering) or the banks (i.e. widening) depending on the channel width-depth ratio. An equilibrium width-depth ration is specified in the model configuration. If the channel is over-wide erosion is applied to the bed, and if the channel is over deep it is applied to the banks. During bank erosion an equal volume of erosion is assumed to occur on each bank.

Full details of the fluvial model are given [here](1D-river-hydrodynamics-and-morphodynamics).

### Longshore transport model (1-Line shoreline model)

### Cross-shore model (shore profile model) 

## Model coordinate system
HapuaMod converts the shoreline, outlet channel and lagoon geometry from real world Eastings and Northings into a model coordinate system where:
* the X-axis is a straight line fitted to the initial shoreline position;
* the origin is the point on this line closest to where the river enters the lagoon; 
* the Y-axis is directed positive offshore.

[[images/ModelCoordinateSystemFig.png]]

## Schematisation
HapuaMod tracks the position of the shoreline, outlet channel and lagoon using an evenly spaced set of approximately shore normal transects. 

## References
Bagnold R.A. (1980) An empirical correlation of bedload transport rates in flumes and natural rivers. Proc R Soc Lond A Math Phys Sci 372(October):453–473. http://www.jstor.org/stable/2397042