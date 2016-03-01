This page describes how to build PetaVision and run the system tests once PetaVision
has been downloaded its dependencies have been installed for your system.  If you
have not already done so, please see the installation page for your system:
- [AWS Installation](https://github.com/PetaVision/OpenPV/wiki/AWS-Installation)
- [Ubuntu Installation](https://github.com/PetaVision/OpenPV/wiki/Ubuntu-Installation)
- [OS X Installation](https://github.com/PetaVision/OpenPV/wiki/OS-X-Installation)

Specifying projects
----------------------------------
By default, the CMakeLists.txt for PetaVision will build only the core library.
To build the executables, they must be specified in a file called subdirectories.txt
We will build the core library and the system tests.  Open a terminal window and
navigate to the OpenPV repository where you checked out PetaVision.

~~~~~~~~~~~~~~~~~~~~{.sh}
cd /path/to/OpenPV
echo PVSystemTests > subdirectories.txt
~~~~~~~~~~~~~~~~~~~~

Configuring the build
----------------------------------

Next, start the ccmake interface, by running the command `ccmake CMakeLists.txt`.

Press `c` to configure.  You may see errors or warnings; if so, press `e` to exit this
screen.

The main ccmake screen should come up, showing PetaVision's configuration
variables. Suggested values for this tutorial are given below.
For more information on using these variables, please see the
[descriptions page](PetaVision-CMake-Variables). If a variable appears in
ccmake but is not described below, it is likely an internal cmake variable
and the default is probably okay.  If a variable does not appear in the
screen but does appear in the list below, it may appear later (it can take
a few iterations to complete configuration), or it may not be needed for
your setup.

Fill in the variables that appear in the ccmake interface, based on the
information below.  To change a string or numerical value, move the cursor
to the value with the up and down arrow keys.  Then press return, enter the
new variable, and press return again to exit the edit mode.  For boolean
variables, pressing return toggles the switch; there is no need to type the
new value.  When all the new variables have been entered, press `c` to reconfigure.
If configuration is complete, press `g` to generate the makefile.
If configuration is incomplete, look for new variables (an asterisk \* precedes
the value when ccmake discovers a new variable that needs to be configured).
Check the values of any new variables, and edit them if necessary.  Then
press `c` to configure again, and repeat the process.  It may be necessary to
do an additional configuration even if new variables appear.

### Suggested values for cmake variables ###

**BUILD_DIR**: Leave blank.

**CLANG_OMP**: On Macs, turn this flag on if you are using an OpenMP-capable
version of clang, as opposed to the Xcode-supplied clang, which is not yet
OpenMP capable. On machines other than Macs, this variable is ignored.

**CMAKE_BUILD_TYPE**: Set to Debug.

**CUDA_RELEASE**: Turn off.

**CUDNN_PATH**: If you are using cuDNN, set this string to the absolute
path of the directory containing cuDNN (both the header file and the
library). If you are not using cuDNN, this variable is ignored.

**OpenCL_dir**: Not currently being used.

**PV_BUILD_SHARED**: Turn off.

**PV_DIR**: This should be the absolute path to the pv-core directory
inside OpenPV.

**PV_OPENMP_COMPILER_FLAG**: If you are using OpenMP and are on a Linux
system using gcc, set this to `-fopenmp`.  If you are using OpenMP on a
Mac, set this to the argument that clang needs to compile with OpenMP.  If
you followed the instructions on the [OS X Installation](OS-X-Installation)
page, set this variable to `-fopenmp=libiomp5`.

**PV_SYSTEM_TEST_THREADS**: Set to 1.

**PV_USE_CUDA**:  If you have NVIDIA CUDA installed and want to use
GPU acceleration, turn this on; otherwise turn it off.

**PV_USE_CUDNN**: If you are using CUDA, make sure you also have cuDNN installed,
and turn this on.  Otherwise, turn it off.

**PV_USE_MPI**: If you have Open MPI installed and want to use
MPI parallelization, turn this on. Otherwise, turn it off.

**PV_USE_OPENCL**: Turn off.

**PV_USE_OPENMP_THREADS**: If you have OpenMP installed and want to use thread
parallelization, turn this on.  Otherwise, turn it off.


Building PetaVision and Running the Tests
----------------------------------
Once ccmake is complete, run the command `make`.  If you have a multicore machine,
you can speed up the make with `make -j `_m_ where _m_ is the number of compile commands
that can be run in parallel.  It is often recommended that _m_ be the number of cores
on your machine plus 1.

To run the system tests:
~~~~~~~~~~~~~~~~~~~~{.sh}
cd PVSystemTests
ctest
~~~~~~~~~~~~~~~~~~~~


### Building out of Source

In an out of source build, all of the object files, executables, and hopefully output end up in a separate build directory and not in the source directory. This keeps the build and the source separate.

If you'd prefer to use an out-of-source build, here are the instructions. If you are currently building in source, you'll need a fresh clone of the repository. In source builds and out of source builds cannot coexist.

~~~~~~~~~~~~~~~~~~~~{.sh}
git clone git@github.com:PetaVision/OpenPV.git
mkdir build
cd build
echo PVSystemTests > subdirectories.txt
cmake ../OpenPV
make
cd PVSystemTests
ctest

# Some other build options:

# If CUDA is installed but you don't want CUDA support
cmake -DPV_USE_CUDA:Bool=OFF ../OpenPV
# Build with clang address santization
cmake -DPV_ADDRESS_SANITIZE:Bool=ON ../OpenPV
# Debug build (Release is the default)
cmake -DCMAKE_BUILD_TYPE:String=Debug ../OpenPV

~~~~~~~~~~~~~~~~~~~~

Some reasons why out of source builds are nice:

* Multiple build directories with different setups
* Generated files are not placed into the source and are less likely to be committed to the repo
* Easy clean with rm -rf &lt;build dir&gt;