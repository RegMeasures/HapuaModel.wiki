Hapuamod includes the functionality of a fairly basic 1-line shoreline model. 

## Wave input data (and pre-processing)



## Longshore transport calculation
Hapuamod applies the empirical and simplistic, but widely used, CERC formula for calculating longshore transport rate (Coastal Engineering Research Center 1984, Komar 1971). The CERC formula calculates volumetric sediment transport rate from longshore wave power at the breakpoint per unit length of shoreline, *P<sub>ls</sub>*:

![Q_s=\frac{KP_{ls}}{\left (\rho_s-\rho   \right ) \left ( 1-\alpha  \right )g}](https://latex.codecogs.com/gif.latex?Q_s=\frac{KP_{ls}}{\left&space;(\rho_s-\rho&space;\right&space;)&space;\left&space;(&space;1-\alpha&space;\right&space;)g})

Where: *K* is an empirical coefficient, *&rho;<sub>s</sub>* and *&rho;* are the sediment and water density respectively, &alpha; is the void ratio of beach sediment and *g* is gravity.

Wave power per unit length of wave crest is assumed constant, but the wave angle is adjusted for refraction from depth h, where it is specified in the input file, to the breakpoint. This calculation assumes shore parallel depth contours between depth h and the breakpoint and is calculated separately for each shore segment between two transects. The calculation involves:
1. Calculating the wave approach angle at depth h relative to each shoreline segment, *&alpha;<sub>h,i</sub>*, based on the horizontal offset of the (1-line) shoreline at each end of the segment, *Y<sub>i</sub>* and *Y<sub>i</sub>*<sub>+1</sub>, Note that the wave approach angle is specified as a bearing in the input file, but is converted into the model coordinate system during model load. *&theta;<sub>h</sub>* is wave angle at depth h relative to the model coordinate system (see [the description of the model coordinate system in the overview](overview#model-coordinate-system)):

![\alpha_{h,i}=\theta_h-\arctan\left(\frac{Y_i-Y_{i+1}}{\Delta x}\right)](https://latex.codecogs.com/gif.latex?\alpha_{h,i}=\theta_h-\arctan\left(\frac{Y_i-Y_{i&plus;1}}{\Delta&space;x}\right))

| [[images/ShorelineModelFig.png]] |
|:--:|
|*Calculation of wave angle (at depth h) relative to each shoreline segment in the 1-Line Shoreline model.*|

2. Estimating breaker depth from wave power

## Morphological updating

## Shoreline erosion rate boundary condition
The 1-line shoreline model includes an erosion rate boundary condition which is enforced at the edges of the domain (i.e. the ends of the modeled shoreline). The shoreline position in the transects at the edges of the domain is forced to retreat (or possibly advance) at a rate specified by the `ShorelineErosionRate` parameter (specified in the [`PhysicalParameters`](Model-configuration#physicalparameters) section of the model configuration file.

## References
Coastal Engineering Research Center (1984) Shore protection manual. US Army Corps of Engineers, Vicksburg, Mississippi. https://doi.org/10.5962/bhl.title.47830

Komar P.D. (1971) The Mechanics of Sand Transport on Beaches. J Geophys Res 76(3):713–721. http://dx.doi.org/10.1029/JC076i003p00713