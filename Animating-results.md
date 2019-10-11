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
Optional inputs can be used to specify the start and end timestep for the animation in output timesteps (the default is to animate the whole duration stored in the netCDF file). For example if you wanted to animate from output time 100 to 500 the commandline call would be: 
```
python -m hapuamod.animate ModelOutputFile.nc MovieFileToCreate.mp4 -s 100 -e 500
```
Or in python:
```
from hapuamod.animate import main as animate
animate('ModelOutputFile.nc', 'MovieFileToCreate.mp4', 100, 500)
```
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
