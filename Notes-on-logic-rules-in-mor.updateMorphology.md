This wiki page describes the logic flow of the function `mor.updateMorphology` as it is quite complex and bug prone...

## Pre-calculate parameters which are used later on
`OutletRbShoreIx` = location outlet channel intersects shoreline

`ShorefaceHeight` = Shoreface height for converting volumetric change into advance/retreat of shoreline

`OutletPresent` = Locations where an outlet channel exists in the barrier (Not all `OutletPresent` are online/connected to sea and some `OutletPresent` locations have a zero width outlet channel)

`LagoonPresent` = Locations where lagoon width > 0

`WaterLevel` = Lagoon/outlet water level (to check for breach - calculated before updating bed levels incase that messes it up)

## Calculate rates of movement due to river, LST and CST models
Rates rather than absolute distances are calculated as we haven't finalised the morphological timestep yet. The rates calculated include cumulative effects of multiple forcings on the same variable - e.g. river sediment delivery to coast and LST, or river bank erosion in outlet and CST overwashing. At this stage there are no logic checks applied though.

## Adjust adaptive timestep
`MorDt` set within the range `MorDtMin` to `MorDtMax` by halving/doubling the timestep until the maximum morphological change within the timestep (due to basic forcings only) is in the range `MaxMorChange/2` to `MaxMorChange`.

## Update morphology due to river, LST and CST models

## Logic rules...!
In some cases the order is important

### 1. Check if shoreline has eroded into cliff
If shoreline has retreated behind cliffline then adjust both shoreline and cliff such that the beach width is no longer negative (it will equal zero). Adjustment ensures mass balance, retreating cliff, moving sediment onto shoreface, and advancing shoreface.

`INFO: Shoreline/cliff collision - retreating cliff`

### 2. Check if outlet channel (online or offline) has closed due to overwash and adjust to prevent negative width channel