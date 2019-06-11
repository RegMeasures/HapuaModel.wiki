## Intro
HapuaMod is model of hāpua hydrodynamics and morphodynamics. 

## Model components
HapuaMod is a pseudo 2D model consisting of three interlinked 1D models:

### 1D Fluvial hydrodynamics and morphodynamics model
Further details are [here](1D-river-hydrodynamics-and-morphodynamics).

### Longshore transport model (1-Line shoreline model)

### Cross-shore model (shore profile model) 

## Model coordinate system
HapuaMod converts the shoreline, outlet channel and lagoon geometry from real world Eastings and Northings into a model coordinate system where:
* the X-axis is a straight line fitted to the initial shoreline position;
* the origin is the point on this line closest to where the river enters the lagoon; 
* the Y-axis is directed positive offshore.

## Schematisation
HapuaMod tracks the position of the shoreline, outlet channel and lagoon using an evenly spaced set of approximately shore normal transects. 