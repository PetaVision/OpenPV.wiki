## What is PetaVision?
PetaVision is an open source, object oriented neural simulation toolbox optimized for high-performance multi-core, multi-node computer architectures. PetaVision is intended for computational neuroscientists who seek to apply neuromorphic models to hard signal processing problems both to improve on the performance of existing algorithms and/or to gain insight into the computational mechanisms underlying biological neural processing.

## How do I get started?
Start by downloading the PetaVision source code from GitHub along with any necessary 3rd party packages. Follow the detailed instructions in our [documentation](https://petavision.github.io/doxygen/)

## Are there any recommended systems for running PetaVision?
We have successfully built PetaVision on all major operating systems, however, we do recommend that you set up on a linux machine if possible. If you want to build on a OS&nbsp;X, we recommend do not install on OS&nbsp;X 10.10 Yosemite and instead either punt back to an earlier OS&nbsp;X (eg. OS&nbsp;X 10.9 Mavericks). It seems that trying to install OpenMP on Yosemite and trying to build runs into the problem where some files cannot be found (eg. omp.h). It should technically still be possible to install on Yosemite, but we spend most of our time on servers and haven't spent more time trying to fix the problem. If you do try to build on Mac using Yosemite, in ccmake set PV_USE_OPENMP_THREAD = OFF

## I want to use the PetaVision code base and develop new applications. How do I do that?
PetaVision is licensed by the Eclipse Public License and you can review the terms [here](https://github.com/PetaVision/OpenPV/blob/master/LICENSE). We encourage new users to try to install PetaVision on their own machines and to feel free to develop new sub-classes and functions into PetaVision. Please make sure to cite PetaVision in your code.

## What is the meaning behind the logo?
The logo has a couple of interpretations. The first intended meaning was to create a minimalistic represetation of a standard experiment set-up in PetaVision: a V1 LCA. This consists of a image layer that points to an error layer, that points to the sparse V1 layer that points back to the error layer. If V1 has found an excellent sparse represenation of the image, only a few elements should be active (the white blocks in the top layer). Another intended meaning was to capture the scenic beauty of the valleys and peaks around Los Alamos, New Mexico during the night.

## My question wasn't addressed here. What now?
The developers of PetaVision can be contacted via the e-mail link found on the sidebar titled "Questions?". Similarly, if you have discovered a bug in the code base (we assure you that we have hidden plenty in there for you) please be sure to report the error with any relevant details using the the link on the sidebar titled "Report a Bug".
