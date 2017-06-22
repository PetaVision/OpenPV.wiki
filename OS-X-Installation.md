This is a tutorial on getting PetaVision installed and running on OS X, assuming you have a clean installation of OS X. You will
need an admin account (for installing packages with sudo). Tested on OS X 10.10.5 (Yosemite). If you have an NVIDIA card and
upgrade to Yosemite, you will need to reinstall CUDA.

*Note: this page has been superseded by [instructions](Mac-OS-Installation) for installing under macOS 10.12.5 (Sierra).*

Requirements
----------------------------------
- OS X
- sudo access

Required installations
----------------------------------
- Xcode and Xcode command line tools
- Homebrew
- GDAL

Optional installations
----------------------------------
- OpenMPI (to take advantage of MPI parallelization)
- CUDA and cuDNN (to take advantage of CUDA GPU acceleration)
- A C/C++ compiler with OpenMP capabilities (to take advantage of OpenMP parallelization)
- Octave (to use the m-files in the mlab directory for analysis)

Xcode
----------------------------------
Xcode is needed to install Homebrew and C/C++ compilers. Here's how to get it.
- Go to the Apple App Store and search for Xcode
- Click 'GET', then 'INSTALL'. Put in your Apple ID information
- After it's installed, we need to accept the Xcode license.
   + Run the Xcode application
   + Follow the onscreen prompt until you see the main Xcode screen
   + Exit Xcode
- We also need command line tools for Xcode
   + Go into a terminal and execute the following command

~~~~~~~~~~~~~~~~~~~~~~~~~{.sh}
xcode-select --install
~~~~~~~~~~~~~~~~~~~~~~~~~

   + Follow the onscreen prompt to install command line tools.


Homebrew
----------------------------------
Homebrew is a package manager for OS X, which we will use for many of PetaVision's dependencies. Additional information can be found at <http://brew.sh>
To install homebrew:

~~~~~~~~~~~~~~~~~~~~~~~~~{.sh}
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
~~~~~~~~~~~~~~~~~~~~~~~~~

Initialization
----------------------------------

~~~~~~~~~~~~~~~~~~~~~~~~~{.sh}
brew update
brew install cmake
brew install gdal

# optionally, to install wget (needed if a Movie layer will get frames from URLs):
brew install wget

# optionally, to install OpenMPI:
brew install open-mpi

# optionally, to install Octave using homebrew
brew install gnuplot --with-aquaterm
brew tap homebrew/science
brew install octave --build-from-source

# optionally, to use mermaid-based tool for drawing diagrams of params files:
brew install npm
npm install -g phantomjs@1.9
npm install -g mermaid@0.4.0
~~~~~~~~~~~~~~~~~~~~~~~~~

Note: if you install octave, the command `brew install octave --build-from-source`
can take some time to execute.  However, without the build-from-source option, the octave
binary that gets downloaded hardcodes specific versions of some dependencies,
and in some cases the hardcoded version is out-of-date.

If you want to take advantage of OpenMP threading, see below.

OpenMP-compatible Clang (optional)
----------------------------------
Currently (OS X Yosemite 10.10.5 and Xcode 6.4), the version of Clang installed by Xcode does not support OpenMP.
The program installed as gcc is also Clang, not GNU-GCC (as can be verified by running gcc --version).
To make use of the OpenMP threading in PetaVision you will need an OpenMP-compatible compiler. 
As of this writing, the most recent release of Clang (3.7.0) supports OpenMP, but Xcode is still behind
this version.
Here are instructions to download the most recent version of clang.

###Install the OMP-compatible version of Clang ###############
Download the most recent pre-built binary for Mac OS X from <http://llvm.org/releases/download.html>.
Make a note of the location of the downloaded file and the filename.  In what follows, we will
be using the filename `clang+llvm-3.7.0-x86_64-apple-darwin.tar.xz`, the most recent version as of
this writing; modify as necessary.  To extract the downloaded `.xz` file using the command line,
you will need the xz program, which can be installed using Homebrew.

