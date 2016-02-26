Welcome to the wiki for Python analysis tools for analyzing PVP files! Here, we provide documentation for 2 utility functions; namely, readpvpfile and writepvpfile. This code has been tested using Python 2.7, Numpy 1.1, and scipy 0.16.1. If you run into any incompatibilities, please submit an issue letting us know the problem.

# Setup
We need to let Python know where to look for the scripts. To do this, we have 2 options.
Option 1:
We can append the utility folder to PYTHONPATH.
`````bash
#At the end of your .bashrc
export PYTHONPATH=$PYTHONPATH:/path/to/OpenPV/pv-core/python
`````

Option 2:
We can add the path within the script itself.
`````python
#Python analysis file
import os, sys
lib_path = os.path.abspath("/path/to/OpenPV/pv-core/python/")
sys.path.append(lib_path)
#Import library
import pvtools as pv
`````

#readpvpfile
The api for readpvpfile is the following:
TODOTODO