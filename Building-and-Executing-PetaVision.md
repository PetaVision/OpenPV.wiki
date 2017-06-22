This page describes how to configure, compile, and test OpenPV after all of the
dependencies are met. To install dependencies, please see the installation page for your system:
- [AWS Installation](https://github.com/PetaVision/OpenPV/wiki/AWS-Installation)
- [Ubuntu Installation](https://github.com/PetaVision/OpenPV/wiki/Ubuntu-Installation)
- [MacOS Installation](https://github.com/PetaVision/OpenPV/wiki/MacOS-Installation)

## Downloading and Building OpenPV
### Downloading the OpenPV Repository:
~~~~~~~~~~~~~~~~~~~~{.sh}
git clone https://github.com/PetaVision/OpenPV.git
~~~~~~~~~~~~~~~~~~~~

### Building (Simplest Method):
~~~~~~~~~~~~~~~~~~~~{.sh}
git clone https://github.com/PetaVision/OpenPV.git
mkdir build
cd build
cmake ../OpenPV
make

# Some other build options:

# If CUDA is installed but you don't want CUDA support
cmake -DPV_USE_CUDA:Bool=OFF ../OpenPV
# Build with clang address santization
cmake -DPV_ADDRESS_SANITIZE:Bool=ON ../OpenPV
# Debug build (Release is the default)
#  OpenPV must be compiled as Debug to successfully run the system tests
cmake -DCMAKE_BUILD_TYPE:String=Debug ../OpenPV
~~~~~~~~~~~~~~~~~~~~

### Customizing the Build/Troubleshooting
ccmake provides a command-line gui for editing the cmake variables. 
~~~~~~~~~~~~~~~~~~~~{.sh}
ccmake ../OpenPV #(From the build directory)
~~~~~~~~~~~~~~~~~~~~

* Press `c` to configure.  You may see errors or warnings; if so, press `e` to exit this
screen.

* Ccmake will display the cmake variables along with any values it was able to
automatically populate.
* If any errors occured during configuration, fix the corresponding cmake variables
 * (Point cmake to the necessary library locations, turn off features if their 
 dependencies don't exist on the system, etc.)
* Relevant cmake variables are listed below. 
 * For more information on using these variables, please see the
[descriptions page](PetaVision-CMake-Variables). 
* To change a variable, select and press return.
* Press `c` again to reconfigure (If new variables are generated, press `c` again).
* If configuration is complete, press `g` to generate the makefile.

### Relevant cmake variables:
**PV\_BUILD\_TEST**: Default ON. Leave on to compile OpenPV with the system 
tests.

**PV\_BUILD\_DEMOS**: Turn on to compile projects in the OpenPV/demos directory.

**CLANG\_OMP**: On Macs, turn this flag on if you are using an OpenMP-capable
version of clang, as opposed to the Xcode-supplied clang, which is not yet
OpenMP capable. On machines other than Macs, this variable is ignored.

**CMAKE\_BUILD\_TYPE**: Set to Release for a production run, Debug to add debug 
flags and/or to run the system tests.

**CUDA\_RELEASE**: Turn on to compile CUDA for production, off for debug flags.

**CUDNN\_PATH**: If you are using cuDNN, set this string to the absolute
path of the directory containing cuDNN (both the header file and the
library). If you are not using cuDNN, this variable is ignored.

**PV\_BUILD\_SHARED**: Turn off.

**PV\_DIR**: This should be the absolute path to the pv-core directory
inside OpenPV.

**PV\_OPENMP\_FLAG**: If you are using OpenMP and are on a Linux
system using gcc, set this to `-fopenmp`.  If you are using OpenMP on a
Mac, set this to the argument that clang needs to compile with OpenMP.  If
you followed the instructions on the [OS X Installation](OS-X-Installation)
page, set this variable to `-fopenmp=libiomp5`.

**PV\_SYSTEM\_TEST\_THREADS**: Leave blank if compiling without OPENMP. Set
something small to run system tests quickly (1-4).

**PV\_USE\_CUDA**:  If you have NVIDIA CUDA installed and want to use
GPU acceleration, turn this on; otherwise turn it off.

**PV\_USE\_MPI**: If you have Open MPI installed and want to use
MPI parallelization, turn this on. Otherwise, turn it off.

**PV\_USE\_OPENMP**: If you have OpenMP installed and want to use thread
parallelization, turn this on.  Otherwise, turn it off.

Building and Running the Tests
----------------------------------
Once the makefile has been generated with cmake/ccmake, run `make` in the build directory. 
~~~~~~~~~~~~~~~~~~~~{.sh}
make
# make -j[n] to use n threads
~~~~~~~~~~~~~~~~~~~~

To run the system tests (Must have compiled with 'Debug'):
~~~~~~~~~~~~~~~~~~~~{.sh}
cd tests
ctest
~~~~~~~~~~~~~~~~~~~~

Building OpenPV With a Custom Project
----------------------------------
* By default, cmake will build only the core library and the system tests.
* If you would like to compile your project with OpenPV, instructions can be found [here.](http://github.com/PetaVision/OpenPV/blob/develop/cmake/ExampleProject/Instructions.txt)
