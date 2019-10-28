Animations can be created by post-processing the output netCDF file. Like running the model itself this can be done from the commandline:
```
python -m hapuamod.animate ModelOutputFile.nc MovieFileToCreate.mp4
```
Or from python:
```
from hapuamod.animate import main as animate
animate('ModelOutputFile.nc', 'MovieFileToCreate.mp4')
```
## Optional inputs
Optional inputs can be used to do things such as specify the start and end timestep for the animation in output timesteps (the default is to animate the whole duration stored in the netCDF file). For example if you wanted to animate from output time 100 to 500 the commandline call would be: 
```
python -m hapuamod.animate ModelOutputFile.nc MovieFileToCreate.mp4 -s 100 -e 500
```
Or in python:
```
from hapuamod.animate import main as animate
animate('ModelOutputFile.nc', 'MovieFileToCreate.mp4', StartTimestep=100, EndTimestep=500)
```

The full list of available options are:

| Parameter name | Commandline shortcut |                  Purpose                          | Default |
|:--------------:|:--------------------:|:------------------------------------------------- |:-------:|
| StartTimestep  | -s                   | First output timestep to animate                  |    0    |
| EndTimestep    | -e                   | Last output timestep to animate                   |   End   |
| ResampleInt    | -r                   | Output timestep resampling interval, for example a value of 3 would animate every third output timestep | 1 |
| FrameRate      | -f                   | Frames rate (frames/s) for output animation | 5 |
| AreaOfInterest | -a                   | Area to zoom plot to. Specified in model co-ordinates: Xmin, Xmax, Ymin, Ymax (if running from commandline these should be given as four consecutive inputs, if in python a four parameter tuple) | N/A |
| TransectX      | -t                   | Option to animate transect at specific X co-ordinate instead of map view | N/A |

## Help
To see a full list of optional inputs access the function help:
```
python -m hapuamod.animate -h
```
or
```
from hapuamod.animate import main as animate
animate?
```
