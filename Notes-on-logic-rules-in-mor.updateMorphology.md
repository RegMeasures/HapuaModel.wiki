This wiki page describes the logic flow of the function [`mor.updateMorphology`](../blob/master/hapuamod/mor.py) as it is quite complex. This function applies morphological updates to the model geometry (i.e. the position of all the different aspects of each model transect - see [schematisation](Overview#schematisation) for a description of how transects are schematised) based on the transport rates computed by the separate [river morphology](https://github.com/RegMeasures/HapuaModel/wiki/1D-river-hydrodynamics-and-morphodynamics), [long-shore transport (LST)](1-line-shoreline-model) and [cross-shore transport (CST)](Wave-overtopping-and-overwashing) components of HāpuaMod.

## Pre-calculate parameters which are used later on
`X0Ix` = Index of transect where river enters lagoon (where `ShoreX`= 0)

`OutletRbShoreIx` = location outlet channel intersects shoreline

`ShorefaceHeight` = Shoreface height for converting volumetric change into advance/retreat of shoreline

`OutletPresent` = Locations where an outlet channel exists in the barrier (Not all `OutletPresent` are online/connected to sea and some `OutletPresent` locations have a zero width outlet channel)

`LagoonPresent` = Locations where lagoon width > 0

`WaterLevel` = Lagoon/outlet water level (to check for breach - calculated before updating bed levels incase that messes it up)

`CrestWidth` = Width of barrier crest (the part of the barrier backing the shoreface)

`BackBarHeight` = Height of barrier (the part of the barrier backing the shoreface) above the lagoon/outlet bed 

## Calculate total rates of movement due to combined river, LST and CST models
Rates of movement are calculated rather than absolute adjustments are calculated as we haven't finalised the morphological timestep yet. The rates calculated include cumulative effects of multiple forcings on the same variable - e.g. river sediment delivery to coast and LST, or river bank erosion in outlet and CST overwashing. At this stage there are no logic checks applied (i.e. so some of the calculated movements may not be possible). The rate of shoreline movement at the edge of the domain is forced by the shoreline erosion rate boundary condition.

## Adjust adaptive timestep
The morphological timestep, `MorDt`, is set within the range [`MorDtMin` to `MorDtMax`](Model-configuration#time) by halving/doubling the timestep until the maximum morphological change within the timestep (due to basic forcings only) is in the range [`MaxMorChange/2` to `MaxMorChange`](Model-configuration#numericalparameters).

## Update morphology due to river, LST and CST models
Using the calculated morphological timestep update the stored model morphology. At this stage no checking has been done though so the positions might have inconsistencies (e.g. cliff positioned to seaward of barrier backshore, or barrier backshore positioned to seaward of shoreface).

## Apply logic rules to deal with interactions between different model elements
Note that in some cases the order these rules are applied in is important. 

For each logic rule described below the `INFO` message(s) which are written to the log file when the rule is triggered are listed below. 

### 1. Check if outlet has extended to edge of domain
If the downstream end of the outlet channel migrates beyond the transect adjacent to the edge of the domain (i.e. not the transect at the very edge but one inside the edge) then it is moved back inline with this transect. This prevents it from reaching the edge of the domain and causing a crash. If this happens more than very infrequently the domain should be enlarged and model re-run.

`WARNING: Left (negative X) end of outlet channel too close to edge of domain - preventing further migration`

or

`WARNING: Right (negative X) end of outlet channel too close to edge of domain - preventing further migration`

### 2. Check if shoreline has eroded into cliff
If shoreline has retreated behind cliffline at any transect then adjust both the shoreline and cliff positions such that the beach width is no longer negative (it will equal zero). Adjustment ensures mass balance, retreating the cliff, moving sediment onto the shoreface, and advancing the shoreface.

`INFO   : Shoreline/cliff collision - retreating cliff`

### 3. Check if outlet channel (online or offline) has negative width due to overwash
Check for locations with negative outlet channel width. Move sediment from seaward edge of outlet channel onto barrier top (whichever side is lower).

`INFO   : Overwashing occuring into closed channel in barrier - redistributing overwash onto barrier top`

If there is enough excess sediment in the channel to level the barrier then remove the outlet channel completely.

`INFO   : Overwash into closed channel has leveled barrier at X = ####.#m. Removing channel from model.`

### 4. Check for downstream end of outlet elongating across a transect line
If center of outlet end has elongated across a transect line then create a new outlet channel in that transect. The new outlet channel is set back from the shoreface by `SpitWidth` and has width and bed level equal to the outlet channel end.

`INFO   : Outlet channel elongated rightwards across transect line X = ####.#m`

### 5. Check for erosion of the barrier between the outlet channel and shoreline in the upstream most transect of the outlet channel.
*(Only carried out if outlet open)*

Truncation is not possible here as it would leave a zero length outlet channel so we adjust the outlet channel position to prevent it by moving the channel inland (whilst preserving mass balance) to restore a positive barrier width between the outlet channel and shoreline.

`INFO   : Preventing seaward truncation at X = ####.#m as it would result in a length 0 outlet channel`

### 6. Check for erosion of the barrier between lagoon/cliff and online outlet channel
*(only carried out if the outlet channel is open and crosses more than one transect.)*

This check considers whether bank erosion has removed the barrier between the lagoon (or cliff if no lagoon) and the online part of the outlet channel. The last (downstream) cross-section of the outlet is not included in this check to ensure that truncation does not leave a zero length outlet channel. If hte barrier is cimpletely eroded then truncation is triggered to shorten the outlet channel.  If truncation is triggered:
* the upstream end of the outlet channel is moved to the new upstream end of the channel (i.e. inline with the transect immediately downstream of the truncation).
* the `OutletChanIx` variable is updated with the new outlet configuration (as it is used for future logic steps).

`INFO   : Truncating lagoon end of outlet channel (due to erosion)`

If a truncation occurs a further check is carried out to test if there is any lagoon present at the truncation location, or if it is actually a collision between the outlet channel and the cliff. If this occurs then the old bit of outlet channel (no longer online as a result of truncation) is removed and replaced with a new section of lagoon. The new section of lagoon has the same bed level and seaward bank position as the outlet channel. Any barrier between the old outlet channel and cliff disappears (potentially a small mass balance error but not expected to happen frequently...)

`INFO   : Extending R end of lagoon via outletchannel to cliffline collision.`

`INFO   : Schematisation requires removal of any remaining gravel between new lagoon and cliff-toe as part of extension

### 7. Check for seaward end truncation of the outlet due to erosion of the barrier between the online outlet channel and shoreline
*(only carried out if the outlet channel is open and crosses more than one transect)* 

The upstream most transect of the outlet channel is excluded from the check as truncation here would result in a zero length outlet channel. If the barrier between the outlet channel and shoreline is completely eroded then:
* the downstream end of the outlet channel is moved to a position half way between the downstream most completely eroded transect, and the next transect upstream.
* the `OutletChanIx` variable is updated with the new outlet configuration (as it is used for future logic steps).
* the outlet channel downstream width and bed elevation remain unchanged.

`INFO   : Truncating seaward end of outlet channel (due to erosion)`

### 8. Check for erosion of the barrier between the online outlet channel and the lagoon/cliff in the downstream most transect of the outlet.
*(This check is only carried out if the outlet channel is open)*

Truncation is not possible here as it would leave a zero length outlet channel so we adjust the outlet channel position to prevent it by moving the barrier backshore inland to restore a positive barrier width between the outlet channel and lagoon/cliff. **Note: this will introduce a small mass balance error - potentially this could be remedied by putting removing sediment from the lagoon bed equal to the extra sediment generated by moving the barrier backshore position?**.

`INFO   : Preventing lagoonward truncation at X = ####.#m as it would result in a length 0 outlet channel`

If this happens we have to check if the barrier backshore is pushed into the cliff where we moved it. If this has happened then we move sediment from the cliff to the lagoon/outlet channel bank (lagoon width=0) to restore things to their rightfull order (change preserves mass balance). 

`INFO   : Preventing lagoonward truncation means outlet channel pushed into cliff at X = ####.#m`

### 9. Check for erosion of barrier between offline outlet channel and shoreline
If the seaward bank of the outlet channel overlaps the shoreline at any transects then remove the outlet channel from those transect and retreat the shoreline to preserve mass balance.

`INFO   : Outlet intersects shoreline at X = ####.#m - filling outlet with sediment from shoreface`

### 10. Check for erosion of the barrier between the offline outlet channel and lagoon
If the lagoonward bank of the outlet channel overlaps the lagoon edge at any transects then remove the outlet channel from those transects and advance the lagoon backshore to preserve mass balance.

`INFO   : Outlet intersects lagoon at X = ####.#m - adding channel width into lagoon`

### 11. Check for erosion breach between lagoon and sea
First identify any locations where the barrier between the lagoon and shoreface is completely eroded. 

`INFO   : Barrier completely eroded at X = ####.#m`

If there are one or more locations where hte barrier is completely eroded then:
* check if the eroded locations are hydraulically connected to the river - if none are connected then do not trigger a breach: `INFO   : Not possible for breach to occur as eroded barrier is on disconnected part of lagoon`
* If the outlet is currently closed then trigger a breach at the eroded location which is closest to the river: `INFO   : Erosion breach of previously closed lagoon`
* If the outlet is not closed then check if the potential breach closest to the river is closer to the river than the existing outlet and if it is then trigger a breach there: `INFO   : Erosion breach in open lagoon`, otherwise assume no breach (as the model can only have 1 outlet channel): `INFO   : Preventing breach as eroded barrier is further from river than existing outlet`.

The process for creating a new breach happens later in mor (see below).

For any transects with a completely eroded barrier where a breach is not triggered (because of one of the rules above or because there was another simultaneously eroded transect closer to the river) the shoreline and barrier backshore are both adjusted slightly to prevent a negative barrier width (this adjustment introduces a slight mass-balance error but is rare and small).

### 12. If no erosion breach then check for overtopping breach
(If an erosion breach has already been identified Then skip this step). Identify any locations where the lagoon water level (or outlet channel water level where there is an outlet channel in the transect) is greater than the barrier crest. At present hapuamod only checks for overtopping breaches to the sea, not between the lagoon and the outlet channel (these seem unlikely but i guess they probably can happen in reality occasionally, maybe???).

`INFO   : Potential overtopping breach at X = ####.#m`

If there are one or more overtopping locations then:
* check if the spill location is hydraulically connected to the river - if none are connected then do not trigger a breach: `INFO   : Not possible for breach to occur as spill is on disconnected part of lagoon`
* if the outlet is currently closed then trigger a breach at the spill location closest to the river: `INFO   : Spill breach of closed lagoon at X = ####.#m`
* if the outlet is open then check if the spill closest to the river is closer to the river than the existing outlet, and if it is then trigger a breach there: `INFO   : Spill breach of open lagoon at X = ####.#m`

### 13. Create a breach if one has been triggered
If a breach has been triggered via erosion (9) or overtopping/spill (10) then modify the morphology to reposition the outlet. 

If the breach is on the outlet channel (which must have been caused by overtopping as if truncation was caused by erosion it would have been picked up at (6)) then shift the downstream end of the outlet channel to the breach location - no changes to outlet end width or elevation are applied.

`INFO   : Outlet truncation due to breach at X = ####.#m`

If the breach is in a location with no outlet channel (i.e. a true breach rather than a seaward truncation of the outlet channel) then:
* Shift both the upstream and downstream ends of the outlet channel to the breach location.
* Insert an outlet channel cross-section into the transect where the breach occurred. The cross-section is located in the middle of the barrier unless this would put it closer than `SpitWidth` to the shoreline, in which case it is shifted lagoonward from the barrier center. Outlet channel width is set equal to the current width of the downstream end of the outlet channel, outlet-channel bed-elevation is set half way between the lagoon bed level and the bed level of the downstream end of the outlet channel (the bed level and width of the downstream end of the outlet channel is not changed). Barrier crest height on both sides of the barrier is set at the pre-breach crest elevation.

`INFO   : Breach/creation of new outlet channel at X = ####.#m`

After creating a completely new breach it is necessary to check that the outlet channel cross-section fits completely within the barrier - if it doesn't then the barrier backshore position in the breached transect is retreated `INFO   : barrier widened to fit breach outlet channel`, and then, if necessary, the cliff is retreated as well `INFO: cliff retreated to fit breach outlet channel`.

### 14. Prevent lagoon closure inline with the river
To ensure that there is always at least 1 viable online cross-section in the lagoon (needed for the fluvial hydrodynamics component of hapuamod) a final check is carried out that the lagoon width at the point the river enters (X=0) is not narrower than `MinOutletWidth`. If it is less than this threshold then shift the backshore position (which is slightly meaningless for this transect!) inland as required to maintain this minimum width.
