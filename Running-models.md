HāpuaMod can be run from the commandline or from another python script. The commandline is probably the easiest way for general use but python potentially allows greater flexibility (for example if batching many model runs).

## From the commandline
Because hapuamod is constructed as a python module it needs to be called with `python -m` i.e.
```
python -m hapuamod ModelConfigFile.cnf
```
Help is available via the `-h` flag
```
python -m hapuamod -h
```
The `-o` flag can be used to suppress the prompt regarding whether it is ok to overwrite output files.
```
python -m hapuamod ModelConfigFile.cnf -o
```

## From python
The `main` function to run HapuaMod is contained in the `core` submodule of `hapuamod` so can be called by doing something like:
```
from hapuamod.core import main
OutputTs = main('ModelConfigFile.cnf')
```
or
```
from hapuamod.core import main
OutputTs = main('ModelConfigFile.cnf', True)
```
Where the second variable sets the option to suppress the prompt regarding whether it is ok to overwrite output files.
