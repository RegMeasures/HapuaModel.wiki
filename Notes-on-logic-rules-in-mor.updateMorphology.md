This wiki page describes the logic flow of the function `mor.updateMorphology` as it is quite complex and bug prone...

## Pre-calculate parameters which are used later on
`OutletRbShoreIx` = location outlet channel intersects shoreline

`ShorefaceHeight` = Shoreface height for converting volumetric change into advance/retreat of shoreline

`OutletPresent` = Locations where an outlet channel exists in the barrier (Not all `OutletPresent` are online/connected to sea and some `OutletPresent` locations have a zero width outlet channel)

`LagoonPresent` = Locations where lagoon width > 0

`WaterLevel` = Lagoon/outlet water level (to check for breach - calculated before updating bed levels incase that messes it up)

`CrestWidth` = Width of barrier crest (the part of the barrier backing the shoreface)

`BackBarHeight` = Height of barrier (the part of the barrier backing the shoreface) above the lagoon/outlet bed 

## Calculate rates of movement due to river, LST and CST models
Rates rather than absolute distances are calculated as we haven't finalised the morphological timestep yet. The rates calculated include cumulative effects of multiple forcings on the same variable - e.g. river sediment delivery to coast and LST, or river bank erosion in outlet and CST overwashing. At this stage there are no logic checks applied though.

## Adjust adaptive timestep
`MorDt` set within the range `MorDtMin` to `MorDtMax` by halving/doubling the timestep until the maximum morphological change within the timestep (due to basic forcings only) is in the range `MaxMorChange/2` to `MaxMorChange`.

## Update morphology due to river, LST and CST models

## Logic rules...!
In some cases the order is important

### 1. Check if shoreline has eroded into cliff
If shoreline has retreated behind cliffline then adjust both shoreline and cliff such that the beach width is no longer negative (it will equal zero). Adjustment ensures mass balance, retreating cliff, moving sediment onto shoreface, and advancing shoreface.

`INFO   : Shoreline/cliff collision - retreating cliff`

### 2. Check if outlet channel (online or offline) has negative width due to overwash
Check for locations with negative outlet channel width. Move sediment from seaward edge of outlet channel onto barrier top (whichever side is lower).

`INFO   : Overwashing occuring into closed channel in barrier - redistributing overwash onto barrier top`

If there is enough excess sediment in the channel to level the barrier then remove the outlet channel completely.

`INFO   : Overwash into closed channel has leveled barrier at X = ####. Removing channel from model.`

### 3. Check for downstream end of outlet elongating across a transect line
If center of outlet end has elongated across a transect line then create a new outlet channel in that transect. The new outlet channel is set back from the shoreface by `SpitWidth` and has width and bed level equal to the outlet channel end.

`INFO   : Outlet channel elongated rightwards across transect line x=####`

### 4. Check for erosion of the barrier between lagoon/cliff and outlet channel
This step is only carried out if the outlet channel crosses more than one transect.

This check considers whether bank erosion has removed the barrier between the lagoon (or cliff if no lagoon) and the online part of the outlet channel. The last (downstream) cross-section of the outlet is not included in this check to ensure that truncation does not leave a zero length outlet channel. If hte barrier is cimpletely eroded then truncation is triggered to shorten the outlet channel.  If truncation is triggered:
* the upstream end of the outlet channel is moved to the new upstream end of the channel (i.e. inline with the transect immediately downstream of the truncation).
* the `OutletChanIx` variable is updated with the new outlet configuration (as it is used for future logic steps).

`INFO   : Truncating lagoon end of outlet channel (due to erosion)`

If a truncation occurs a further check is carried out to test if there is any lagoon present at the truncation location, or if it is actually a collision between the outlet channel and the cliff. If this occurs then the old bit of outlet channel (no longer online as a result of truncation) is removed and replaced with a new section of lagoon. The new section of lagoon has the same bed level and seaward bank position as the outlet channel. Any barrier between the old outlet channel and cliff disappears (potentially a small mass balance error but not expected to happen frequently...)

`INFO   : Extending R end of lagoon via outletchannel to cliffline collision.`

`INFO   : Schematisation requires removal of any remaining gravel between new lagoon and cliff-toe as part of extension

### 5. Check for erosion of the barrier between the outlet channel and the sea
This step is only carried out if the outlet channel crosses more than one transect (after applying updates from the first step). The upstream most transect of the outlet channel is excluded from the check as truncation here would result in a zero length outlet channel. If the barrier between the outlet channel and sea is completely eroded then:
* the downstream end of the outlet channel is moved to a position half way between the downstream most completely eroded transect, and the next transect upstream.
* the `OutletChanIx` variable is updated with the new outlet configuration (as it is used for future logic steps).

`INFO   : Truncating seaward end of outlet channel (due to erosion)`

### 6. Check for any remaining complete erosion of barrier alongside the active channel which has escaped the previous two steps as it would have resulted in a zero length outlet.


