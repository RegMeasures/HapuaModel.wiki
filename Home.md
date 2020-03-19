## Introduction
Hāpua are a type of non-estuarine river mouth lagoon, common in New Zealand, which form where gravel-bed rivers emerge onto high wave energy micro/meso-tidal coasts. Hāpua are separated from the ocean by a mixed sand and gravel beach barrier, through which a highly dynamic outlet channel generally flows. Hāpua outlet channel rapidly change in length, width and position in response to sediment transport by fluvial flows and waves. 

HapuaMod is a morphodynamic model of hāpua evolution. The model is driven by timeseries inputs of river flow, wave conditions and sea level (i.e. tides). HapuaMod was developed following research to develop a conceptual model of hāpua behaviour based on monitoring of the Hurunui hāpua in North Canterbury, New Zealand, described by [Measures et al. (2020)](https://doi.org/10.1016/j.margeo.2019.106082).

HapuaMod is being developed by Richard Measures, as part of PhD research funded by [NIWA](https://www.niwa.co.nz/)'s [Environmental Flows research program](https://www.niwa.co.nz/freshwater-and-estuaries/programme-overview/environmental-flows).

## Contents
### Model download/setup
1. Cloning the model from Github
2. [Requirements (dependencies)](Requirements-(dependencies))

### How the model works
1. [Overview](Overview)
2. [1D river hydrodynamics and morphology](1D-river-hydrodynamics-and-morphodynamics)
3. [1-Line shoreline model](1-line-shoreline-model)
4. [Wave overtopping/overwashing](Wave-overtopping-and-overwashing)
5. [Inter-model connectivity](Inter-model-connectivity)
6. [Complexities of the outlet channel and lagoon](Complexities-of-the-outlet-channel-and-lagoon)
7. [Limitations](Limitations)

### How to run HapuaMod
1. [Model configuration](Model-configuration)
2. [Running models](Running-models)
3. Model outputs
4. [Animating results](Animating-results)

### Model development
1. [Introduction to using the HapuaMod GitHub repository](Introduction-to-using-the-HapuaMod-GitHub-repository)
2. [Directory structure](Directory-structure)
3. [Automated testing](Automated-testing)

### Other notes/details
1. [Notes on logic rules in `mor.updateMorphology`](Notes-on-logic-rules-in-mor.updateMorphology)