~~~~~~~~~~~~~~~~~~~~~~~~~{.sh}
brew install xz
cd ${HOME}
mkdir clang_omp
cd clang_omp
cp /path/to/clang+llvm-3.7.0-x86_64-apple-darwin.tar.xz .
unxz clang+llvm-3.7.0-x86_64-apple-darwin.tar.xz
tar xf clang+llvm-3.7.0-x86_64-apple-darwin.tar
cd clang+llvm-3.7.0-x86_64-apple-darwin/bin
ln -s clang cc
ln -s clang++ c++
~~~~~~~~~~~~~~~~~~~~~~~~~

###Install the OMP library ###############
Download the most recent version of the Intel OpenMP Runtime Library from <https://www.openmprtl.org/download#stable-releases>.
Make a note of the location of the downloaded file.  In what follows, we will be using `libomp_20151009_oss.tgz`,
the most recent version as of this writing; modify as necessary.
~~~~~~~~~~~~~~~~~~~~~~~~~{.sh}
cd ${HOME}/clang_omp
tar xf /path/to/libomp_20151009_oss.tgz
cd libomp_oss
cmake .
make
sudo make install
~~~~~~~~~~~~~~~~~~~~~~~~~


###Update necessary environmental variables ###############
Open your `~/.bash_profile` (or `~/.profile`, whichever one you use) and add this line:
~~~~~~~~~~~~~~~~~~~~~~~~~{.sh}
export PATH=$HOME/clang_omp/clang+llvm-3.7.0-x86_64-apple-darwin/bin:$PATH
~~~~~~~~~~~~~~~~~~~~~~~~~

Note: an earlier version of these instructions did not include the
`sudo make install` command and instead added several more export commands
to `~/.bash_profile`, to allow the locally installed version to find the
header and library files supplied by clang 3.7 and by the OpenMP library.
If you run into difficulties with installing OpenMP, you can try the
[older instructions](OS-X-OpenMP-older-instructions).

If you have any open terminal windows, run `source ~/.bash_profile` in each of them.
Test by running `which clang` and `which clang++` to verify that clang and clang++ resolve
to the versions just installed.

When you run cmake or ccmake, you will need to set PV_OPENMP_COMPILER_FLAG to "-fopenmp=libiomp5" to have
the compiler look for the OpenMP Runtime library.

CUDA and NVIDIA Driver (optional):
----------------------------------
To take advantage of CUDA/cuDNN GPU acceleration your Macintosh needs to have an NVIDIA card with compute capabilities 3.0 or above. To find which video card you have, go to "About This Mac" under the Apple menu, select "System Report..." and then Graphics/Displays in the Hardware section.  Check at <https://developer.nvidia.com/cuda-gpus> to see if your video card supports CUDA.
NVIDIA drivers are included with the cuda download. To install cuda:
- Go to <https://developer.nvidia.com/cuda-downloads>
- Select Mac OS X, and then your version of OS X and download the local installer .dmg
- If the .dmg does not automatically open, double-click the .dmg file to mount the CUDAMacOSXInstaller disk.
- Open the CUDAMacOSXInstaller/CUDAMacOSXInstaller app on that disk and follow the onscreen instructions.
- Open the downloaded .pkg file and follow the onscreen instructions.
  On the Select Packages To Install page, make sure to select cuda driver and cuda toolkit.


cuDNN (optional)
----------------------------------
Go to <https://developer.nvidia.com/cuDNN> and click Download at the bottom.
Register with NVIDIA developers if need be, and wait for confirmation.
Download the OS X version of cuDNN
(Optional: if you have access to NMC's compuneuro, grab it from here: `/nh/compneuro/Data/cuDNN`)


Checking Out and Building OpenPV
----------------------------------
To [build OpenPV and run the system tests](Building-and-Executing-PetaVision),
please see [this page](Building-and-Executing-PetaVision).
