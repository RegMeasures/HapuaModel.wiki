HapuaMod runs in **python 3.\*** utilising several python packages which must be available in the python environment for the model to function:
* **`argparse`** - for parsing commandline arguments
* **`configobj`** - for handling the input parameter config file
* **`logging`** - for diagnostics
* **`netCDF4`** - for reading and writing netCDF format output files
* **`math`** - for basic mathematical and trigonometric operations
* **`matplotlib`** - for plotting and animation
* **`numpy`** - for array/matrix handling
* **`os`** - for file system operations
* **`pandas`** - for tabulated data and timeseries
* **`pyshp`** - for reading shapefile formatted input data
* **`scipy`** - for solving the 1D hdrodynamics equations using linear algibra
* **`ffmpeg`** - for saving animations as mp4 videos (optional but hapuamod.animate will not work without this)

Of these packages `argparse`, `logging`, `math` and `os` are part of the [standard python 3 library](https://docs.python.org/3/library/) so do not require installation. 

One way to set up a python environment with all the required packages is to use [anaconda](https://www.anaconda.com/). An example commandline script to create a new anaconda environment with all the required packages to run HapuaMod is:
```
conda create -n hapuamod python=3.* configobj netCDF4 matplotlib numpy pandas pyshp scipy ffmpeg
```
