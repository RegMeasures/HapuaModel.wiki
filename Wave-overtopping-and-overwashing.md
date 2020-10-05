## Overview
The only cross-shore processes included in HapuaMod are wave overtopping and overwashing. The terms overtopping and overwashing are used in-line with descriptions by Orford and Carter (1982): Overtopping occurs when swash reaches the barrier crest and then infiltrates, depositing sediment on the crest; and Overwashing occurs when swash flows right over the barrier crest, moving sediment onto the barrier backshore.

HapuaMod calculates runup at each shore transect, and from this calculates overtopping potential, the runup height relative to the local barrier crest elevation.

## Runup and overtopping potential
Runup height relative to barrier crest elevation (Overtopping potential, *OP*) has been shown to provide a good predictor of the likelihood of overtopping or overwashing (Bergillos et al., 2017; Matias et al., 2012; Sallenger, 2000). In HapuaMod runup height, *R<sub>high</sub>*, is calculated as the sum of sea level, *&eta;*, and 2% exceedance probability runup height above the still water level, *R<sub>2%</sub>*. Sea level includes the effect of astronomic tides, storm surge and sea level rise (these should be included within the input time-series of sea level). Overtopping potential is the excess runup height above the barrier crest height, *z<sub>barrier</sub>*.

![R_{high}=\eta +R_{2\%}](https://latex.codecogs.com/gif.latex?R_{high}=\eta&space;&plus;R_{2\%})

![OP=R_{high}-z_{barrier}](https://latex.codecogs.com/gif.latex?OP=R_{high}-z_{barrier})

Various formulas are available to calculate *R<sub>2%</sub>* but based on an initial analysis of their suitability for modelling the Hurunui H&#257;pua the Poate et al (2016) formula has been selected for implementation in HapuaMod (Measures et al. submitted).

![R_{2\%}=0.49{\beta _f}^{0.5}{T_z}{H_0}](https://latex.codecogs.com/gif.latex?R_%7B2%5C%25%7D%3D0.49%7B%5Cbeta%20_f%7D%5E%7B0.5%7D%7BT_z%7D%7BH_0%7D)

Where:
* *&Beta;<sub>f</sub>* is beachface slope (assumed constant and specified as an input parameter: `[PhysicalParameters]` `BeachSlope`)
* *H<sub>0</sub>* is significant deep-water wave height
* *L<sub>0</sub>* is the deep-water wave length
* *T<sub>z</sub>* is the mean wave period

## Sediment transport rates due to overtopping/overwashing

We apply a simple approach to calculating the sediment transport rate due to overtopping/overwashing based on work by Tanaka et al. (2002) and discussed by Donnelly et al. (2006). This calculates overtopping/overwashing transport rate per unit length of beach, *q<sub>s,ow</sub>* as a function of overtopping potential, *OP*:

![q_{s,ow}=\alpha(OP)^n](https://latex.codecogs.com/gif.latex?q_{s,ow}=\alpha(OP)^n)

Where *&alpha;* and *n* are empirical parameters (physical parameters `OT_coef` and `OT_exp` respectively in the model inputs). Suggested values for these coefficients (for sandy barriers) are *&alpha;* = 0.5 and *n* = 2 (Donnelly et al. 2006, Tominaga and Sakuma 1971).

Whilst this approach was developed for sandy barriers it seems to have some efficacy for gravel barriers, although with a lower *&alpha;* coefficient. For example applying the equation to the experimental data of Matias et al. (2012), using *n* = 2 and various values of *&alpha;* gives:

| [[images/MatiasOverwashRateGraph.png]] |
|:--:|
|*Comparison of experimentally observed overwash rates with rates estimated using equation. Original plot copied from Matias et al. (2012) and overplotted with calculated overwash rates based on the above equation.*|

## Morphological updating: Partitioning overtopping and overwashing

HapuaMod tracks the horizontal position of the barrier as well as its crest height (see [model schematisation](../Overview#Schematisation)). In order to update the barrier geometry based on the computed overtopping/overwashing rate it is necessary to know where sediment is moving from and to. This requires partitioning the cross-shore transport into overtopping (i.e. sediment deposited onto the barrier crest), and overwashing (i.e. sediment deposited on the barrier backshore). HapuaMod uses a simple approach to partitioning between overwashing and overtopping based on setting a target barrier height and width for a fully developed barrier. This is somewhat similar to the approach of Lorenzo-Trueba and Ashton (2014) who partition between overtopping and overwashing based on 'deficit volumes' i.e. the volume of sediment required to enlarge the barrier to an equilibrium barrier width, *W<sub>e</sub>*, and equilibrium barrier height,*H<sub>e</sub>*:

| [[images/LorenzoTruebaAshton_OverwashPartitioning.png]] |
|:--:|
|*Lorenzo-Trueba and Ashton deficit volume approach to calculating overwashing/overtopping (Fig 4, Lorenzo-Trueba and Ashton 2014).*|

HapuaMod differs from the Lorenzo-Trueba and Ashton approach as the total overwashing/overtopping transport rate is set based on wave data (see the description of [sediment transport rates due to overtopping/overwashing](Wave-overtopping-and-overwashing#sediment-transport-rates-due-to-overtoppingoverwashing) above) and the barrier geometry is used purely for partitioning transport between the barrier top and backshore.

In HapuaMod a simple linear relationship is defined for target barrier dimensions and cross-shore transport occurring at each transect during a given timestep is set as either overtopping or overwashing in order to move the barrier dimesions towards the target dimensions.

| [[images/Cross-shoreTransportPartitioningFig.png]] |
|:--:|
|*Hapuamod approach to determining whether cross-shore transport is deposited onto the barrier top or backshore each timestep.*|

## Limitations
The simplified approach to calculating cross-shore sediment transport in HapuaMod has several limitations including:
* No onshore/offshore sediment movement.
* Constant shoreface slope/shape - the shoreface shape does not evolve in response to storms.
* No crest lowering during severe overwashing.

## References
Bergillos R.J., Masselink G., Ortega-Sánchez M. (2017) Coupling cross-shore and longshore sediment transport to model storm response along a mixed sand-gravel coast under varying wave directions. Coast Eng 129(September):93–104. https://www.sciencedirect.com/science/article/pii/S0378383916303246

Lorenzo-Trueba J., Ashton A.D. (2014) Rollover, drowning, and discontinuous retreat: Distinct modes of barrier response to sea-level rise arising from a simple morphodynamic model. J Geophys Res Earth Surf 119. https://doi.org/10.1002/2013JF002941

Matias A., Williams J.J., Masselink G., Ferreira Ó. (2012) Overwash threshold for gravel barriers. Coast Eng 63:48–61. http://www.sciencedirect.com/science/article/pii/S0378383911001980

Measures, R.J., Hart, D.E., Cochrane, T.A., Hicks, D.M. (submitted) Processes controlling river-mouth lagoon dynamics on high-energy mixed sand and gravel coasts. Marine Geology.

Orford J.D., Carter R.W.G. (1982) Crestal Overtop and Washover Sedimentation on a Fringing Sandy Gravel Barrier Coast, Carnsore Point, Southeast Ireland. J Sediment Petrol 52(1):265–278.

Poate T.G., McCall R.T., Masselink G. (2016) A new parameterisation for runup on gravel beaches. Coast Eng 117:176–190. http://dx.doi.org/10.1016/j.coastaleng.2016.08.003

Sallenger A.H. (2000) Storm Impact Scale for Barrier Islands. J Coast Res 16(3):890–895.

Tanaka H., Suntoyo, Nagasawa T. (2002) Sediment Intrusion Into Gamo Lagoon By Wave Overtopping. In: Proceedings 28th Coastal Engineering Conference. ASCE, Cardiff, Wales. p 823–835.
